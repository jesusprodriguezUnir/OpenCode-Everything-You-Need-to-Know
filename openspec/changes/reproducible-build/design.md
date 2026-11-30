# Design

## Context

Ver proposal.md (Why). Estado actual: la línea 66 del `.gitignore` raíz (`package-lock.json`) excluye cualquier lockfile de npm del repositorio; el único paquete npm es `web/`. El lockfile local es `lockfileVersion: 3`. Las restricciones de `engines.node` en el lockfile van desde `>=6` hasta `>=22.23.4` (`astro`, `@astrojs/mdx`, `@astrojs/prism`, `@astrojs/telemetry`).

## Goals / Non-Goals

**Goals:**
- Que `npm ci` en un clon nuevo instale el mismo árbol de dependencias que el entorno de referencia.
- Que la versión mínima de Node sea visible en `web/package.json`.

**Non-Goals:**
- Actualizar dependencias o cambiar sus rangos.
- Bloquear la instalación en versiones de Node no soportadas (`engine-strict`).
- Añadir CI o ficheros `.nvmrc`/`.node-version`.

## Decisions

- **Eliminar la línea `package-lock.json` en lugar de añadir `!web/package-lock.json`.** El proyecto usa npm como gestor declarado, así que no hay lockfiles de npm que convenga ignorar en otras rutas. Una negación añade una excepción que hay que entender; eliminar la regla es más simple. Se conservan `yarn.lock` y `bun.lock` para evitar que se cuelen lockfiles de otros gestores.
- **`engines.node` = `>=22.23.4`.** Es la intersección efectiva de todas las restricciones del lockfile (la más restrictiva domina). Alternativa descartada: `^20.19.0 || >=22.12.0`, que procede de `@astrojs/compiler-binding` pero admite versiones que `astro` 7.4.7 rechaza.
- **Sin `engine-strict`.** Convertir el aviso en error puede romper despliegues cuya imagen de Node por defecto sea anterior a 22.23.4 sin que el usuario lo controle. Se prefiere el aviso y que la plataforma de despliegue seleccione la versión a partir de `engines`.
- **Versionar el lockfile local existente** en lugar de regenerarlo desde cero: ya resuelve las versiones con las que se construyó el sitio publicado. Se valida con `npm ci` + `npm run build` antes de commitear.

## Risks / Trade-offs

- [El lockfile generado con npm 11 en Windows puede omitir binarios opcionales de otras plataformas] → Comprobar que incluye entradas `optional` multiplataforma (`@astrojs/compiler-binding-*`, `lightningcss-*`); si faltan, regenerar con `npm install --package-lock-only`.
- [Diffs grandes del lockfile en futuras actualizaciones] → Aceptado; es el coste estándar de builds reproducibles.
- [`engines` demasiado alto para algún colaborador] → Solo avisa; el colaborador puede actualizar Node.
