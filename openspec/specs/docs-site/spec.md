# docs-site Specification

## Purpose

Describe la configuración actual del sitio Astro + Starlight que vive en `web/`: integración de Starlight, idioma, barra lateral, colección de contenido, sobrescrituras de componentes y estilos. Esta especificación refleja el estado observado en los ficheros del repositorio y no define mejoras.

## Requirements

### Requirement: Configuración base de Starlight

El sitio SHALL configurar la integración de Starlight en `web/astro.config.mjs` con el título "Aprende OpenCode", el logo `./src/assets/logo.png` y la URL base `https://open-code-everything-you-need-to-kn.vercel.app`.

#### Scenario: Lectura de la configuración base

- **WHEN** se abre `web/astro.config.mjs`
- **THEN** la integración `starlight` recibe `title: 'Aprende OpenCode'` y `logo: { src: './src/assets/logo.png' }`
- **AND** `defineConfig` recibe `site: 'https://open-code-everything-you-need-to-kn.vercel.app'`

### Requirement: Idioma español sin prefijo de ruta

El sitio MUST publicar el contenido en español usando el locale raíz de Starlight, con la etiqueta "Español" y el atributo `lang="es-ES"`.

#### Scenario: Locale raíz en español

- **WHEN** se revisa la clave `locales` de la configuración de Starlight
- **THEN** `defaultLocale` es `'root'`
- **AND** `locales.root` tiene `label: 'Español'` y `lang: 'es-ES'`
- **AND** no hay otros locales declarados

### Requirement: Barra lateral definida por grupos

La navegación lateral SHALL definirse de forma manual en `web/astro.config.mjs` mediante seis grupos con sus etiquetas en este orden: "Inicio", "Ruta de Aprendizaje", "Guías", "Avanzado", "OpenCode + OpenSpec" y "Recursos".

#### Scenario: Grupos autogenerados por directorio

- **WHEN** se construye la barra lateral de Starlight
- **THEN** los grupos "Guías", "Avanzado", "OpenCode + OpenSpec" y "Recursos" usan `autogenerate` sobre los directorios `guias`, `avanzado`, `openspec` y `recursos`
- **AND** los grupos "Inicio" y "Ruta de Aprendizaje" enlazan a páginas concretas (`/`, `/ejemplos/`, `/ruta-aprendizaje/`)

#### Scenario: Enlaces externos y ficheros estáticos en la barra lateral

- **WHEN** se revisa el grupo "OpenCode + OpenSpec"
- **THEN** contiene el enlace externo "Guía completa de OpenSpec ↗" a `https://openspec-ochre.vercel.app/` con `target="_blank"`
- **AND** el grupo "Recursos" contiene el enlace "Manual en PDF" a `/manual-opencode.pdf` con el atributo `download`

### Requirement: Colección de contenido docs

El proyecto MUST definir una única colección `docs` en `web/src/content.config.ts` que use `docsLoader()` y `docsSchema()` de `@astrojs/starlight`.

#### Scenario: Registro de la colección

- **WHEN** Astro carga los contenidos
- **THEN** `collections.docs` se crea con `loader: docsLoader()` y `schema: docsSchema()`
- **AND** no existen otras colecciones declaradas en ese fichero

### Requirement: Sobrescritura del componente Footer

El sitio SHALL sustituir el componente `Footer` de Starlight por `web/src/components/overrides/Footer.astro` mediante la clave `components` de la configuración.

#### Scenario: Footer sobrescrito

- **WHEN** Starlight renderiza el pie de página
- **THEN** usa `./src/components/overrides/Footer.astro`, que importa el `Footer` original de Starlight y añade el crédito del sitio

### Requirement: Estilos y fuentes cargados mediante customCss

La configuración SHALL cargar mediante `customCss` las fuentes `@fontsource-variable/dm-sans` y `@fontsource/jetbrains-mono` junto con la hoja `./src/styles/custom.css`, y SHALL dejar vacía la lista `social`.

#### Scenario: Carga de estilos y fuentes

- **WHEN** Starlight genera las cabeceras de la página
- **THEN** se incluyen los dos paquetes de fuentes y `custom.css` en ese orden
- **AND** `social` es un array vacío, por lo que no aparecen iconos de redes sociales
