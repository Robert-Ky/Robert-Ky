# Consciousness Mirror

This repository includes Robert K. Kyambi's portfolio website and the Consciousness Mirror reflection app.

## Portfolio and hosting

The portfolio is designed to be the GitHub Pages homepage. GitHub Actions builds and deploys `frontend/` on every push to `main` and can also be run manually from the Actions tab. Once GitHub Pages is enabled for this repository, the site URL will be [https://robert-ky.github.io/Robert-Ky/](https://robert-ky.github.io/Robert-Ky/). The Consciousness Mirror frontend remains available at `/app.html`.

To activate hosting, set the Pages source to **GitHub Actions** in **Settings → Pages**. The session's GitHub integration cannot change that repository setting, so the first deployment will publish after it is enabled.

## Stack

- React 18 + TypeScript frontend powered by Vite
- Tailwind-inspired CSS and polished card/button/input UI patterns
- Node.js + Express backend
- Anthropic Claude API integration with a local fallback when no API key is configured
- Optional MongoDB persistence, with in-memory storage for local demos
- JWT demo authentication endpoint

## Quick start

```bash
npm install
cp .env.example backend/.env
npm run dev
```

Frontend: http://localhost:5173  
Backend: http://localhost:4000

The portfolio source is `frontend/index.html`; Vite serves it at `/` and the existing reflection app at `/app.html`.

## Environment

```bash
ANTHROPIC_API_KEY=sk-ant-...
CLAUDE_MODEL=claude-sonnet-4-6
MONGODB_URI=mongodb://localhost:27017/consciousness-mirror
JWT_SECRET=replace-me
FRONTEND_ORIGIN=http://localhost:5173
```

## Reflection flows

The app includes flows for values, emotions, decisions, purpose, and blind spots. The system prompt asks Claude to deepen reflection progressively while avoiding judgment, diagnosis, and toxic positivity.

## Safety

The backend detects common self-harm phrasing and returns a supportive crisis-resource response instead of continuing normal reflection.
