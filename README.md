# ci-web

Workflow reutilizable de GitHub Actions para las webs estáticas de `modular-forge`. Verifica y compila la web una sola vez y, con cada push a `main`, la despliega en el servidor doméstico (Raspberry Pi) y comprueba desde Internet que la versión nueva está publicada.

## Uso

En el proyecto, `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions: {}

jobs:
  web:
    uses: modular-forge/ci-web/.github/workflows/web.yml@<sha-completo> # vX.Y.Z
    permissions:
      contents: read
      id-token: write
    secrets:
      DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
    with:
      site: <sitio>
      dist: dist/<proyecto>/browser
      url: https://<dominio>
      ts-oauth-client-id: ${{ vars.TS_OAUTH_CLIENT_ID }}
      ts-audience: ${{ vars.TS_AUDIENCE }}
      known-hosts: ${{ vars.FORGE_KNOWN_HOSTS }}
      # locales: en es   # solo en webs por idiomas; sin esta línea, web convencional (ver más abajo)
```

Se fija siempre por SHA completo, con la etiqueta en un comentario, para que Dependabot (ecosistema `github-actions`) proponga las versiones nuevas.

## Qué necesita el proyecto

- **`.nvmrc`** con la versión de Node.
- **Entorno `production`**, limitado a la rama `main`, con el secreto `DEPLOY_SSH_KEY`: la clave privada SSH del usuario `deploy` de la Pi.
- **Variables del repositorio:** `TS_OAUTH_CLIENT_ID` y `TS_AUDIENCE` (credencial federada de Tailscale con `tag:ci`, cuyo *subject* es `repo:<propietario>/<repo>:environment:production`) y `FORGE_KNOWN_HOSTS` (línea de `known_hosts` con la clave de host de la Pi).
- **En la Pi:** `/srv/www/<sitio>/releases` y el sitio en la lista `SITIOS` de `forge-desplegar`.

## Web convencional o por idiomas

Cada proyecto elige con `locales`; los dos modos conviven y la Pi acepta los dos.

- **Sin `locales` (por defecto): web convencional.** Una sola web con `<dist>/index.html` en la raíz, como en la v1.0.0. No hay que cambiar nada en los proyectos que ya la usan.
- **Con `locales`: compilación por idiomas**, como la i18n de Angular con una compilación por idioma. La salida tiene una carpeta por idioma (`<dist>/en/`, `<dist>/es/`) y ninguna `index.html` en la raíz.

Con `locales`:

- Los idiomas van separados por espacios o saltos de línea (`en es`) y con el formato `xx` o `xx-XX` (`en`, `es`, `pt-BR`): la misma regla que aplica `forge-desplegar` en la Pi, que rechaza cualquier otro nombre. Por eso `verify` falla ya en el PR con nombres como `es-419` o `zh-Hant`.
- `verify` exige `<dist>/<idioma>/index.html` para cada idioma, en lugar de `<dist>/index.html`.
- `version.json` sigue en la raíz de la salida.
- Después de desplegar, las cabeceras de seguridad se comprueban en la página del primer idioma (`https://<dominio>/<idioma>/`), porque la raíz es una redirección.

El servidor tiene que redirigir la raíz `/` a un idioma, y solo la raíz: `/version.json` se sigue sirviendo tal cual. Eso no lo hace este workflow: en la Pi lo hace el bloque del sitio en el Caddyfile, que lleva los idiomas escritos uno a uno. **Añadir o quitar un idioma en `locales` obliga a cambiar también ese bloque**, antes de fusionar el cambio en el proyecto.

## Contrato de scripts de npm

El job `verify` ejecuta estos scripts si existen (`--if-present`), en este orden: `lint`, `lint:styles`, `format:check`, `deps:validate`, `knip`, `type-coverage`, `test:ci`, `i18n:check`. Después, `build` (obligatorio).

### `csp` (opcional): la Content-Security-Policy esperada

Si el proyecto tiene el script `csp`, tiene que imprimir en una sola línea la `Content-Security-Policy` que el servidor debe enviar, por ejemplo desde el mismo módulo del que sale la política del proyecto:

```json
"csp": "node -e \"import('./scripts/csp.mjs').then((m) => console.log(m.CONTENT_SECURITY_POLICY))\""
```

Después de desplegar, la cabecera tiene que llegar una sola vez y con exactamente ese valor. La política la envía el servidor (en la Pi, el Caddyfile), así que, si el proyecto la cambia, hay que cambiar el Caddyfile **antes** de fusionar; si no, el despliegue sale pero la comprobación falla y muestra las dos políticas. Sin el script, no se comprueba la `Content-Security-Policy`.

## Qué hace

1. **`verify`** (en PR y en push): `npm ci`, scripts del contrato, compilación y comprobación de la salida (`index.html` presente, o el de cada idioma con `locales`; sin enlaces simbólicos). Añade `version.json` con el commit, lee la política esperada si existe el script `csp` y guarda la web como artefacto.
2. **`deploy`** (solo con push a `main`, en el entorno `production`):
   - Entra en la tailnet como nodo efímero con `tag:ci`, sin secretos de Tailscale.
   - Sube la web por `rsync` a `entrante/<sitio>.<commit>/` y después la petición a `peticiones/`. La clave solo puede escribir en `/srv/deploy`: ni leer ni borrar.
   - La Pi valida, copia y activa la versión, y avisa por ntfy.
   - Espera a que `https://<dominio>/version.json` tenga el commit nuevo y comprueba las cabeceras de seguridad, y la `Content-Security-Policy` si el proyecto tiene el script `csp`.

## Revisión de los workflows

Cada PR y cada push a `main` de este repositorio pasan por [actionlint](https://github.com/rhysd/actionlint) (`.github/workflows/lint.yml`), con shellcheck para los scripts de `run:`. Los errores salen como anotaciones en el fichero y la línea. El binario está fijado por versión y SHA-256 y Dependabot no lo actualiza: se cambia a mano, con los dos valores a la vez.

Para revisar en local antes de subir: el ejecutable de las releases de actionlint (y shellcheck en el `PATH`), desde la raíz del repositorio, sin argumentos.

## Versiones

Etiquetas `vX.Y.Z`. Un cambio que obligue a tocar el `ci.yml` de los proyectos (entradas nuevas obligatorias, nombres distintos) sube la versión mayor.
