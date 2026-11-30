# Spec Delta

## ADDED Requirements

### Requirement: Versión de Node declarada

El fichero `web/package.json` SHALL declarar el campo `engines.node` con el valor `>=22.23.4`, igual al mínimo más restrictivo exigido por las dependencias resueltas en `web/package-lock.json`.

#### Scenario: Campo engines presente

- **WHEN** se lee `web/package.json`
- **THEN** contiene `"engines": { "node": ">=22.23.4" }`

#### Scenario: Instalación con una versión de Node inferior

- **WHEN** se ejecuta `npm ci` en `web/` con una versión de Node inferior a 22.23.4
- **THEN** npm muestra un aviso `EBADENGINE` que identifica el rango requerido

### Requirement: Instalación reproducible

El repositorio MUST versionar `web/package-lock.json`, de modo que `npm ci` en `web/` instale exactamente las versiones resueltas en él.

#### Scenario: Clon nuevo

- **WHEN** se clona el repositorio y se ejecuta `npm ci` dentro de `web/`
- **THEN** la instalación usa `web/package-lock.json` sin modificarlo
- **AND** `npm run build` genera el sitio en `web/dist/`

## MODIFIED Requirements

### Requirement: Artefactos de build fuera de git

Los directorios `web/dist/`, `web/.astro/` y `web/node_modules/` SHALL quedar excluidos del control de versiones mediante `web/.gitignore`. El fichero `web/package-lock.json` MUST NOT quedar excluido por ningún `.gitignore`; los lockfiles de otros gestores (`yarn.lock`, `bun.lock`) SHALL seguir excluidos mediante el `.gitignore` raíz.

#### Scenario: Estado de git tras un build

- **WHEN** se ejecuta `npm run build` y después `git status`
- **THEN** `web/dist/`, `web/.astro/` y `web/node_modules/` no aparecen como cambios

#### Scenario: Lockfile no ignorado

- **WHEN** se ejecuta `git check-ignore web/package-lock.json`
- **THEN** no devuelve coincidencias
- **AND** `git ls-files web/package-lock.json` lo lista como versionado

## REMOVED Requirements

### Requirement: Restricción de versión de Node solo en el lockfile

**Reason**: La versión de Node pasa a declararse explícitamente en `web/package.json`.

**Migration**: Consultar el requisito "Versión de Node declarada".
