# RAHMAN-AI — هوش رحمان

Multilingual Dari/Persian, Pashto and English AI chat assistant created by RAIS RAHMAN.

## Features
- Chat interface with server-side OpenAI Responses API integration.
- API key stays on the server; never put it in browser code.
- Browser-local chat history, export and clear.
- Installable Progressive Web App (PWA), with offline shell cache.
- Health endpoint: /api/health.

## Run
1. Node.js 18+; run npm install.
2. Copy .env.example to .env and set OPENAI_API_KEY.
3. Run npm start and open http://localhost:3000.

## Render deployment
Build: npm install | Start: npm start. Add OPENAI_API_KEY as a secret environment variable. Optional: OPENAI_MODEL (default gpt-4.1-mini).

## Limitations
This is a web/PWA starter, not a native Android APK. It does not control the phone, read private files, send messages, or change settings. Those capabilities require a separately built Android app, explicit permission, and Android-supported APIs. Never commit .env.
