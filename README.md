# Sahabat Belajar AI

An AI study companion for students, in Indonesian. Explains a topic, draws a
diagram, and can read the answer out loud.

## Features

- **Chat** — Gemini 2.5 Flash answers questions in Indonesian.
- **Image generation** — Imagen 4 turns a description into an illustration.
- **Text to speech** — Gemini TTS reads the answer back.
- Lightweight: a single HTML file, no build step, no backend.

## Running it

1. Get a Gemini API key from Google AI Studio.
2. Open `index.html` and paste the key into the field in the app.

```bash
python3 -m http.server 8000
```

The key is kept in the browser and sent straight to Google's API from the client.
That is fine for a personal demo; anything shared with other people needs a proxy
that keeps the key on the server.
