# S.I.E — Reglas del Proyecto Web

## Arquitectura y Deploy
- Sitio estático puro (HTML5 + CSS3 + Vanilla JS) publicado en GitHub Pages desde la rama `main`.
- URL canónica única: `https://www.sie.com.ar/` (siempre `https` y `www`).
- Dos divisiones separadas:
  - `/` (`index.html`): **Manufactura Electrónica** (SMT, THT, sourcing de BOM, testing funcional, Box-Build, impresión 3D).
  - `/computacion-industrial/` (`computacion-industrial/index.html`): **Computación Industrial Mayorista** (Mini PCs Fanless, Multi-LAN y Rack 1U, Módulos OPS, Motherboards OEM / Barebone).
- **No mezclar dominios:** evitar jerga de Gerber, BOM, SMT o THT dentro de `/computacion-industrial/` (excepto el enlace de retorno a Inicio).

## Formularios y Conversión
- **Solo WhatsApp (sin EmailJS ni envío de mails):** los formularios de ambas páginas (`#formulario` y `#formulario-mayorista`) deben abrir `https://wa.me/5493513564128?text=...` con los campos armados en un mensaje legible y ofrecer enlace de respaldo en la vista de confirmación. No reintroducir `@emailjs/browser`.

## Coherencia Visual y Fidelidad de Hardware
- Mantener la pila tipográfica `--font-base` definida en `styles.css` en todas las páginas (sin Google Fonts externas en subpáginas).
- Las fotografías en `images/industrial/` deben permanecer libres de marcas de terceros.
- No agregar opciones de montaje (`Riel DIN`, `VESA`, etc.) que no figuren en las fichas reales del catálogo de equipos ofrecido por S.I.E.

## SEO y AIEO
- Al modificar servicios, líneas de hardware o preguntas frecuentes, mantener actualizados en el mismo cambio:
  - JSON-LD `@graph` en `index.html` y `computacion-industrial/index.html` (usando `Service` en `hasOfferCatalog`, nunca `Product` sin `price`).
  - `sitemap.xml`, `robots.txt`, `llms.txt` y `llms-full.txt`.
