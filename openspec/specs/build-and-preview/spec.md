# build-and-preview Specification

## Purpose

Describe los scripts npm, las dependencias y las reglas de `.gitignore` que afectan al build y la previsualización del sitio en `web/`. Incluye la regla de `.opencode/` tal como la declara `AGENTS.md`, junto con la discrepancia observada en el repositorio, sin corregirla.

## Requirements

### Requirement: Scripts npm del sitio

El fichero `web/package.json` SHALL definir los scripts `dev`, `start` (alias de `astro dev`), `build` (`astro build`), `preview` (`astro preview`), `astro`, `manual:shots` y `manual:pdf`.

#### Scenario: Scripts disponibles

- **WHEN** se lista la sección `scripts` de `web/package.json`
- **THEN** existen los nueve scripts indicados
- **AND** `manual:shots` ejecuta `node scripts/manual-screenshots.mjs` y `manual:pdf` ejecuta `node scripts/manual-pdf.mjs`

### Requirement: Salida estática en web/dist

El comando `npm run build` MUST generar el sitio estático en `web/dist/`, porque `web/astro.config.mjs` no define la opción `output` y se usa el valor por defecto de Astro.

#### Scenario: Construcción del sitio

- **WHEN** se ejecuta `npm run build` dentro de `web/`
- **THEN** la salida se escribe en `web/dist/`
- **AND** `web/astro.config.mjs` no contiene la clave `output`

### Requirement: Dependencias declaradas

El fichero `web/package.json` SHALL declarar como dependencias `astro` `^7.4.7`, `@astrojs/starlight` `^0.42.10`, `@fontsource-variable/dm-sans` `^5.3.0` y `@fontsource/jetbrains-mono` `^5.3.0`, y como devDependency `@playwright/test` `^1.65.0`.

#### Scenario: Rangos de versión

- **WHEN** se lee `web/package.json`
- **THEN** los rangos son los indicados arriba
- **AND** el paquete tiene `"type": "module"`

#### Scenario: Versiones resueltas localmente

- **WHEN** existe `web/package-lock.json` en la copia local
- **THEN** resuelve `astro` a 7.4.7 y `@astrojs/starlight` a 0.42.10

### Requirement: Restricción de versión de Node solo en el lockfile

El fichero `web/package.json` MUST NOT declarar el campo `engines`; la restricción de versión de Node aparece únicamente en el bloque `engines` de `web/package-lock.json`, con el valor `^20.19.0 || >=22.12.0`.

#### Scenario: Comprobación del campo engines

- **WHEN** se busca `engines` en `web/package.json`
- **THEN** no hay coincidencias
- **AND** en `web/package-lock.json` aparece `"node": "^20.19.0 || >=22.12.0"`

### Requirement: Artefactos de build fuera de git

Los directorios `web/dist/`, `web/.astro/` y `web/node_modules/` SHALL quedar excluidos del control de versiones mediante `web/.gitignore`, y `web/package-lock.json` SHALL quedar excluido mediante el `.gitignore` raíz.

#### Scenario: Estado de git tras un build

- **WHEN** se ejecuta `npm run build` y después `git status`
- **THEN** `web/dist/`, `web/.astro/` y `web/node_modules/` no aparecen como cambios
- **AND** `web/package-lock.json` no aparece porque la línea 66 de `.gitignore` lo excluye

### Requirement: Regla declarada para .opencode/

`AGENTS.md` SHALL declarar que la carpeta `.opencode/` contiene configuración específica del usuario, excluida de git, y que su `.gitignore` la excluye por completo. Este requisito describe la regla declarada; la configuración real del `.gitignore` raíz no la cumple en su totalidad.

#### Scenario: Regla declarada frente a la configuración real

- **WHEN** se compara la regla de `AGENTS.md` con `.gitignore` y `git ls-files`
- **THEN** `.gitignore` lista solo subrutas concretas (`.opencode/agents/`, `.opencode/skills/`, `.opencode/cache/`, entre otras)
- **AND** `git ls-files` muestra `.opencode/agents/code-reviewer.md`, `.opencode/skills/pr.md` y `.opencode/skills/review.md` como versionados
- **AND** `git check-ignore` no devuelve coincidencias para esos tres ficheros
