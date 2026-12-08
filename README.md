# ci-web

Reusable GitHub Actions workflow for the static websites of `modular-forge`. It verifies and builds the site once and, on every push to `main`, deploys it to the home server (a Raspberry Pi) and checks from the Internet that the new version is live.

## Usage

In the project, `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions: {}

jobs:
  web:
    uses: modular-forge/ci-web/.github/workflows/web.yml@<full-sha> # vX.Y.Z
    permissions:
      contents: read
      id-token: write
    secrets:
      DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
    with:
      site: <site>
      dist: dist/<project>/browser
      url: https://<domain>
      ts-oauth-client-id: ${{ vars.TS_OAUTH_CLIENT_ID }}
      ts-audience: ${{ vars.TS_AUDIENCE }}
      known-hosts: ${{ vars.FORGE_KNOWN_HOSTS }}
      # locales: en es   # localized sites only; without this line, a conventional site (see below)
```

Always pin it by full SHA, with the tag in a comment, so that Dependabot (`github-actions` ecosystem) proposes new versions.

## What the project needs

- **`.nvmrc`** with the Node version.
- **A `production` environment**, restricted to the `main` branch, with the `DEPLOY_SSH_KEY` secret: the private SSH key of the Pi's `deploy` user.
- **Repository variables:** `TS_OAUTH_CLIENT_ID` and `TS_AUDIENCE` (Tailscale federated credential with `tag:ci`, whose *subject* is `repo:<owner>/<repo>:environment:production`) and `FORGE_KNOWN_HOSTS` (a `known_hosts` line with the Pi's host key).
- **On the Pi:** `/srv/www/<site>/releases` and the site in the `SITIOS` list of `forge-desplegar` (the Pi's deploy script).

## Conventional or localized site

Each project chooses with `locales`; both modes coexist and the Pi accepts both.

- **Without `locales` (default): conventional site.** A single site with `<dist>/index.html` at the root, as in v1.0.0. Projects that already use it need no change.
- **With `locales`: one build per language**, like Angular i18n with one build per locale. The output has one folder per language (`<dist>/en/`, `<dist>/es/`) and no `index.html` at the root.

With `locales`:

- Languages are separated by spaces or line breaks (`en es`) and follow the `xx` or `xx-XX` format (`en`, `es`, `pt-BR`): the same rule `forge-desplegar` applies on the Pi, which rejects any other name. That is why `verify` already fails in the PR with names like `es-419` or `zh-Hant`.
- `verify` requires `<dist>/<language>/index.html` for each language, instead of `<dist>/index.html`.
- `version.json` stays at the root of the output.
- After deploying, the security headers are checked on the first language's page (`https://<domain>/<language>/`), because the root is a redirect.

The server has to redirect the root `/` to a language, and only the root: `/version.json` is still served as is. This workflow does not do that: on the Pi it is done by the site's block in the Caddyfile, which lists the languages one by one. **Adding or removing a language in `locales` also requires changing that block**, before merging the change in the project.

## npm scripts contract

The `verify` job runs these scripts if they exist (`--if-present`), in this order: `lint`, `lint:styles`, `format:check`, `deps:validate`, `knip`, `type-coverage`, `test:ci`, `i18n:check`. Then `build` (required).

### `csp` (optional): the expected Content-Security-Policy

If the project has a `csp` script, it must print on a single line the `Content-Security-Policy` the server has to send, for example from the same module the project's policy comes from:

```json
"csp": "node -e \"import('./scripts/csp.mjs').then((m) => console.log(m.CONTENT_SECURITY_POLICY))\""
```

After deploying, the header must arrive exactly once and with exactly that value. The server sends the policy (on the Pi, the Caddyfile), so if the project changes it, the Caddyfile has to change **before** merging; otherwise the deploy goes out but the check fails and shows both policies. Without the script, the `Content-Security-Policy` is not checked.

## What it does

1. **`verify`** (on PRs and pushes): `npm ci`, the contract scripts, the build and a check of the output (`index.html` present, or each language's one with `locales`; no symbolic links). It adds `version.json` with the commit, reads the expected policy if the `csp` script exists and stores the site as an artifact.
2. **`deploy`** (only on pushes to `main`, in the `production` environment):
   - Joins the tailnet as an ephemeral node with `tag:ci`, with no Tailscale secrets.
   - Uploads the site with `rsync` to `entrante/<site>.<commit>/` (incoming) and then the request to `peticiones/` (requests). The key can only write to `/srv/deploy`: it can neither read nor delete.
   - The Pi validates, copies and activates the version, and notifies through ntfy.
   - Waits until `https://<domain>/version.json` has the new commit and checks the security headers, plus the `Content-Security-Policy` if the project has the `csp` script.

## Workflow linting

Every PR and every push to `main` in this repository goes through [actionlint](https://github.com/rhysd/actionlint) (`.github/workflows/lint.yml`), with shellcheck for the `run:` scripts. Errors show up as annotations on the file and line. The binary is pinned by version and SHA-256 and Dependabot does not update it: it is changed by hand, both values at once.

To check locally before pushing: the executable from the actionlint releases (with shellcheck in the `PATH`), run from the repository root with no arguments.

## Versions

`vX.Y.Z` tags. A change that forces projects to touch their `ci.yml` (new required inputs, different names) bumps the major version. Release tags are immutable: a repository ruleset prevents moving or deleting any `v*` tag, so a pinned version always points to the same commit.
