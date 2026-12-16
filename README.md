# MVP Studio IA · extracción de stems integrada con MVP Studio Voces

Aplicación FastAPI que conserva el procesamiento de separación de pistas en Render:
- Subida de MP3, WAV, FLAC, AAC y otros audios permitidos.
- Descarga desde YouTube, Drive, Dropbox y MEGA.
- Modelos disponibles, progreso, cola, cancelación y enlaces de resultados.
- Limpieza de archivos temporales y límite de trabajos simultáneos.

## Acceso: un solo inicio de sesión

La antigua pantalla de usuario y contraseña de este repositorio se ha eliminado. Ahora:
1. El usuario inicia sesión **solo** en https://studiomvpia.online.
2. En el menú **Herramientas → Extraer stems** abre `/herramientas/stems`.
3. El servidor Node de MVP verifica su cookie `mvp_studio_session` y actúa como proxy de transmisión.
4. El backend FastAPI vuelve a validar la cookie contra `https://studiomvpia.online/api/session-check` antes de permitir solicitudes, revisar trabajos o servir recursos.
5. Si el inicio de sesión fue reemplazado o caducó, la extracción deja de estar autorizada.

La cookie es **HttpOnly, Secure y SameSite=Strict** cuando el sitio principal usa HTTPS.
Las contraseñas no se envían a la aplicación de stems y los tokens **nunca** van en URL.
El enlace directo al servicio Render no concede acceso ni permite iniciar sesión por separado.

## Configuración necesaria en Render

En el **servicio Render de MVP Studio Voces** (el que sirve `studiomvpia.online`), crear:

- `STEMS_SERVICE_URL` = URL HTTPS exacta del servicio Render de este proyecto, sin slash al final (ejemplo orientativo: `https://TU-SERVICIO.onrender.com`).

En el **servicio Render de stems**, conservar las claves que ya usa el motor de separación:

- `CONTROL_SCRIPT_URL` = enlace del Apps Script utilizado para administrar las API del motor.
- `CONTROL_BACKEND_SECRET` = secreto existente de ese servicio.
- `MVP_PORTAL_SESSION_URL` = opcional, predeterminado `https://studiomvpia.online/api/session-check`.

No crear una segunda base de contraseñas: la sesión y los usuarios provienen de MVP Studio Voces. No reemplazar ni revelar secretos en GitHub.

## Rutas

- Portal: `https://studiomvpia.online/herramientas/stems`
- API a través del portal: `/herramientas/stems/api/...`
- Salud técnica directa del servicio: `/api/health` (no contiene datos de usuarios).

Solo el endpoint de salud es público en el backend. Las rutas del editor, del separador y la API están protegidas por el portal.

## Consideraciones operativas

Los audios cargados desde el navegador atraviesan el proxy de MVP en **streaming** hacia Render de stems. No se decodifican ni mezclan en el servidor de voces, pero sí consumen tráfico de red.
Los resultados originales se descargan desde el proveedor de separación; esos enlaces externos dependen de las reglas y vencimiento de dicho proveedor.

Para verificar la integración, prueba una cuenta válida, otra sin sesión y una sesión reemplazada en un segundo navegador.
