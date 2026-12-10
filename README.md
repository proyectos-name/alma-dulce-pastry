# Alma Dulce Pastry · Bakery

Sitio web estático de presentación y catálogo para Alma Dulce, Arequipa, Perú. HTML, CSS y JavaScript nativos; sin frameworks, instalaciones, servidores de aplicación o claves API.

## Abrir localmente
Descomprime el ZIP y abre `index.html` directamente en el navegador. También puedes usar Live Server en VS Code o `python -m http.server 8000` dentro de la carpeta y acceder a `http://localhost:8000`.

## Publicar en GitHub Pages
1. Crea un repositorio público (por ejemplo `alma-dulce-pastry`).
2. Sube **el contenido de esta carpeta**, incluidos `index.html`, `assets`, `README.md` y `.nojekyll`, a la rama `main` (no una carpeta anidada).
3. En Settings > Pages, selecciona Deploy from a branch, `main`, `/(root)` y Save.
4. GitHub mostrará la URL del sitio. Verifica los enlaces y confirma que las condiciones vigentes de GitHub Pages permiten tu uso. Este es un sitio informativo, sin carrito de compra ni procesamiento de pagos.

## Actualizar la carta
Edita `assets/js/productos.js`. Cada entrada contiene id, nombre, categoría, descripción, precio e imagen. Sustituye `precio:null` por un número en soles (por ejemplo, `precio:12.50` cuando el negocio confirme el importe). Los filtros y detalles se actualizan automáticamente. Coloca las imágenes de producto en `assets/images/` y cambia `imagen` al nombre correspondiente.

## Contenido y datos
- Informe INFORMA ALMA DULCE.docx: descripción, dirección, categorías, cantidades de variedades, misión, visión y valores (propuestas académicas; obtener aprobación de la marca antes de publicación comercial).
- Capturas suministradas: teléfono de delivery 927363945, TikTok @almadulce_pastry, Rappi (buscar por nombre), logotipo recortado del perfil y nombres de roll clásico, Oreo y maracumango.
- Los enlaces de WhatsApp se construyen a partir del teléfono de delivery: confirmar que el número recibe WhatsApp antes de publicar. No se afirma que se hayan enviado mensajes.
- Los precios exactos, horarios, Instagram y Facebook no fueron aportados; no se inventaron. Se omitieron los perfiles sin confirmar. No se incluye una dirección privada de producción.
- Todas las fotos de alimentos son ilustrativas generadas mediante IA, no fotografías auténticas de la empresa. Reemplazarlas por imágenes reales cuando estén disponibles. El logo proviene de la captura compartida.
- No se incluyen testimonios, promociones, pagos o disponibilidad en tiempo real.

## Archivos
- `index.html`: todas las secciones y enlaces de contacto.
- `assets/css/styles.css`: diseño, tipografía, colores y responsive.
- `assets/js/productos.js`: catálogo editable.
- `assets/js/main.js`: navegación, filtros, búsqueda, modal de producto y mensajes de consulta.
- `assets/images/`: fotografías locales WebP y logo.

Sitio de demostración académica listo para adaptar. Confirmar autorización de marca, precios y canales comerciales antes de publicar públicamente.
