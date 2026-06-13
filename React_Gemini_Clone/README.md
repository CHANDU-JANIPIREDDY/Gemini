# Gemini Clone

A full-stack ChatGPT/Gemini-style chatbot built with React + Vite on the frontend and Node/Express on the backend. The backend proxies requests to Google's Gemini API (`@google/genai`) so your API key is never exposed to the browser. Responses are rendered as markdown with proper formatting for lists, code blocks, headings, and inline code — just like the real Gemini.

## Features

- Conversational chat UI with prompt history sidebar and "New Chat" support
- Streaming-style typewriter response animation
- Full markdown rendering via `marked` — bullet lists, numbered lists, headings, **bold**, `inline code`, and fenced code blocks all display correctly
- Code answers render in a dark monospace code block, suitable for programming questions
- Suggestion cards on the welcome screen
- Loading skeleton while waiting for the model
- Responsive layout (works on mobile)
- Secure architecture: API key lives on the backend, loaded from a `.env` file

## Tech Stack

**Frontend**
- React 19
- Vite 7
- `marked` for markdown → HTML rendering
- Plain CSS (per-component)

**Backend**
- Node.js (uses built-in `--env-file` flag — requires Node 20.6+)
- Express 5
- `@google/genai` (official Google Generative AI SDK)
- `cors`

## Project Structure

```
React_Gemini_Clone/
├── Gemini_Clone_Backend/        # Express backend
│   ├── index.js                 # API server, /ask endpoint
│   ├── .env                     # GEMINI_API_KEY (gitignored)
│   └── package.json
├── src/
│   ├── components/
│   │   ├── Main/                # Chat area, input box, result rendering
│   │   └── Sidebar/             # New chat, recent prompts
│   ├── context/
│   │   └── context.jsx          # Global state, runChat() API caller
│   ├── config/
│   │   └── Gemini.js            # (Unused — legacy direct-SDK call)
│   ├── assets/
│   └── App.jsx
├── .env                         # VITE_BACKEND_URL
├── index.html
├── vite.config.js
└── package.json
```

## Prerequisites

- **Node.js 20.6 or newer** (the backend uses `node --env-file=.env` which was added in 20.6)
- A **Google AI Studio API key** — get one free at https://aistudio.google.com/app/apikey

## Setup

### 1. Clone and install

```bash
git clone <your-repo-url>
cd React_Gemini_Clone

# Frontend dependencies
npm install

# Backend dependencies
npm install --prefix Gemini_Clone_Backend
```

### 2. Configure environment variables

**Backend** — create `Gemini_Clone_Backend/.env`:

```
GEMINI_API_KEY=AIzaSy...your-real-key-here
```

**Frontend** — `.env` at the project root:

```
VITE_BACKEND_URL=http://localhost:8000
```

> Both `.env` files are gitignored. Never commit your API key.

### 3. Run the app

You need two terminals (or two background processes):

**Terminal 1 — backend:**
```bash
npm start --prefix Gemini_Clone_Backend
```
Backend starts on `http://localhost:8000`.

**Terminal 2 — frontend:**
```bash
npm run dev
```
Frontend starts on `http://localhost:5173` (or `5174` if 5173 is busy). Open it in your browser.

## API

The backend exposes one endpoint:

### `POST /ask`

**Request:**
```json
{ "prompt": "Write a python function to reverse a string" }
```

**Response:**
```json
{ "response": "Here is a Python function...\n```python\ndef reverse(s):\n    return s[::-1]\n```" }
```

**Error:**
```json
{ "error": "<error message from Gemini or server>" }
```

The model is configured in `Gemini_Clone_Backend/index.js` (currently `gemini-2.5-flash`). Change the `model` field there to switch models.

## Available Scripts

**Frontend** (run in project root):
- `npm run dev` — start Vite dev server with HMR
- `npm run build` — build for production into `dist/`
- `npm run preview` — preview the production build locally
- `npm run lint` — run ESLint

**Backend** (run with `--prefix Gemini_Clone_Backend` from root, or from inside that folder):
- `npm start` — start the Express server

## Troubleshooting

**`429 RESOURCE_EXHAUSTED` with `limit: 0`**
Your project has no free-tier quota for the configured model. Switch the `model` field in `Gemini_Clone_Backend/index.js` to a different one (e.g. `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-1.5-flash`).

**`403 PERMISSION_DENIED` / "Consumer ... has been suspended"**
Your API key was suspended by Google — almost always because it was committed to a public repo and auto-detected. Generate a new key at https://aistudio.google.com/app/apikey, put it in `Gemini_Clone_Backend/.env`, and restart the backend. Make sure `.env` stays gitignored.

**`API key not valid`**
The key in `.env` is wrong, malformed, or has surrounding whitespace/quotes. A valid Gemini key starts with `AIza` and is ~39 chars. Re-copy it cleanly.

**No response in the UI / `Something went wrong`**
- Check that the backend is running on port 8000 (`netstat -ano | grep 8000`).
- Check that `VITE_BACKEND_URL` in the frontend `.env` matches the backend URL. If you change it, restart `npm run dev` — Vite only reads `.env` at startup.
- Open the browser devtools Network tab and inspect the `/ask` request for the real error.

**`MODULE_TYPELESS_PACKAGE_JSON` warning on backend start**
Harmless. To silence it, add `"type": "module"` to `Gemini_Clone_Backend/package.json`.

## Security Notes

- The Gemini API key is **only** used by the backend. The frontend never sees it.
- Both `.env` files are gitignored. Verify with `git status` before committing.
- If you accidentally commit a key, **rotate it immediately** — Google's secret scanners will suspend it within minutes, but a leaked-and-unused key is still a leaked key.

## License

ISC (per `Gemini_Clone_Backend/package.json`). The frontend has no explicit license — add one if you plan to publish.
