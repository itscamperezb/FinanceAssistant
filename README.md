# 🤖 Bot de Finanzas Personales — Telegram + IA

Bot de Telegram con un **agente de IA (Claude)** que registra tus gastos e ingresos en **Google Sheets** y responde preguntas sobre tus finanzas en lenguaje natural. Todo desde el chat de Telegram, sin apps extra.

> Construido con [n8n](https://n8n.io), una plataforma de automatización open-source.

---

## ✨ Qué hace

- 💬 **Registra movimientos hablando normal.** Le escribes *"gasté 20 mil en el almuerzo con tarjeta"* y el agente extrae monto, categoría, descripción y método de pago, y guarda la fila en Google Sheets.
- 📊 **Responde consultas de finanzas.** *"¿Cuánto llevo gastado este mes en comida?"* → el agente lee la hoja, suma los movimientos y te responde. Nunca inventa cifras: calcula sobre datos reales.
- 🧠 **Recuerda el contexto** de la conversación (ventana de 10 mensajes), así puedes encadenar preguntas.
- 🔒 **Privado por diseño:** el bot solo responde al ID de Telegram autorizado.

---

## 🛠️ Cómo funciona (arquitectura)

```
Telegram (mensaje entrante)
        │
        ▼
   ¿Es texto?  ── no ──▶ (se ignora)
        │ sí
        ▼
 Agente de Finanzas Personales  ◀── Claude Sonnet (modelo de lenguaje)
        │                       ◀── Memoria de conversación (buffer 10)
        │
        ├── 🧰 Registrar Gasto en Sheets   (Google Sheets · append)
        ├── 🧰 Consultar Gastos en Sheets  (Google Sheets · read)
        └── 🧰 Responder por Telegram      (envía la respuesta al chat)
```

El corazón es un **AI Agent** al que se le conectan tres herramientas. El agente decide, en cada mensaje, cuál usar: registrar un movimiento, leer el historial para responder, o simplemente contestar.

## 📦 Stack

| Componente | Tecnología |
|---|---|
| Orquestación | n8n (workflow) |
| Mensajería | Telegram Bot API |
| Cerebro | Claude (LangChain AI Agent) |
| Base de datos | Google Sheets |
| Memoria | Buffer window (contexto de conversación) |

## 🚀 Cómo probarlo tú mismo

1. Importa `bot-finanzas-personales-telegram.json` en tu instancia de n8n (**Workflows → Import from File**).
2. Reemplaza los placeholders:
   - `YOUR_TELEGRAM_USER_ID` → tu ID numérico de Telegram (así el bot solo te responde a ti).
   - `YOUR_GOOGLE_SHEET_ID` → el ID de tu Google Sheet con una hoja llamada `Gastos` y las columnas: `Fecha`, `Tipo`, `Categoria`, `Descripcion`, `Monto`, `MetodoPago`.
3. Conecta tus credenciales: **Telegram Bot**, **Google Sheets** y **Anthropic (Claude)**.
4. Activa el workflow y escríbele a tu bot por Telegram.

> ⚠️ El JSON de este repo **no incluye credenciales ni datos personales** — solo la lógica del workflow.

## 💡 Notas de diseño

- El *system prompt* define categorías válidas, obliga al agente a preguntar cuando falta el monto (no inventa datos) y le exige responder siempre vía la herramienta de Telegram.
- La memoria usa el `chat.id` como clave de sesión, así cada usuario tiene su propio contexto.

---

*Proyecto personal de automatización. Autor: [tu nombre] · [tu LinkedIn / GitHub]*
