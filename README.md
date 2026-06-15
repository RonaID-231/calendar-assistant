# 📅 Calendar Assistant PWA

Asistente de Google Calendar con IA (Claude). Escribe eventos en lenguaje natural en español y los crea directamente en tu cuenta de Google Calendar.

---

## ✨ Características

- Entiende lenguaje natural en español
- Crea eventos con fecha, hora y descripción
- Instalable como app (PWA) en desktop y móvil
- Funciona offline para la interfaz (requiere internet para crear eventos)

---

## 🚀 Deploy en Vercel o Netlify

### Opción A — Vercel (recomendado)

1. Sube los archivos a un repositorio de GitHub
2. Ve a [vercel.com](https://vercel.com) → New Project → importa tu repo
3. No necesitas configurar nada (el `vercel.json` ya está incluido)
4. Vercel te dará una URL tipo `https://tu-app.vercel.app`

### Opción B — Netlify

1. Sube los archivos a un repositorio de GitHub
2. Ve a [netlify.com](https://netlify.com) → Add new site → Import from Git
3. Build command: *(vacío)*  /  Publish directory: `.`
4. Netlify te dará una URL tipo `https://tu-app.netlify.app`

---

## 🔑 Configuración de credenciales

### 1. Google OAuth Client ID

1. Ve a [Google Cloud Console](https://console.cloud.google.com/)
2. Crea un nuevo proyecto (o usa uno existente)
3. Activa la **Google Calendar API**:
   - APIs & Services → Library → busca "Google Calendar API" → Enable
4. Crea credenciales OAuth 2.0:
   - APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client ID
   - Application type: **Web application**
   - Name: Calendar Assistant (o como quieras)
   - **Authorized JavaScript origins**: agrega tu URL de Vercel/Netlify
     ```
     https://tu-app.vercel.app
     ```
   - Guarda y copia el **Client ID**

### 2. Anthropic API Key

1. Ve a [console.anthropic.com](https://console.anthropic.com/)
2. API Keys → Create Key
3. Copia la key (empieza con `sk-ant-...`)

---

## 📱 Cómo usar la app

1. Abre tu URL de Vercel/Netlify
2. En la pantalla de setup:
   - Pega tu Google Client ID
   - Pega tu Anthropic API Key
   - Haz clic en **Guardar y continuar**
   - Haz clic en **Conectar Google Calendar** y autoriza con tu cuenta Google
3. ¡Listo! Escribe eventos en el chat

### Ejemplos de eventos

```
Reunión con Leo el miércoles 18 a las 3pm
Clase de DJ el sábado a las 6pm, 2 horas
Pagar facturas el 20 de junio
Doctor el jueves 19 a las 10:30am
```

---

## 📲 Instalar como PWA

**Chrome / Edge (desktop):**
- Aparece un ícono de instalación en la barra de direcciones
- O: menú (⋮) → Instalar Calendar Assistant

**Android:**
- Chrome → menú (⋮) → Añadir a pantalla de inicio

**iPhone / iPad:**
- Safari → Compartir (□↑) → Añadir a inicio

---

## 🗂 Estructura del proyecto

```
calendar-assistant/
├── index.html      ← App completa (HTML + CSS + JS)
├── manifest.json   ← Config PWA
├── sw.js           ← Service Worker (offline)
├── icon-192.png    ← Ícono 192×192
├── icon-512.png    ← Ícono 512×512
├── vercel.json     ← Config routing Vercel
├── netlify.toml    ← Config routing Netlify
└── README.md       ← Este archivo
```

---

## ⚠️ Notas de seguridad

- Las credenciales se guardan en `localStorage` del navegador (solo en tu dispositivo)
- El Google Token OAuth expira cada hora — la app pide re-autenticación automáticamente
- Esta app está pensada para **uso personal**; no compartas tu URL pública si no quieres que otros usen tus keys

---

## 🛠 Tecnologías

- [Claude API](https://anthropic.com) — procesamiento de lenguaje natural
- [Google Calendar API v3](https://developers.google.com/calendar) — creación de eventos
- [Google Identity Services](https://developers.google.com/identity) — OAuth 2.0
- Service Worker API — soporte PWA / offline
