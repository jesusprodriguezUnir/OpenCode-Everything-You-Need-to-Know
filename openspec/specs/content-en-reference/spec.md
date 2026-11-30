# content-en-reference Specification

## Purpose

Describe los guías en inglés de `docs/*.md`, que actúan como material de referencia del repositorio, y su relación con el sitio en español de `web/`. Documenta solo las relaciones observadas: enlaces desde el README y correspondencia temática por nombre.

## Requirements

### Requirement: Guías de referencia en inglés

El directorio `docs/` SHALL contener diez guías en formato Markdown escritas en inglés, usadas como material de referencia: `AGENTS-GUIDE.md`, `COMMANDS-REFERENCE.md`, `FAQ-TROUBLESHOOTING.md`, `MCP-GUIDE.md`, `MIGRATION-GUIDE.md`, `QUICKSTART.md`, `SKILLS-GUIDE.md`, `TUI-MASTERY.md`, `WORKFLOWS.md` y `ZEN-GUIDE.md`.

#### Scenario: Inventario de guías de referencia

- **WHEN** se listan los ficheros de `docs/`
- **THEN** aparecen exactamente esas diez guías Markdown
- **AND** el título de primer nivel de `QUICKSTART.md` es "OpenCode Quick Start Guide"

### Requirement: Independencia del build del sitio

El sitio de `web/` MUST NOT leer ni procesar ficheros de `docs/` durante `astro build`, ya que la colección `docs` solo carga contenido de `web/src/content/docs/`.

#### Scenario: Búsqueda de referencias a docs en web

- **WHEN** se busca la cadena `docs/` o `../docs` dentro de `web/` excluyendo `node_modules`, `dist` y `.astro`
- **THEN** no aparece ninguna referencia que cargue contenido de `docs/`

### Requirement: Correspondencia temática con el sitio en español

Las guías de `docs/` SHALL mantener una correspondencia temática con las páginas de `web/src/content/docs/` según su nombre y título, sin sincronización automática entre ambas.

#### Scenario: Pares temáticos observados

- **WHEN** se comparan los nombres de `docs/` con los de `web/src/content/docs/`
- **THEN** `QUICKSTART.md` se corresponde con `guias/inicio-rapido.md`, `ZEN-GUIDE.md` con `guias/zen.md`, `TUI-MASTERY.md` con `guias/tui.md` y `SKILLS-GUIDE.md` con `guias/skills.md`
- **AND** `docs/` no tiene equivalente para `guias/configuracion.md` ni para las páginas de `openspec/`

#### Scenario: Sin mecanismo de sincronización

- **WHEN** se revisan `web/package.json`, `web/astro.config.mjs` y los scripts de `web/scripts/`
- **THEN** no existe ningún paso que copie, traduzca o sincronice contenido entre `docs/` y `web/`

### Requirement: Enlaces desde el README a las guías de referencia

El fichero `README.md` del repositorio SHALL enlazar a las guías de `docs/` (por ejemplo `docs/ZEN-GUIDE.md`, `docs/TUI-MASTERY.md`, `docs/AGENTS-GUIDE.md` y `docs/SKILLS-GUIDE.md`) y a los directorios `.opencode/agents/` y `.opencode/skills/`.

#### Scenario: Enlaces de sección en el README

- **WHEN** se busca `docs/` en `README.md`
- **THEN** aparecen enlaces a `docs/ZEN-GUIDE.md`, `docs/TUI-MASTERY.md`, `docs/AGENTS-GUIDE.md` y `docs/SKILLS-GUIDE.md`
- **AND** aparecen los enlaces "Agent Templates" a `.opencode/agents/` y "Skill Examples" a `.opencode/skills/`
