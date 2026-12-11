# ARTEX — Ready-to-Deploy Vercel Bundle

## Included Files
- `vercel.json`: Routes all incoming traffic (`/`, `/api/health`, `/api/papers`, `/api/modules`) to `api/index.py`.
- `api/index.py`: Official Vercel Python Serverless Function entrypoint exporting the Flask `app`.
- `api_flask.py`: Flask API server with CORS headers, `/api/health`, `/api/papers`, `/api/modules`, and root UI route `/`.
- `fetch_real_papers.py`: OpenAlex paper harvester & SQLite storage configured to use `/tmp` on Vercel (avoiding read-only filesystem errors).
- `run_unified_syllabus.py`: All 9 ARTEX research intelligence modules.
- `public/index.html`: Interactive ARTEX 9-Module Research Studio web frontend.
- `requirements.txt`: Python dependencies (`Flask`, `networkx`, `pypdf`).

## How to Deploy on Vercel without Errors
1. Extract this ZIP archive into a folder (or push its contents to a GitHub repository).
2. In Vercel, import the project (Framework Preset: **Other**, Root Directory: `./`).
3. Click **Deploy**.
4. Make sure **Settings → Deployment Protection** is disabled (or set to Standard Protection only for preview URLs) so your public `*.vercel.app` URL opens directly without a Vercel login prompt.
