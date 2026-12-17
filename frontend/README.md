# RepoChat web app

This Next.js 16 and React 19 client uses the FastAPI server described in the [local setup guide](../README.md).

## Configuration

[lib/api.ts](lib/api.ts) supplies the API base URL for login, indexing, chat and edit downloads. It defaults to `http://127.0.0.1:8000`.

To override it, copy `.env.sample` to `.env.local` in this directory and set `NEXT_PUBLIC_API_URL` to the server origin without an `/api` suffix. Restart the dev server after changes. Production builds embed this value at build time. Keep all credentials in the backend.

Use `http://localhost:3000` for the web app with the current API CORS settings.

## Commands

Run these from `frontend/` after installing dependencies with `npm ci`.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run lint` | Check ESLint rules |
| `npx tsc --noEmit` | Check TypeScript |
| `npm run build` | Create a production build |
| `npm start` | Serve an existing production build |
