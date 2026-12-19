# Smart Answer Assistant

A privacy-conscious Chrome Manifest V3 study helper. It analyzes user-submitted questions and screenshots; it never inserts answers into pages, operates invisibly, or bypasses assessment controls.

## Architecture

- `extension/`: Vite + React popup UI, browser-action dashboard, selected-text capture, local history/settings, and client-side OCR using Tesseract.js.
- `extension/public/manifest.json`: MV3 permissions and popup/service-worker/content-script declarations.
- `backend/`: Express API validates requests, applies request limits and input bounds, calls an OpenAI-compatible chat-completions endpoint using a **server-side** key, validates the structured answer payload, and returns it.
- Data flow: user explicitly submits text or an image → OCR runs locally in the extension → text is sent to the configured backend → backend calls the configured AI provider → answer returns to the popup. History remains in `chrome.storage.local` unless the user clears it. The extension does not upload raw screenshots.

## Requirements

Node.js 20+ and npm. An AI provider API key and model endpoint are needed for answer generation. OCR and the UI work without a key; analysis then reports a clear setup error.

## Install and run

1. Configure backend:
   ```sh
   cd backend
   cp .env.example .env
   # edit .env: set AI_API_KEY, AI_MODEL, and optionally AI_BASE_URL
   npm install
   npm run dev
   ```
2. Build extension in another terminal:
   ```sh
   cd extension
   npm install
   npm run build
   ```
3. In Chrome visit `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select `smart-answer-assistant/extension/dist`.
4. Open the extension and use Settings to set the backend URL (default `http://localhost:8787`). For hosted use, configure a public HTTPS backend URL; saving it prompts Chrome to grant access only to that backend origin. The extension only sends question text after the user presses Analyze; image bytes stay local for OCR.

## Configuration

Backend variables (`backend/.env`): `PORT` (8787), `AI_API_KEY` (required for AI), `AI_BASE_URL` (default OpenAI-compatible endpoint), `AI_MODEL` (provider-specific model name), `ALLOWED_ORIGINS` (comma-separated optional exact origins; leave blank for local development), `MAX_REQUEST_BYTES`.

The API key must never be placed in the extension or committed. `.env` is ignored. For providers with a different API contract, adapt `backend/src/ai.js` while retaining server-side key handling and response validation.

## Features

- Select text on a webpage and use the contextual **Ask Assistant** button, or paste/type in the popup.
- Upload an image; OCR is performed locally with Tesseract.js (English/Hindi language packs downloaded by the library as needed).
- Recognizes numbered question blocks, MCQ choices, Hindi/English text, and coding prompts; the AI may return multiple question results and an answer key.
- Includes explanations, key concepts, confidence/uncertainty, code, expected output, complexity, copy, local history, clear history, privacy controls, and error/loading states.
- History storage can be disabled or erased from Settings.

## Test

```sh
cd backend && npm test
```
Build check:
```sh
cd extension && npm run build
```
Manual test: start backend, build/load extension, enter a sample question and analyze; upload a printed question image to test OCR; select text in a normal webpage and press **Ask Assistant**; verify history persists, then disable history and clear it. Check the browser console and backend logs on errors.

## Deployment

Deploy `backend/` to any Node 20+ HTTPS host (Render, Railway, Fly.io, or a managed container). Set secrets in the host's environment-variable manager, configure `ALLOWED_ORIGINS` to the extension origin if enforced by your host/browser, and set the production backend URL in the extension settings. Do not expose the backend without rate limits/abuse controls in public deployments; this starter applies basic per-IP throttling and input size limits. Use a persistent production secret manager and HTTPS. Rebuild and reload the unpacked extension after changing source; Chrome Web Store distribution requires a developer account and store review.

## Permissions and privacy

Only `storage` and `activeTab` are required. The content script shows a small selection action and does not read whole pages or modify page content with answers. Page text is transmitted only when the user deliberately chooses the selection action; uploaded screenshots are OCR'd locally. The AI provider receives the submitted extracted text. Review its retention terms before use. No proctoring evasion, stealth overlay, or automated answer injection is implemented.
