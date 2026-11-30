# Proposal

## Why

El `.gitignore` raíz excluye `package-lock.json`, así que un clon nuevo de `web/` resuelve dependencias distintas en cada instalación (`astro ^7.4.7` admite cualquier 7.x), y el build puede romperse sin que cambie el repositorio. Además, `web/package.json` no declara la versión de Node requerida: el mínimo real (`>=22.23.4`, impuesto por `astro` 7.4.7) solo es visible dentro del lockfile no versionado.

## What Changes

- Versionar `web/package-lock.json` eliminando la regla `package-lock.json` del `.gitignore` raíz (se mantienen ignorados `yarn.lock` y `bun.lock`, porque el gestor declarado es npm).
- Declarar `"engines": { "node": ">=22.23.4" }` en `web/package.json`, que es el mínimo más restrictivo entre las dependencias resueltas (`astro`, `@astrojs/mdx`, `@astrojs/prism`, `@astrojs/telemetry`).
- Documentar en `AGENTS.md` que la instalación reproducible se hace con `npm ci` y la versión mínima de Node.

## Capabilities

### New Capabilities

_Ninguna._

### Modified Capabilities

- `build-and-preview`: el lockfile pasa a estar versionado y la versión de Node pasa a declararse en `web/package.json` en lugar de existir solo en el lockfile.

## Impact

- Ficheros: `.gitignore`, `web/package.json`, `web/package-lock.json` (nuevo en git), `AGENTS.md`.
- Entornos con Node < 22.23.4 recibirán un aviso `EBADENGINE` de npm al instalar; no se bloquea la instalación.
- Plataformas de despliegue que leen `engines` (por ejemplo Vercel, referenciado en `web/.gitignore`) seleccionarán una versión de Node compatible.
