# pdf-manual Specification

## Purpose

Describe cómo se produce el manual imprimible del sitio: la página `web/src/pages/manual.astro`, las capturas de `web/src/assets/manual/`, el PDF `web/public/manual-opencode.pdf` y los scripts `web/scripts/manual-*.mjs` invocados desde npm. Refleja el flujo actual sin proponer cambios.

## Requirements

### Requirement: Generación del PDF mediante npm run manual:pdf

El comando `npm run manual:pdf` SHALL ejecutar `web/scripts/manual-pdf.mjs`, que compila el sitio, levanta un servidor de previsualización en el puerto 4339 y escribe el PDF A4 en `web/public/manual-opencode.pdf`.

#### Scenario: Ejecución del script de PDF

- **WHEN** se ejecuta `npm run manual:pdf` desde `web/`
- **THEN** el script llama a `buildSite()`, que ejecuta `npm run build`
- **AND** abre `http://localhost:4339/manual/` con Playwright y llama a `page.pdf` con formato A4 y cabecera/pie con número de página
- **AND** registra en consola la ruta y el tamaño del PDF generado

### Requirement: Página /manual/ como fuente del PDF

La página `web/src/pages/manual.astro` MUST renderizar todas las páginas de `docs` en el orden de sus grupos `GROUPS`, que debe coincidir con la barra lateral de `astro.config.mjs`, y MUST marcarse con `robots` `noindex`.

#### Scenario: Orden y validación de capítulos

- **WHEN** se construye `/manual/`
- **THEN** los capítulos siguen el orden: Inicio (`index`, `ejemplos`), Ruta de Aprendizaje, Guías, Avanzado, OpenCode + OpenSpec y Recursos
- **AND** si un slug de `GROUPS` no existe en la colección, la construcción falla con el error "no existe en docs"

#### Scenario: Página fuera de los buscadores

- **WHEN** se renderiza `/manual/`
- **THEN** el `head` incluye `<meta name="robots" content="noindex">`

### Requirement: Capturas de pantalla generadas por npm run manual:shots

El comando `npm run manual:shots` SHALL ejecutar `web/scripts/manual-screenshots.mjs` y guardar las capturas en `web/src/assets/manual/` con viewport de 1280x800 y tema claro.

#### Scenario: Ficheros generados

- **WHEN** finaliza `npm run manual:shots`
- **THEN** existen en `web/src/assets/manual/` los PNG `home.png`, `sidebar-openspec.png`, `flujo-openspec.png`, `migracion-tabla.png` y `pie-webdespega.png`
- **AND** el tema claro se fuerza escribiendo `starlight-theme` en `localStorage` antes de cargar la página

### Requirement: Enlaces internos adaptados al PDF

El script `manual-pdf.mjs` SHALL reescribir cada enlace interno `/slug` del manual como ancla `#` a la sección correspondiente y SHALL eliminar el atributo `href` de los enlaces cuyo destino no forma parte del PDF.

#### Scenario: Enlace a un capítulo incluido

- **WHEN** el manual contiene un enlace a `/guias/tui/`
- **THEN** el enlace pasa a `#<ancla de la sección>` dentro del PDF

#### Scenario: Enlace a una página no incluida

- **WHEN** el manual contiene un enlace a una ruta sin sección en `/manual/`
- **THEN** el atributo `href` se elimina y el texto queda sin enlace

### Requirement: Pestañas impresas con su etiqueta

El script `manual-pdf.mjs` MUST imprimir todos los paneles de `starlight-tabs` y MUST etiquetar cada panel con el texto de su pestaña mediante el atributo `data-manual-tab`.

#### Scenario: Variantes PowerShell y bash

- **WHEN** una guía contiene pestañas de PowerShell y bash
- **THEN** ambas variantes aparecen en el PDF
- **AND** cada panel lleva el atributo `data-manual-tab` con el nombre de su pestaña

### Requirement: Salida pública del PDF

El PDF generado SHALL quedar en `web/public/manual-opencode.pdf` para servirse como `/manual-opencode.pdf`, y la barra lateral SHALL enlazarlo como "Manual en PDF".

#### Scenario: Descarga desde la barra lateral

- **WHEN** el visitante pulsa "Manual en PDF" en la barra lateral
- **THEN** el navegador descarga `/manual-opencode.pdf` gracias al atributo `download`
