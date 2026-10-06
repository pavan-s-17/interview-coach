# Prepwise — Interview Coach

A responsive interview practice application made with HTML, CSS, and vanilla JavaScript, with an optional Node.js server for AI-generated questions and feedback.

## Run it

For the full AI experience, use Node.js 20 or later:

1. Copy `.env.example` values into your shell or deployment secret manager. Set `OPENAI_API_KEY` and, optionally, `OPENAI_MODEL`.
2. Start the app with `npm start` from this folder.
3. Open `http://127.0.0.1:4173`.

The server uses Node's built-in modules and `fetch`; no package installation is needed. Without a key, the app uses its built-in questions and local rubric. Opening `index.html` directly also works, but the AI API is available only through the server. For microphone support, use `localhost` or HTTPS and grant microphone access.

## Project structure

```text
interview-coach/
├── index.html     # Dashboard, practice, and history views
├── styles.css     # Responsive layout and visual styling
├── app.js         # Session flow, browser speech input, local fallback, saved progress
├── server.mjs     # Same-origin static server and server-side AI endpoints
├── package.json   # Node start command and runtime requirement
├── .env.example   # Environment variable names; never put real keys here
├── .gitignore     # Excludes local secrets and generated dependencies
└── README.md      # Setup and deployment notes
```

## Included

- Student profile fields for name, branch, target company, and role focus.
- Role-specific question generation with quick and full sessions (AI when configured, bundled questions as fallback).
- Typed answers and browser speech recognition where available.
- Per-answer feedback with a score, strengths, improvement areas, and a next-step suggestion (AI when configured, transparent local heuristic as fallback).
- Progress metrics, score chart, focus areas, session history, and sample student sessions.
- Responsive navigation and layouts for small screens.
- Profile and completed session data saved in browser `localStorage`.

## AI, privacy, and deployment

The server exposes `POST /api/questions` and `POST /api/evaluate`. It sends only the role, branch, company, question, and answer needed for coaching to the OpenAI Responses API. Requests set `store:false`; student answers are not saved on the server. The browser keeps profile and session summaries in local `localStorage`. Tell students when AI is enabled and obtain any consent required for your setting before sending answers to a provider.

The AI key remains server-side, output uses a JSON schema, and the server validates inputs, caps request size, applies a basic per-process rate limit, and times out slow API requests. The included rate limit is intended for a single-process demo. Before public deployment, add user authentication, a shared rate limiter, CSRF/origin protections appropriate to your hosting, abuse monitoring, HTTPS, and a privacy/retention policy. Never put API keys in `app.js` or browser code.

If no key is configured or the AI endpoint fails, the app continues with bundled questions and the commented local scoring rubric in `evaluateAnswer()`.

## Browser notes

Speech input uses the browser Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`). Availability and language support vary by browser; the text answer field remains available as a fallback. Google Fonts are loaded from their hosted stylesheet; system fallbacks are defined in CSS.
