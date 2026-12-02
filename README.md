# Landing · Raimundo Onetto en Nordelta (Urban Real Estate)

Sitio estático: `index.html` + carpeta `img/`. Se sube tal cual a cualquier hosting, sin build.

## Antes de publicar
Editá el bloque `CONFIG` al principio del `<script>` en `index.html`:

```js
const WHATSAPP = '5491100000000';   // número de Urban, formato internacional sin + ni espacios
const WEBHOOK_URL = '';             // URL del webhook que registra las reservas (GHL / Make / Zapier / Apps Script)
```

## Reservas
Al confirmar, el formulario:
1. Envía un POST (`application/x-www-form-urlencoded`) a `WEBHOOK_URL` con: `evento`, `nombre`, `telefono`, `dia`, `horario`, `acepta_contacto`, `fecha_envio`, `pagina` y los UTMs / fbclid / gclid si vienen en la URL.
2. Dispara `fbq('track','Lead')` y `dataLayer.push({event:'reserva_onetto'})` si el Píxel de Meta o GTM están instalados.
3. Abre WhatsApp con el mensaje armado.

## Tipografías
Playfair Display y Outfit cargan desde Google Fonts. Neutraface Text Book es una fuente con licencia: subí `NeutrafaceText-Book.woff2` a `fonts/`. Si no está, se usa Jost como respaldo.

## Indexación
Esta versión no tiene `noindex` (la preview en GitHub Pages sí).
