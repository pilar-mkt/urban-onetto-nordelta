# Landing · Raimundo Onetto en Nordelta (Urban Real Estate)

Sitio estático: `index.html` + carpeta `img/`. Se sube tal cual a cualquier hosting, sin build.

## 1. Antes de publicar
Editá el bloque `CONFIG` al principio del `<script>` en `index.html`:

```js
const WHATSAPP = '5491100000000';   // número de Urban, formato internacional sin + ni espacios
const WEBHOOK_URL = '';             // URL del webhook que registra las reservas
```

Si `WEBHOOK_URL` queda vacío, la reserva solo se manda por WhatsApp y **no queda registrada en ningún lado**: si la persona cierra WhatsApp sin enviar el mensaje, se pierde.

## 2. Cómo funciona la reserva
Todos los botones "Reservá tu lugar" abren un modal donde se elige día (9, 10 u 11 de diciembre) y horario (mañana o tarde), y se completan nombre y WhatsApp. Al confirmar:

1. **Registra la reserva**: envía un POST a `WEBHOOK_URL` (formato `application/x-www-form-urlencoded`, modo `no-cors`) **antes** de abrir WhatsApp.
2. **Mide la conversión**: dispara `fbq('track','Lead')` y `dataLayer.push({event:'reserva_onetto'})` si el Píxel de Meta o GTM están instalados en la página.
3. **Abre WhatsApp** al número de Urban con el mensaje armado (nombre, día, horario, teléfono).

### Campos que recibe el webhook
| Campo | Ejemplo |
|---|---|
| `evento` | Reunión Raimundo Onetto - Nordelta |
| `nombre` | Juan Pérez |
| `telefono` | +54 9 11 5555 5555 |
| `dia` | Miércoles 9 de diciembre |
| `horario` | Mañana / Tarde |
| `acepta_contacto` | si |
| `fecha_envio` | 2026-12-02T16:23:29.121Z (UTC) |
| `pagina` | URL de la landing |
| `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `fbclid`, `gclid` | Solo si vienen en la URL del anuncio |

## 3. Configurar el registro en GoHighLevel (recomendado)
1. **Automation → Workflows → Create Workflow → Start from scratch**.
2. Trigger: **Inbound Webhook**. Copiá la URL que genera y pegala en `WEBHOOK_URL`.
3. Hacé una reserva de prueba desde la landing publicada y en el trigger tocá **Fetch Sample Requests** para ver que lleguen los campos.
4. Agregá la acción **Create/Update Contact**: mapeá `nombre` → First Name, `telefono` → Phone, y `dia` / `horario` a campos personalizados (o a una nota).
5. Opcional: tag `onetto-nordelta`, aviso interno al asesor, mensaje de confirmación y recordatorio el día anterior.

> Verificar en la prueba que GHL lea bien los campos enviados como formulario. Si no los toma, se puede cambiar el envío a JSON.

**Alternativas**: Make o Zapier (Catch Hook) o una Google Sheet con Apps Script (`doPost(e)` leyendo `e.parameter`). Cualquier URL que acepte un POST sirve.

## 4. Limitaciones
- **No controla cupos**: la página no sabe qué horarios están ocupados; dos personas pueden pedir el mismo. Cada turno lo confirma un asesor por WhatsApp.
- **La medición** (Píxel / GTM) solo funciona si se instalan en la página.

## 5. Tipografías
Playfair Display y Outfit cargan desde Google Fonts. Neutraface Text Book es una fuente con licencia: subí `NeutrafaceText-Book.woff2` a una carpeta `fonts/` junto al `index.html`. Si no está, se usa Jost como respaldo.

## 6. Indexación
Esta versión **no** tiene `noindex`, así que Google la puede indexar. La preview en GitHub Pages sí lo tiene.
