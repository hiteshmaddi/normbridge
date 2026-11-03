# Moving NormBridge AI to your personal laptop (Windows)

This guide takes the project from this laptop to your personal Windows laptop and gets it running end to end: chat, admin, OCR and evals. **No admin rights are needed**; everything installs per-user.

---

## 0. What the personal laptop needs

| Need | Why | How (no admin) |
|---|---|---|
| Windows 10/11, 16 GB RAM recommended (8 GB works, slower) | Phi-3 (3.8B) + cross-encoder run on CPU | – |
| ~12 GB free disk | models 5.2 GB, Python venv 1.3 GB, Postgres 0.5 GB, node_modules 0.3 GB | – |
| **Node.js 20 or 22 LTS** | React dev server | `winget install OpenJS.NodeJS.LTS --scope user` (or the .zip from nodejs.org) |
| **uv** (Python manager) | creates the Python 3.11 venv; uv downloads Python 3.11 itself | `setup.ps1` installs it automatically |
| **Ollama** | local LLM, embeddings, GLM-OCR | `setup.ps1` installs it with winget (user scope) |
| PostgreSQL 16 | app database | `setup.ps1` downloads a **portable** copy into `.local\` (no installer, no service) |
| Git (optional) | to push to your GitHub | `winget install Git.Git --scope user` |

Nothing else is required. Tesseract, Poppler, EasyOCR and BitNet are optional; GLM-OCR via Ollama covers OCR.

---

## 1. On THIS laptop: make the zip

Wait until the OCR prefetch has finished, so every scanned PDF is in `data\ocr_cache` and the personal laptop never has to OCR. Then:

```powershell
cd C:\Users\KKedareswar\ai-projects\normbridge
backend\.venv\Scripts\python scripts\ocr_prefetch.py        # prints "cached" for all 20 when complete
powershell -ExecutionPolicy Bypass -File .\scripts\make_portable_zip.ps1 -NoBitNet   # PostgreSQL must be running (run.ps1 starts it)
```

This creates `C:\Users\KKedareswar\ai-projects\normbridge-portable-<date>.zip` (~12 MB).

- **It contains:**
  - the code, docs and `guides\` (the CareHarbor AI brief and the free AI-coding setup);
  - the 20 PDFs and the OCR cache;
  - the golden and held-out eval sets plus every eval report;
  - the scripts and the deploy kit;
  - **a database snapshot** (policies + vectors, users, chat history, eval runs #1..N with notes, audit, traces). `setup.ps1` restores it, so the personal laptop shows the same eval history and chats.
- **It does not contain** `.venv`, `node_modules`, the Postgres binaries/data or `.env`. Those are machine-specific and get recreated in step 3.
- Add `-IncludeEnv` only if you want to keep the same passwords; otherwise a new `.env` with fresh random passwords is created (users simply sign in again). Add `-NoDb` to leave the database snapshot out.

Transfer the zip any way you like (USB, Google Drive, email to yourself).

---

## 2. On the PERSONAL laptop: unzip

Unzip to a short path that is **not inside OneDrive**, for example `C:\Projects\normbridge`. OneDrive folders break Python package installs ("incompatible hardlinks").

```powershell
mkdir C:\Projects -Force
tar -xf "$HOME\Downloads\normbridge-portable-<date>.zip" -C C:\Projects\normbridge
cd C:\Projects\normbridge
```

If `tar` complains that the folder doesn't exist, run `mkdir C:\Projects\normbridge` first.

---

## 3. One-time setup (≈ 15–30 min, mostly downloads)

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

What it does, step by step (safe to re-run; each step skips finished work):

1. **`.env`**: copies `.env.example` and generates random `DB_PASSWORD` and `ADMIN_PASSWORD`. Open `.env` to see your admin password.
2. **Tools**: installs `uv` and Ollama if missing.
3. **PostgreSQL** (see section 5 for details):
   - downloads portable PostgreSQL 16 (~300 MB) into `.local\pgsql`;
   - initialises a data folder in `.local\pgdata`;
   - starts it (switching to port 5433+ if 5432 is busy, and saving the port to `.env`);
   - creates role `policy_user` and database `normbridge`;
   - **restores the database snapshot** from the zip (prints e.g. `20 policies, 17 eval runs, 5 conversations`). A failure is logged to `.local\db_restore.log`; `run.ps1 -Ingest` then rebuilds the policies instead.
4. **Python**: creates `backend\.venv` (Python 3.11), installs CPU-only PyTorch, then `requirements.txt`.
5. **Ollama models**:
   - `nomic-embed-text` (274 MB);
   - `qwen2.5:1.5b` (1 GB, the default answer model);
   - `qwen2.5:3b` (1.9 GB, optional, higher quality, selectable in the chat);
   - `glm-ocr` (2.7 GB).
   
   Also generates random `AUDIT_SALT` and `SESSION_SECRET` values.
6. **Frontend**: `npm install` in `frontend\`.

Useful flags:

- `-SkipModels`: skip the Ollama model downloads.
- `-SkipFrontend`: skip `npm install`.

---

## 4. Run it

```powershell
powershell -ExecutionPolicy Bypass -File .\run.ps1 -Ingest     # first time (safe: policies already restored from the snapshot are skipped)
powershell -ExecutionPolicy Bypass -File .\run.ps1             # later runs
powershell -ExecutionPolicy Bypass -File .\run.ps1 -Stop       # stop API, UI and Postgres
```

`run.ps1` starts Postgres, Ollama, the API (http://localhost:5001) and the UI (http://localhost:3000). Logs are in `.local\logs\`.

- **First start takes 1–2 minutes**: the API loads the cross-encoder and syncs ChromaDB from Postgres.
- **`-Ingest`** uploads `data\policies\*.pdf` with categories from `manifest.json`, skipping any policy that's already in the database (all 20 when the snapshot was restored).
- Without a snapshot: because the OCR results are cached, ingestion only computes embeddings (about 3–5 minutes for 20 PDFs).

### Verify

| Check | Expected |
|---|---|
| http://localhost:5001/health | `"status":"healthy"`, `"policies":20` |
| http://localhost:3000 | chat UI. Log in with any `name@srmap.edu.in` and ask *"What is the minimum attendance required to write the end semester exam?"*; the answer should say **75%** and cite `Students-Attendance-Policy.pdf` |
| http://localhost:3000/admin → **Evals & Quality** | log in with `ADMIN_USERNAME` / `ADMIN_PASSWORD` from the new `.env`. The **Eval-driven fixes** timeline and heatmap show runs #1–#17 from the snapshot. **Run golden set** adds a new run |
| `backend\.venv\Scripts\python -m pytest tests -q` | `46 passed` |

The first answer after a start can take 30–120 s on a CPU-only laptop while the model loads; later answers are faster. Repeated questions come from the semantic cache instantly.

---

## 5. Database: everything you need to know

**Where it lives.**
- The portable server is in `.local\pgsql\` and the data in `.local\pgdata\`.
- Nothing is installed system-wide, and there is no Windows service. `run.ps1` starts it and `run.ps1 -Stop` stops it.

**Connection settings** (all in `.env`):

```
DB_HOST=localhost
DB_PORT=5432            # setup.ps1 changes this to 5433+ if 5432 is taken
DB_NAME=normbridge
DB_USER=policy_user
DB_PASSWORD=<random>
# or a single URL that overrides the above (e.g. a free Neon / Supabase database):
# DATABASE_URL=postgresql://user:pass@host:5432/dbname
```

**Schema.**
- You never create tables by hand. On every start the API runs `CREATE TABLE IF NOT EXISTS` for:
  - core tables: `users`, `policies`, `embeddings`, `chat_history` (PII-masked analytics), `admin_logs`, `pending_otps`, `feedback_ratings`, `semantic_cache`;
  - eval tables: `answer_evals`, `eval_runs`, `eval_results`;
  - security / observability tables: `rag_audit`, `rag_traces`;
  - **chat history** tables: `conversations`, `conversation_messages`. This is what the sidebar shows after a refresh or sign-in. It's per user and owner-only.
- ChromaDB (`backend\chroma_db\`) is a rebuildable index. On start-up it re-syncs automatically from the `embeddings` table in Postgres.
- **The zip carries a database snapshot** (`data\db_snapshot\normbridge.sql`, made by `make_portable_zip.ps1`): all policies and vectors, users, everyone's chat history, eval runs #1..N with their notes, the audit log and traces.
  - `setup.ps1` restores it automatically into the new, still-empty database, so Admin → Evals shows the same history and users find their chats.
  - If the database already has data, the snapshot is left alone (delete `.local\pgdata` to start over).
  - The snapshot is **git-ignored**; it never goes to GitHub.
- If there's no snapshot (zip made with `-NoDb`), `run.ps1 -Ingest` re-ingests the 20 policies and history starts fresh. Use the same `DATABASE_URL` (e.g. Neon) on both machines to share live data instead.

**Data.**
- The new laptop starts with an empty database. `run.ps1 -Ingest` fills it from `data\policies`.
- Chat history and eval runs from this laptop are **not** carried over (they are test data). If you ever want to copy them:

```powershell
# on the old laptop (Postgres running)
$env:PGPASSWORD = "<DB_PASSWORD from old .env>"
.local\pgsql\bin\pg_dump.exe -h localhost -p <old DB_PORT> -U policy_user -d normbridge -Fc -f normbridge.dump
# on the new laptop, after setup.ps1 (empty database created)
$env:PGPASSWORD = "<DB_PASSWORD from new .env>"
.local\pgsql\bin\pg_restore.exe -h localhost -p <new DB_PORT> -U policy_user -d normbridge --clean --if-exists normbridge.dump
```

**Using a Postgres you already have instead.**
- Put its details in `.env` (or set `DATABASE_URL`) before running `setup.ps1`.
- When `DB_HOST` is not localhost, or `DATABASE_URL` is set, the script skips the portable Postgres.
- For a local install, create the role and database yourself:
  - `CREATE ROLE policy_user LOGIN PASSWORD '...'`
  - `CREATE DATABASE normbridge OWNER policy_user`

**Reset everything.**
- Run `run.ps1 -Stop`, then delete `.local\pgdata` and `backend\chroma_db`.
- Then run `setup.ps1` and `run.ps1 -Ingest` again.

---

## 6. Optional extras

| Want | Do |
|---|---|
| Faster answers on an NVIDIA GPU | Nothing to do; Ollama uses CUDA automatically. With a GPU you can make `qwen2.5:3b` (or bigger) the default via `OLLAMA_MODEL` |
| Another answer model in the chat's model menu | `ollama pull phi3:mini` (or any chat model); the menu lists installed models automatically |
| Staff users (who may see staff-only policies such as Employee Grievance) | `STAFF_EMAILS=a@srmap.edu.in,b@srmap.edu.in` or `STAFF_EMAIL_REGEX=...` in `.env`, then restart the API. Everyone else is a student. **Staff always sign in with an OTP**: it's emailed if `SMTP_EMAIL`/`SMTP_PASSWORD` are set, otherwise printed in the API console window (`OTP for …: 123456`) |
| Sign-in says "session expired" | Normal after `SESSION_TTL_HOURS` (default 12) or when `SESSION_SECRET` changes; just sign in again |
| Upload a staff-only policy | Admin → Upload → "Visible to: Staff only" |
| Tesseract fallback OCR | Install from https://github.com/UB-Mannheim/tesseract/wiki and set `TESSERACT_CMD=C:\...\tesseract.exe` in `.env` |
| Add more policies | Drop PDFs into `data\policies\`, add them to `scripts\fetch_policies.py` (category!), run `ocr_prefetch.py` then `ingest_policies.py` |
| Re-download the official PDFs | `python scripts\fetch_policies.py` |

---

## 7. Push to your personal GitHub

```powershell
cd C:\Projects\normbridge
git init -b main
git add .
git commit -m "feat: NormBridge AI - SRM AP policy RAG assistant with OCR and deterministic evals"
# create an EMPTY repo named normbridge on github.com (no README), then:
git remote add origin https://github.com/<your-username>/normbridge.git
git push -u origin main
```

`.gitignore` already excludes `.env`, `.venv`, `node_modules`, `.local`, `chroma_db`, `uploads` and logs, so **no passwords and no large binaries get pushed**. Before pushing, double-check with `git status` that `.env` is not listed.

---

## 8. Troubleshooting

| Symptom | Fix |
|---|---|
| `running scripts is disabled on this system` | Always launch with `powershell -ExecutionPolicy Bypass -File .\script.ps1` |
| `failed to hardlink` / `incompatible hardlinks` during setup | The project is inside OneDrive. Move it (step 2); `setup.ps1` already sets `UV_LINK_MODE=copy` |
| `Port 5001 is already in use` | `run.ps1 -Stop`, or close the old API window. Windows lets two servers share a port and requests then hit the stale one |
| Postgres `could not bind ... Permission denied` | Another Postgres owns the port. Re-run `setup.ps1`; it picks a free port and saves it to `.env` |
| `UnicodeEncodeError` on start | Already handled in `config.py`. If you still see it, run `chcp 65001` first |
| Chat says "Ollama model error" / connection refused | Start Ollama (Start menu, or `ollama serve`) and check `ollama list` shows `qwen2.5:1.5b` and `nomic-embed-text` |
| Answers are slow (> 15 s) on a CPU | Check `ollama ps` shows the model loaded. Keep `OLLAMA_HOST=http://127.0.0.1:11434` (not `localhost`: on Windows that costs ~2 s per call). Lower `PROMPT_TOP_CHUNK_WORDS` / `LLM_MAX_TOKENS` |
| `npm start` crashes on Node 23+ | Install Node 22 LTS |
| Answers time out | Raise `LLM_TIMEOUT` in `.env` (seconds; default 240) |
| A scanned PDF gives empty text | `ollama pull glm-ocr`, then `backend\.venv\Scripts\python scripts\ocr_prefetch.py` |
