# Sahabat Belajar AI

An AI study companion for children, in Indonesian. Explains a topic, draws a
picture, and can read the answer out loud.

## Features

- **Chat** — answers questions in simple Indonesian, in a friendly tone for kids aged 5-10.
- **Pictures** — asking for a picture ("gambarkan ...") returns an illustration.
- **Text to speech** — the answer is read out loud with the browser's Indonesian voice.
- **Voice input** — the microphone button uses the browser's speech recognition.
- **History** — the conversation is kept in `localStorage` on the device.
- Single HTML file, no build step, no backend.

## How the AI is reached

The page is static (GitHub Pages), so there are two ways to get answers:

| Mode | Needs | Notes |
| --- | --- | --- |
| Gratis (default) | nothing | Free public endpoint. About one answer every 45 seconds per network. |
| Gemini | a free API key | Faster and smarter. Get one at [Google AI Studio](https://aistudio.google.com/app/apikey). |

Pick the mode from the gear button in the header. The key stays in the browser
and is sent straight to Google.

## Running it

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Notes

Free mode calls a public shared service, so it is rate limited and the answers
are simpler. For a classroom or a public event, use a Gemini key. Any deployment
that serves many users from one key should put a small proxy in front of the API
so the key stays on the server.
