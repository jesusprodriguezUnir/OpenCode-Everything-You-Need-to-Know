# site-branding Specification

## Purpose

Describe la identidad visual del sitio: el crédito de autoría en el pie de página, el logo, la paleta y tipografía definidas en `web/src/styles/custom.css`, y su reutilización en el manual imprimible. Solo recoge lo implementado hoy.

## Requirements

### Requirement: Crédito de autoría en el pie de página

El componente `web/src/components/overrides/Footer.astro` SHALL renderizar el pie de Starlight original seguido de un párrafo `p.site-credit` con el texto "Diseño y desarrollo web:" y un enlace a `https://webdespega.com/` que abre en pestaña nueva con `rel="noopener"`.

#### Scenario: Pie de página en el sitio

- **WHEN** se renderiza cualquier página del sitio
- **THEN** el pie muestra el componente `Default` de Starlight y, debajo, el párrafo "Diseño y desarrollo web: webdespega.com"
- **AND** el enlace usa `target="_blank"` y `rel="noopener"`

#### Scenario: Crédito en el manual

- **WHEN** se renderiza la portada de `/manual/`
- **THEN** aparece "Diseño y desarrollo: webdespega.com" enlazado a `https://webdespega.com/`

### Requirement: Logo del sitio

El sitio SHALL usar `web/src/assets/logo.png` como logo de Starlight, según la clave `logo` de `web/astro.config.mjs`.

#### Scenario: Logo en la cabecera

- **WHEN** Starlight renderiza la cabecera
- **THEN** muestra `./src/assets/logo.png` como logo del sitio

### Requirement: Paleta de acento en modo oscuro y claro

El fichero `web/src/styles/custom.css` MUST definir los colores como variables CSS, con el tema oscuro por defecto en `:root` y el tema claro en `:root[data-theme='light']`, usando el acento azul `hsl(217, 91%, 60%)` en oscuro y `hsl(217, 91%, 50%)` en claro.

#### Scenario: Cambio de tema

- **WHEN** el atributo `data-theme` del documento vale `light`
- **THEN** se aplican las variables de `:root[data-theme='light']`, incluido `--sl-color-accent: hsl(217, 91%, 50%)`
- **AND** en otro caso se aplican las variables de `:root`, con `--sl-color-accent: hsl(217, 91%, 60%)`

### Requirement: Tipografía DM Sans y JetBrains Mono

La hoja `custom.css` SHALL fijar `--sl-font` en `'DM Sans Variable'` y `--sl-font-mono` en `'JetBrains Mono'`, con respaldo a fuentes del sistema.

#### Scenario: Texto y código

- **WHEN** se renderiza texto normal
- **THEN** se usa DM Sans Variable con respaldo `system-ui, sans-serif`
- **AND** el código usa JetBrains Mono con respaldo `ui-monospace`, `Cascadia Code`, `Fira Code` y `monospace`

### Requirement: Estilos de impresión y móvil

La hoja `custom.css` MUST incluir reglas `@media (max-width: 50em)` para adaptar el diseño a pantallas estrechas y un bloque `@media print` para la impresión.

#### Scenario: Vista en pantalla estrecha

- **WHEN** el ancho de la ventana es igual o menor que 50em
- **THEN** se aplican las reglas móviles definidas en `custom.css`

#### Scenario: Impresión

- **WHEN** se imprime una página
- **THEN** se aplican las reglas de `@media print` de `custom.css`
