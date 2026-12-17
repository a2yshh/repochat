# RepoChat

Ask questions about a public GitHub repository, inspect the source files behind an answer, and download proposed edits as a patch or ZIP.

**Local prototype.** Use a disposable login and a public repository you are comfortable sharing with Groq. The API stores passwords in plaintext in memory. Keep it bound to localhost.

## How it works

1. FastAPI clones the repository with GitPython and selects supported text and code files up to 500,000 bytes each.
2. Sentence Transformers embeds chunks locally with `all-MiniLM-L6-v2`. Chroma stores the vectors, paths and line ranges under `backend/chroma_data/`.
3. For each question, the API retrieves up to five chunks and sends the context and conversation history to Groq. Llama 3.3 70B streams the response to the Next.js interface.
4. Redis stores conversation history. Accounts and active repository sessions live in the API process, so restarting it can require signing up and indexing again.

The source list shows file paths. Verify line numbers in the original code. Review generated edits before applying them. RepoChat does not push commits to GitHub.

## Run locally

Use Git, Python 3.10 or 3.11, Node.js 22 with npm, a running Redis server and a [Groq API key](https://console.groq.com/keys). The commands below use PowerShell from the repository root.

### 1. Start the API

Redis defaults to `localhost:6379`. If you have Docker and need a local Redis instance, run this in a separate terminal.

```powershell
docker run --rm -p 127.0.0.1:6379:6379 redis:7-alpine
```

This temporary Redis instance loses its data when removed. Use persistent Redis storage to retain history.

```powershell
Set-Location backend
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (!(Test-Path .env)) { Copy-Item .env.sample .env }
```

Set `GROQ_API_KEY` in `backend/.env`. Adjust the Redis settings if needed. Substitute `-3.11` above if using Python 3.11.

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Check [API health](http://127.0.0.1:8000/health) and browse the [interactive API docs](http://127.0.0.1:8000/docs).

### 2. Start the web app

Open a second terminal at the repository root.

```powershell
Set-Location frontend
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The [frontend guide](frontend/README.md) covers API configuration and development checks.

### 3. Try a small repository

Create a disposable account, enter a public GitHub URL and wait for indexing. The first run downloads the embedding model. Ask “Where does this project start, and which functions does it call first?” Compare the answer with the listed files. Ask a follow-up to check conversation context.

## Project layout

| Path | Responsibility |
| --- | --- |
| [backend/main.py](backend/main.py) | API routes, sessions and background indexing |
| [backend/services](backend/services) | Cloning, chunking, retrieval, chat history and patch generation |
| [frontend/app](frontend/app) | Next.js application and chat stream handling |
| [frontend/components](frontend/components) | Repository input, chat, history and edit controls |

## Current limits

Repository scale, latency, daily throughput and onboarding impact have not been benchmarked. Model availability and quotas depend on the configured Groq account. Public deployment requires further work on authentication, session persistence and access controls.
