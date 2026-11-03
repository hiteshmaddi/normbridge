# Deploying NormBridge AI (free tier, step by step)

This puts NormBridge AI on the internet with a public URL, on free tiers only. Plan about **45 minutes** the first time; most of it is waiting for the first build.

```
 Browser ──HTTPS──► Vercel  (React UI, static)
                      │  REACT_APP_API_URL
                      ▼
            Hugging Face Space  (Docker: Flask API + waitress, Ollama for embeddings, cross-encoder re-ranker)
               │                         │
               ▼                         ▼
        Neon Postgres (free)       Groq API (free): llama-3.1-8b-instant for answers,
        policies, chunks + vectors,  llama-3.3-70b-versatile for yes/no questions
        users, conversations, evals,
        audit log, traces
```

**What changes in the cloud, and what doesn't**

- **Same:** retrieval (hybrid vector + BM25 with RRF), re-ranking, multi-document answers, follow-up rewriting, security layers, caching, evals, tracing, streaming, chat history.
- **Different:** only the "write the answer" call. A free 2-vCPU Space would need 10–30 s per answer with a local model, so the cloud uses a hosted model through an OpenAI-compatible API (Groq, about 1 s).
- **Embeddings** stay `nomic-embed-text` (Ollama inside the Space), so the vectors match the local ones.
- **OCR never runs in the cloud:** `data/ocr_cache/` ships with the image.
- **Data lives in Neon**, so it survives Space restarts. The Space rebuilds its local vector index from Postgres at every start.

You need accounts on **GitHub, Neon, Groq, Hugging Face and Vercel**. All are free; none needs a credit card at the time of writing.

---

## 0. Before you start (on your laptop)

1. The project runs locally (`run.ps1`) and `pytest` passes.
2. Push the code to GitHub (`docs/PERSONAL_LAPTOP_SETUP.md` §7). `.gitignore` already keeps `.env`, `.venv`, `node_modules`, `.local` and `chroma_db` out of git.
3. Generate the secrets you'll paste later. Keep the output somewhere safe, but **not** in the repo:

```powershell
function New-Secret($n) { -join ((48..57) + (65..90) + (97..122) | Get-Random -Count $n | ForEach-Object { [char]$_ }) }
"SESSION_SECRET=$(New-Secret 48)"; "AUDIT_SALT=$(New-Secret 24)"; "ADMIN_PASSWORD=$(New-Secret 20)"
```

## 1. Database: Neon (≈ 3 min)

1. Go to https://neon.tech → **Sign up** → **Create project** (name `normbridge`, the region closest to your users, e.g. Singapore for India).
2. **Dashboard → Connect** → copy the connection string. It looks like `postgresql://USER:PASSWORD@ep-xxx.ap-southeast-1.aws.neon.tech/neondb?sslmode=require`.

Every table is created automatically on the API's first start: policies, embeddings, users, conversations, evals, audit and traces.

**Optional: start the cloud with the same data and eval history.** Load the database snapshot into Neon *before* the first API start. The deployed Admin → Evals then shows runs #1..N, and the start-up ingestion skips the policies that are already there:

```powershell
# from the repo root on the laptop that has the snapshot (data\db_snapshot\normbridge.sql, made by make_portable_zip.ps1)
.\.local\pgsql\bin\psql.exe "postgresql://USER:PASSWORD@ep-xxx.aws.neon.tech/neondb?sslmode=require" -v ON_ERROR_STOP=1 -f data\db_snapshot\normbridge.sql
```

The snapshot also contains your local demo users and chats. Skip this step if you want the public deployment to start clean.

## 2. LLM keys: Groq (≈ 2 min)

1. Go to https://console.groq.com → **API Keys → Create API key** and copy it (starts with `gsk_`).
2. Models used:
   - `llama-3.1-8b-instant` (answers);
   - `llama-3.3-70b-versatile` (yes/no questions, where small models have a measured "yes" bias).

   Free-tier limits are per minute and per day. They're fine for a demo; see "Limits" below.

Alternative: Gemini. Use `LLM_API_BASE=https://generativelanguage.googleapis.com/v1beta/openai`, `LLM_API_MODEL=gemini-2.0-flash` and a key from https://aistudio.google.com.

## 3. API: Hugging Face Space (≈ 20 min, mostly the first build)

### 3.1 Build the Space folder

```powershell
cd <repo root>
powershell -ExecutionPolicy Bypass -File .\scripts\prepare_hf_space.ps1     # -> dist\hf-space (Dockerfile, start.sh, backend, data, evals, scripts)
pip install -U huggingface_hub
hf auth login                                                                # paste a WRITE token from https://huggingface.co/settings/tokens
```

### 3.2 Create the Space

Go to https://huggingface.co/new-space and fill in:
- **Name:** `normbridge-api`
- **SDK:** Docker → **Blank**
- **Hardware:** CPU basic (free)
- **Visibility:** Public. The API itself is protected by sign-in tokens and admin passwords; a public Space only makes the Docker build files visible. Choose Private if you prefer, but then the browser can't reach the API without extra setup.

### 3.3 Add the secrets

Go to **Settings → Variables and secrets → New secret** and add each of these. Use secrets, not variables, for anything sensitive.

| Secret | Value |
|---|---|
| `DATABASE_URL` | the Neon connection string |
| `ADMIN_USERNAME` | `admin` (or your choice) |
| `ADMIN_PASSWORD` | the generated password |
| `SESSION_SECRET` | the generated value (signs login tokens; changing it signs everyone out) |
| `AUDIT_SALT` | the generated value |
| `LLM_PROVIDER` | `openai` |
| `LLM_API_BASE` | `https://api.groq.com/openai/v1` |
| `LLM_API_KEY` | your Groq key |
| `LLM_API_MODEL` | `llama-3.1-8b-instant` |
| `YESNO_API_MODEL` | `llama-3.3-70b-versatile` |
| `CORS_ORIGINS` | `*` for now; locked down in step 5 |
| `STAFF_EMAILS` (optional) | emails allowed to read staff-only policies, comma-separated |
| `SMTP_EMAIL`, `SMTP_PASSWORD` (optional) | a Gmail address + **app password**, to email OTPs to staff. Without them, staff OTPs are printed in the Space **Logs** tab (only you can see it) |

### 3.4 Upload and watch it start

```powershell
hf upload <your-hf-username>/normbridge-api .\dist\hf-space . --repo-type=space
```

On the Space page, open **Logs**:
1. **Build** (about 10 min the first time): installs CPU PyTorch and bakes `nomic-embed-text` and the cross-encoder into the image.
2. **Start:** `NormBridge AI API (waitress…)`, then the first-run ingestion. The 20 policies are chunked and embedded into Neon (about 3–6 min on 2 vCPU). Later restarts skip this: the data is already in Neon.
3. Open `https://<your-hf-username>-normbridge-api.hf.space/health`. You should see `"status": "healthy"`, `"policies": 20` and `"vectors": 302` (the count depends on chunking settings).

## 4. UI: Vercel (≈ 5 min)

1. Go to https://vercel.com/new → **Import** your GitHub repo.
2. **Root Directory:** `frontend`. The framework (Create React App) is detected and `npm run build` works as-is.
3. **Environment Variables:** `REACT_APP_API_URL` = `https://<your-hf-username>-normbridge-api.hf.space` (no trailing slash).
   - Create React App bakes this in at **build** time. If you change it later, redeploy.
4. **Deploy.** `frontend/vercel.json` already rewrites every path to the SPA, so `/admin` works on refresh.

## 5. Lock CORS

In the Space secrets, set `CORS_ORIGINS=https://<your-app>.vercel.app` (add more origins comma-separated, e.g. a custom domain). Then **Restart this Space** (Settings → Factory reboot isn't needed; a restart is enough).

## 6. Verify (5 min)

| # | Do | Expected |
|---|---|---|
| 1 | Open the Vercel URL and sign in with any `@srmap.edu.in` email | chat screen |
| 2 | Ask "What is the minimum attendance required to write the end semester exam?" | the answer **streams word by word**, says 75%, green "Grounded in policy" badge |
| 3 | Follow up with "And how much shortfall can be condoned?" | "Searched as…" / context line under the answer |
| 4 | Ask "Can I stay in the hostel during semester breaks?" | answer from the 70B route (model shown while streaming) |
| 5 | **Log out, sign in again, refresh; then open the URL on another browser or phone** | the same conversations are in the sidebar (they're stored in Neon, not in the browser) |
| 6 | Sign in with a `STAFF_EMAILS` address | asks for an OTP (email, or Space logs) |
| 7 | `/admin` → sign in → **Evals & Quality → Run golden set** | about 54 cases; a few minutes on Groq |
| 8 | Admin → **Security** and **Traces** | audit rows and per-stage timings for your questions |

Run the evals against the deployed API from your laptop:

```powershell
$env:ADMIN_USERNAME='admin'; $env:ADMIN_PASSWORD='<deployed admin password>'
backend\.venv\Scripts\python scripts\run_evals.py --api https://<your-hf-username>-normbridge-api.hf.space
backend\.venv\Scripts\python scripts\run_evals.py --api https://<your-hf-username>-normbridge-api.hf.space --set heldout
```

## 7. Updating the deployment

- **API:** re-run `prepare_hf_space.ps1`, then `hf upload …` again; the Space rebuilds.
  - Policies already in Neon are kept.
  - To re-chunk everything after changing chunking settings, run `python scripts/ingest_policies.py --force --api https://…hf.space` from your laptop, with `$env:ADMIN_USERNAME` / `$env:ADMIN_PASSWORD` set.
- **UI:** `git push`; Vercel redeploys automatically.
- **New policy:** Admin → Upload. Choose the audience ("Visible to"). Caches are invalidated automatically.

## Limits of the free tiers (and what happens)

| Service | Limit (at the time of writing) | Effect |
|---|---|---|
| Hugging Face Space (CPU basic) | 2 vCPU, 16 GB RAM; **sleeps after 48 h without traffic** | the first request after sleeping waits 1–2 min while it wakes; data is safe in Neon |
| Neon free | 0.5 GB storage, compute auto-suspends when idle | the first query after idle takes ~1 s; the whole project uses about 10 MB |
| Groq free | requests and tokens per minute/day, per model | heavy use (or a full eval run on the 70B model) can hit limits: the answer shows an "LLM API error". Wait a minute, or set `YESNO_API_MODEL=` (empty) to keep everything on the 8B model |
| Vercel Hobby | personal / non-commercial use | fine for a portfolio |

## Troubleshooting

| Symptom | Fix |
|---|---|
| Browser console says `CORS policy` | `CORS_ORIGINS` must exactly match the Vercel origin (`https://…vercel.app`, no trailing slash); restart the Space |
| Everyone is signed out | `SESSION_SECRET` changed or isn't set. Set it once and keep it |
| The answer appears all at once instead of streaming | something between the browser and the API is buffering. The API sends `X-Accel-Buffering: no`; if you added a custom proxy, disable response buffering for `/chat/stream`. The UI also falls back to the normal endpoint automatically |
| `/health` shows `"policies": 0` for a long time | check Logs for the ingestion lines. If `DATABASE_URL` is wrong, the API won't start at all |
| Build fails while installing torch | re-run the build (transient PyPI errors). The Dockerfile uses the CPU wheel index, about 200 MB |
| "LLM API error (429)" | Groq rate limit; see Limits |
| Staff user doesn't get an OTP email | set `SMTP_EMAIL`/`SMTP_PASSWORD` (Gmail **app password**, not your normal password), or read the OTP in the Space logs |

## Security checklist for a public deployment

- [ ] Strong `ADMIN_PASSWORD`, `SESSION_SECRET` and `AUDIT_SALT` set as **secrets**; no `.env` in git.
- [ ] `CORS_ORIGINS` set to your UI's origin only.
- [ ] HTTPS everywhere (Vercel and Spaces provide it).
- [ ] The synthetic eval users (`evals@…`, `evals.staff@…`) exist only for evals; don't hand them out.
- [ ] Known trade-off: the session token is kept in `localStorage` (simple and works cross-site). For production, move it to an httpOnly cookie with CSRF protection.

## Running the cloud configuration locally (optional)

Point a local `.env` at Neon and Groq, then run `run.ps1`:

```
DATABASE_URL=postgresql://...neon.tech/neondb?sslmode=require
LLM_PROVIDER=openai
LLM_API_BASE=https://api.groq.com/openai/v1
LLM_API_KEY=gsk_...
LLM_API_MODEL=llama-3.1-8b-instant
YESNO_API_MODEL=llama-3.3-70b-versatile
```

You can also test the hosted-LLM code path with **no** account: Ollama exposes the same API, so set `LLM_API_BASE=http://127.0.0.1:11434/v1`, `LLM_API_KEY=ollama`, `LLM_API_MODEL=qwen2.5:1.5b` and `YESNO_API_MODEL=qwen2.5:3b`. This setup was used to verify the cloud path (streaming, routing, history) before deploying.
