# all · emmymc

Mi página de links: perfil, redes, portafolio e invitaciones a mis apps, en folders que se abren como ticket digital con código QR.

- **Página:** https://emmymc.github.io/all-emmymc/
- **Editar:** https://emmymc.github.io/all-emmymc/#ajustes (entras con tu correo y contraseña de Firebase).
  Ahí cambias tu foto, nombre, bio, logo, datos de contacto y los links (orden, color, foto y datos del ticket).
  Los cambios se guardan solos y se ven al instante.
- **Link directo a un ticket:** `…/all-emmymc/#id-del-link` (el botón de compartir del ticket lo copia).

## Cómo funciona

- `index.html`: toda la página (GitHub Pages, sin compilar nada).
- `firebase-config.js`: configuración pública del proyecto Firebase **allemmymc**.
- Los datos viven en Firestore, en el documento `paginas/emmymc`. Las fotos se achican antes de guardarse.
- `firestore.rules`: las reglas (cualquiera lee, solo tu cuenta escribe). Se pegan en Firebase → Firestore → Rules con tu UID.
- `vendor/qrcode.js`: generador de códigos QR (Kazuhiko Arase, licencia MIT).
- `img/`: íconos, isotipo y `vista-previa.jpg` (la imagen que sale al compartir el enlace).
- El tema (claro, oscuro o auto) lo elige cada visitante y se guarda en su aparato.
