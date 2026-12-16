<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/5345ba53-027c-4d52-89c2-dc8aa7a2e554

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`


## Gemini Multi API Key Manager

- First launch seeds KEY 1, KEY 2 and KEY 3 with the configured Gemini API keys.
- The header button opens a dark cyan key manager. Full API key values are never returned to the renderer.
- Built-in slots can be cleared or replaced in place; newly added keys receive KEY 4, KEY 5, and so on.
- Keys persist under Electron `app.getPath('userData')` in `gemini-keys.json`; development mode uses `~/.b-studio-ai/`.
- Gemini transcription and storyboard operations retry with the next key after quota/rate-limit errors (429). A limited key is cooled down for one hour.
- Key-management API routes are restricted to loopback requests.
