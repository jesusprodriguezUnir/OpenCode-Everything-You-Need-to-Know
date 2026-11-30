# content-es Specification

## Purpose

Describe el contenido en español publicado en `web/src/content/docs/`: secciones, convenciones de frontmatter y la regla de idioma declarada en `AGENTS.md`. Recoge únicamente lo que existe hoy en el repositorio.

## Requirements

### Requirement: Secciones del contenido en español

El contenido publicado SHALL organizarse en las secciones presentes en `web/src/content/docs/`: `index.md`, `ruta-aprendizaje.md`, `ejemplos/index.md`, `guias/` (6 páginas), `avanzado/` (5 páginas), `openspec/` (4 páginas) y `recursos/videos.mdx`.

#### Scenario: Inventario de secciones

- **WHEN** se listan los ficheros de `web/src/content/docs/`
- **THEN** existen 19 páginas en total
- **AND** `guias/` contiene `agentes.md`, `configuracion.md`, `inicio-rapido.md`, `skills.md`, `tui.md` y `zen.md`
- **AND** `avanzado/` contiene `comandos.md`, `faq.md`, `mcp.md`, `migracion.md` y `workflows.md`
- **AND** `openspec/` contiene `index.md`, `instalacion.md`, `flujo-de-trabajo.md` y `comandos-cli.md`

### Requirement: Frontmatter obligatorio de título y descripción

Cada página de `web/src/content/docs/` MUST declarar en su frontmatter los campos `title` y `description`, y no SHALL usar otros campos de frontmatter.

#### Scenario: Página con frontmatter estándar

- **WHEN** se lee el frontmatter de cualquiera de las 19 páginas
- **THEN** aparecen `title:` y `description:` en el bloque inicial delimitado por `---`
- **AND** el único otro campo encontrado es `template: splash` con `hero:` en `index.md`

### Requirement: Página de inicio con plantilla splash

La página de inicio `web/src/content/docs/index.md` SHALL usar `template: splash` con un bloque `hero` que contenga `tagline` y `actions`.

#### Scenario: Renderizado de la portada

- **WHEN** Starlight renderiza la ruta `/`
- **THEN** aplica la plantilla splash definida en `index.md`
- **AND** muestra el `tagline` "Tu asistente de programación con IA en la terminal, sin dependencia de un único proveedor"

### Requirement: Idioma español en todo el contenido

Los textos del contenido SHALL estar redactados en español, conforme a la regla `Language: Spanish in web/` de `AGENTS.md`. Los bloques de código y los nombres de comandos MAY conservar su forma original en inglés.

#### Scenario: Redacción de una guía

- **WHEN** se revisa el cuerpo de una página de `guias/`, `avanzado/` u `openspec/`
- **THEN** la prosa está en español
- **AND** los comandos, rutas y nombres de herramientas aparecen tal cual en los bloques de código

### Requirement: Ruta de aprendizaje de cuatro semanas

La página `web/src/content/docs/ruta-aprendizaje.md` SHALL presentarse como un plan de cuatro semanas para dominar OpenCode V2, según su `description`.

#### Scenario: Descripción de la ruta

- **WHEN** se lee el frontmatter de `ruta-aprendizaje.md`
- **THEN** `description` es "Un plan de cuatro semanas para dominar OpenCode V2"
- **AND** la página es accesible desde el grupo "Ruta de Aprendizaje" de la barra lateral
