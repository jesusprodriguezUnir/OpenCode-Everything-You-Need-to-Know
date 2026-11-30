# Tasks

## 1. Versionar el lockfile

- [x] 1.1 Eliminar la línea `package-lock.json` del `.gitignore` raíz. Verificación: `git check-ignore web/package-lock.json` no devuelve nada.
- [x] 1.2 Comprobar que `web/package-lock.json` contiene bindings opcionales multiplataforma (`@astrojs/compiler-binding-linux-x64-gnu`, `lightningcss-linux-x64-gnu`); si faltan, regenerarlo con `npm install --package-lock-only`. Verificación: ambas claves aparecen en `packages` del lockfile.

## 2. Declarar la versión de Node

- [x] 2.1 Añadir `"engines": { "node": ">=22.23.4" }` a `web/package.json`. Verificación: `node -p "require('./web/package.json').engines.node"` imprime `>=22.23.4`.

## 3. Documentación

- [x] 3.1 Actualizar la sección "Key Commands" de `AGENTS.md` para usar `npm ci` como instalación y mencionar Node `>=22.23.4`. Verificación: `AGENTS.md` contiene `npm ci` y `22.23.4`.

## 4. Verificación

- [x] 4.1 En `web/`, ejecutar `npm ci` seguido de `npm run build`. Verificación: ambos terminan con código 0, `web/dist/index.html` existe y `git status` no muestra cambios en `web/package-lock.json`.
- [x] 4.2 Ejecutar `openspec validate reproducible-build --strict`. Verificación: sin errores.

## Workflow follow-up

- Abrir PR desde `feat/openspec-reproducible-build` hacia `main`.
- Tras el merge, archivar con `openspec archive reproducible-build`.
