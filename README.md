# WhatsApp Bot Mistral (Backend)

API de reservas con integración de WhatsApp (Cloud API), Mistral LLM y Google Calendar.
Estructura completa, lista para ejecutar.

## Requisitos
- Node.js 18+
- MongoDB (local o Atlas)
- Cuenta Meta WhatsApp Cloud API (o sustituir por tu proveedor)
- Clave API de Mistral (https://docs.mistral.ai)
- Credenciales de Google Calendar (opcional)

## Configuración
1. Copia `.env.example` a `.env` y rellena las variables.
2. Instala dependencias:
   ```bash
   cd backend
   npm install
   ```
3. Inicia en desarrollo:
   ```bash
   npm run dev
   ```
4. Producción:
   ```bash
   npm start
   ```

## Rutas principales
- `POST /api/auth/register` — crear usuario
- `POST /api/auth/login` — login, devuelve JWT
- `GET /api/appointments` — listar (auth)
- `POST /api/appointments` — crear (auth)
- `GET /api/business` — listar negocios
- `POST /api/business` — crear negocio (auth)
- `GET /webhook/whatsapp` — verificación webhook (WhatsApp Cloud API)
- `POST /webhook/whatsapp` — recepción de mensajes

## Notas
- `services/whatsappService.js` implementa Cloud API de Meta por defecto. Puedes adaptar a Twilio/PyWhatKit creando otro provider que cumpla la misma interfaz.
- `services/mistralService.js` expone `chat()` para orquestar respuestas.
- `services/calendarService.js` incluye ayuda para crear eventos, opcional.
