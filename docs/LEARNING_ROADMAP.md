# NormBridge AI learning roadmap: learn the concepts while the project is built

**Goal.** By the end you can explain every box in NormBridge AI's pipeline, defend each design choice in an interview, and point to the exact code.

**Format per module.**
- Concept, then **where it lives in the code**, then **what to watch**.
- **Handwritten notes**: what to write in your notebook, by hand.
- **Self-check** (answer without looking).
- An **interview question**.

**About the video picks.** They are given as YouTube search phrases plus the creator, so links never go stale. Pick the first result from that creator. ⏱ = rough time.

**Order.** The order follows the request path, so each module builds on the previous one:

```
PDF → text (OCR) → chunks → embeddings → vector DB → retrieval → re-ranking → prompt → LLM → guardrails → cache → evals → API/UI → deploy
```

---

## Day 1: Foundations + ingestion (what happens when an admin uploads a PDF)

### M1. LLMs in one picture (tokens, context window, temperature)
- **Code:** `routes/chat.py`: the Ollama call with `temperature 0.1`, `num_ctx 4096`, `num_predict 512`.
- **Watch:**
  - "Intro to Large Language Models", **Andrej Karpathy** ⏱1h.
  - "But what is a GPT? Visual intro to transformers", **3Blue1Brown** ⏱27m.
- **Notes:** draw *prompt → tokens → model → next-token probabilities → sampling*. Define token, context window, temperature and top-p in one line each. Write why we use temperature 0.1 for policy answers.
- **Self-check:**
  - What happens when prompt + answer exceed `num_ctx`?
  - Why did GLM-OCR return only 35 words until we raised `num_ctx`?
- **Interview:** "Why a small local model (Phi-3 Mini 3.8B) instead of GPT-4?" (privacy, cost, offline, good enough when grounded by retrieval).

### M2. Running models locally with Ollama (and quantization)
- **Code:** `config.py` (`OLLAMA_*`), `setup.ps1` (model pulls), `ocr_service.extract_text_with_ollama_glmocr`.
- **Watch:** "Ollama course", **Matt Williams** (first 3 videos) ⏱40m; "LLM quantization explained" (any creator) ⏱15m.
- **Notes:** the 3 models we run and their sizes: `phi3:mini` 2.2 GB, `nomic-embed-text` 274 MB, `glm-ocr` 2.7 GB. Also the `/api/generate`, `/api/embeddings` and `/api/tags` endpoints, and Q4 vs F16 in one line.
- **Self-check:** why was OCR 100% CPU and what would a GPU change?
- **Interview:** "How would you serve this to 100 users?" (batching, a GPU box, a hosted API, caching).

### M3. Document parsing and OCR
- **Code:** `services/ocr_service.py` → `extract_text_hybrid`, `_ocr_image`, `convert_pdf_to_images`; the cache in `data/ocr_cache/`.
- **Watch:**
  - "OCR with vision language models" / "GLM-OCR" (any recent) ⏱15m.
  - "Extract text from PDF Python PyMuPDF" ⏱15m.
- **Notes:**
  - Draw the decision tree: *text layer ≥ 20 words? → use it : render page (PyMuPDF) → GLM-OCR (MLX / Ollama) → Tesseract → EasyOCR → RapidOCR*.
  - Write why we cache by SHA-256 and why 10 of 20 SRM PDFs needed OCR.
- **Self-check:**
  - What's a "text layer"?
  - Why is the OCR cache keyed by file hash and not by file name?
- **Interview:** "Your RAG answers are wrong for some documents. Where do you look first?" (ingestion and extraction quality before the model).

### M4. Chunking
- **Code:** `rag_service.chunk_text_intelligently` (section-aware, 300 words, 50 overlap).
- **Watch:** "Chunking strategies for RAG" (**Greg Kamradt**'s "5 Levels of Text Splitting") ⏱40m.
- **Notes:**
  - Fixed vs recursive vs section/semantic chunking.
  - Why overlap exists.
  - What goes wrong with tables (gap B10).
- **Self-check:**
  - What breaks if chunks are too big? Too small?
  - What metadata do we store per chunk (page, section, is_header) and why?
- **Interview:** "How do you choose chunk size?" (by eval results, not by guessing).

### M5. Embeddings and similarity
- **Code:** `rag_service.create_embedding` (nomic-embed-text, 768-d), `cosine_similarity`.
- **Watch:**
  - "Word Embedding and Word2Vec, Clearly Explained", **StatQuest** ⏱16m.
  - "Cosine Similarity, Clearly Explained", **StatQuest** ⏱10m.
- **Notes:** draw 2 vectors and the angle between them. Write the cosine formula, and why embeddings capture meaning but miss exact codes like "clause 7.2".
- **Self-check:** what does a cosine of 0.88 mean for the semantic cache? Why must queries and documents use the same embedding model?
- **Interview:** "Bi-encoder vs cross-encoder?" (see M7).

---

## Day 2: Retrieval and generation (what happens when a student asks a question)

### M6. Vector databases (ChromaDB) and the Postgres source of truth
- **Code:** `services/chroma_service.py` (two collections: `policy_chunks`, `qa_cache`; cosine HNSW), `core/db.py` (tables), `sync_from_postgres`.
- **Watch:**
  - "Vector databases are so hot right now" / "Vector database explained", **Fireship** ⏱5m.
  - DeepLearning.AI free short course **"Vector Databases: from Embeddings to Applications"** ⏱1h.
- **Notes:**
  - Why both Postgres *and* Chroma: Postgres is durable truth, Chroma is a rebuildable index.
  - What HNSW does in 2 lines.
- **Self-check:**
  - What happens to Chroma if you delete `backend/chroma_db`? (it re-syncs from Postgres)
  - Which bug left "ghost vectors" (gaps B7/B8)?
- **Interview:** "pgvector vs a dedicated vector DB?"

### M7. Retrieval, re-ranking and document selection (the heart of NormBridge AI)
- **Code:** `routes/chat.py` (top-50 search → per-PDF stats → recency boost → **`pick_pdf_by_reranker`** → top-20 → `rerank_chunks` top-5), `rag_service.cross_encoder_scores`.
- **Watch:**
  - DeepLearning.AI free short course **"Advanced Retrieval for AI with Chroma"** (covers cross-encoder re-ranking) ⏱1h.
  - "Rerankers for RAG", **James Briggs** ⏱20m.
- **Notes:**
  - Bi-encoder = embed separately and compare (fast, approximate). Cross-encoder = read question + chunk together (slow, accurate).
  - Write our bug story: long PhD policy beat the short Attendance policy because of `count_factor`; the fix re-ranks the top documents with the cross-encoder.
- **Self-check:**
  - Why not run the cross-encoder over all 300 chunks?
  - Why do we exclude superseded versions before doc-level re-ranking?
- **Interview:** "Tell me about a retrieval bug you found and fixed." Use C1 from GAP_ANALYSIS with the numbers (best chunk 0.73, ranked #4; after the fix, `pass` with groundedness 0.88).

### M8. Prompt engineering for grounded answers
- **Code:** `services/prompt_service.py` (system rules, excerpt formatting, doc-ID intent), `create_enhanced_prompt` (low-confidence gate).
- **Watch:**
  - "Prompt Engineering for Developers", DeepLearning.AI free short course ⏱1h.
  - Anthropic's or OpenAI's prompt engineering guide (read, ⏱30m).
- **Notes:**
  - Anatomy of our prompt: role, rules (no invention; say "not mentioned"), context with page/section tags, question, instruction.
  - Why we strip "EXCERPT 1" references afterwards.
- **Self-check:** where does the "don't hallucinate" instruction live, and what *enforces* it beyond the prompt? (the low-confidence gate, refusals, evals)
- **Interview:** "Prompting vs fine-tuning vs RAG: when to use which?"

### M9. Guardrails and abstention
- **Code:** `routes/chat.py` (greeting, off-topic, list-intent guards; `best_pdf_score < 0.42` refusal; low-confidence path; `_logged_refusal`).
- **Watch:** "LLM guardrails explained" (any) ⏱15m.
- **Notes:**
  - The 4 refusal paths and their thresholds.
  - Why a correct refusal is a *good* answer.
  - Why keyword guards are brittle (C13).
- **Self-check:** which golden cases test refusals, and what is a "false refusal"?
- **Interview:** "How do you stop a RAG bot from answering out-of-scope questions?"

### M10. Caching
- **Code:**
  - `rag_service`: `create_embedding` (embedding LRU), `cross_encoder_scores` (score LRU), `CACHE_STATS`, `cache_overview`.
  - `check_semantic_cache` / `add_to_semantic_cache` (cosine ≥ 0.92, **partitioned by role**).
  - `clear_semantic_cache` (invalidated on upload, delete and reset; it also drops the BM25 index).
  - Ollama `keep_alive` + warm-up and a constant system prompt (KV-prefix reuse). Admin `/admin/cache`.
- **Watch:** "Semantic caching for LLM apps" (any) ⏱15m; "KV cache explained" (any) ⏱15m.
- **Notes:**
  - The five cache layers and what each saves (embedding call, re-rank pass, the whole pipeline, prompt prefill, model load).
  - Exact vs semantic cache; the risk of a stale cache (gap C3).
  - Why the answer cache must be partitioned by role (a staff answer must never be served to a student).
  - Why evals use `bypass_cache`.
- **Self-check:** two questions with similarity 0.9 but different answers: what goes wrong? Why is the threshold 0.92, not 0.85?
- **Interview:** "How do you cut LLM cost and latency by 50%?" (Answer with measured numbers: 4.9 s → 0.4 s on cache hit.)

### M10b. Latency engineering on a CPU (how we got from ~45 s to ~5 s)
- **Code:**
  - the `timings` dict in `routes/chat.py`;
  - `compress_chunk` (contextual compression; the top chunk gets a bigger budget);
  - `config.py`: `CPU_THREADS`, `PROMPT_*_WORDS`, `LLM_MAX_TOKENS`, `_loopback`;
  - `serve.py` (IPv4 + IPv6 listen).
- **Watch:** "How LLM inference works: prefill vs decode" (any) ⏱20m.
- **Notes:**
  - **Measure per stage first.** Prefill (prompt tokens) dominated, so shrink the prompt and use all cores.
  - Smaller model + better context beats bigger model + noisy context. Prove it with evals, not vibes.
  - The Windows `localhost` → IPv6 trap cost 2 s per call; it was found by timing the same call with `127.0.0.1`.
- **Self-check:** why does compressing chunks speed up the LLM but not the vector search? What did the offline replay show (34/38 → 38/38 facts kept)?
- **Interview:** "Your RAG answer takes 40 s. Walk me through how you'd bring it under 10 s."

### M10c. RAG security (four layers)
- **Code:**
  - `services/security_service.py`: `validate_query`, `resolve_role`, `retrieval_filter`, `sanitize_for_slot`, `mask_pii`, `write_audit`.
  - `services/prompt_service.py` (fixed slots).
  - `chroma_service.search_policy_chunks(access_filter=…)`.
  - `tests/test_security.py`, golden cases `sec-*` / `acl-*`.
  - `components/SecurityPanel.js`.
- **Watch / read:**
  - **OWASP Top 10 for LLM Applications** (LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure) ⏱30m.
  - "Prompt injection explained", **Simon Willison** (blog) ⏱20m.
- **Notes:**
  - Layer 1: validate before retrieval (and why regex alone isn't enough: add an intent classifier later).
  - Layer 2: filter **inside** the search, never after generation.
  - Layer 3: user text can only fill a slot, never change the structure.
  - Layer 4: log decisions and ids, never full documents or raw PII.
- **Self-check:** why is the role resolved from the server-side email and not from the request body? Why are retrieved documents also sanitised (indirect injection)?
- **Interview:** "How do you secure a RAG system that touches internal documents?" Walk through the four layers with one example each.

### M7b. Hybrid retrieval (vector + BM25)
- **Code:** `rag_service.keyword_search` (pure-Python BM25 with the same role filter), merge in `routes/chat.py`, `pick_pdf_by_reranker` (keyword chunks always scored).
- **Watch:** "Hybrid search explained (BM25 + vectors, RRF)" (any) ⏱20m.
- **Notes:** dense embeddings capture meaning but blur exact terms ("vacate", "UGC"); BM25 nails exact terms but not paraphrases. The cross-encoder arbitrates. `hostel-06` failed → passed with hybrid retrieval.
- **Self-check:** what are BM25's `k1` and `b`? Why compute the cosine for keyword hits before merging?

---

## Day 3: Evals, APIs, shipping

### M11. Evals: the skill that gets you hired
- **Code:**
  - `services/eval_service.py`: `evaluate_answer` and `score_golden_case`.
  - `evals/golden_set.json`, `scripts/run_evals.py`, `tests/test_eval_service.py`.
  - `components/EvalsPanel.js`.
- **Watch / read:**
  - **Hamel Husain**, "Your AI Product Needs Evals" (blog, hamel.dev) ⏱30m.
  - "LLM evals" talks by **Hamel Husain & Shreya Shankar** ⏱1h.
  - DeepLearning.AI free short course **"Building and Evaluating Advanced RAG"** (RAG triad: context relevance, groundedness, answer relevance) ⏱1h.
- **Notes:**
  - Copy the metric table from the top of `eval_service.py` by hand.
  - Draw *live evals (every answer) vs golden-set evals (regression)*.
  - Why deterministic metrics: free, reproducible, CI-friendly. Their limit: paraphrase.
- **Self-check:**
  - How does numeric faithfulness catch "85% attendance" when the PDF says 75%?
  - What does `doc_hit` measure that groundedness can't?
- **Show it:** Admin → Evals & Quality → *Eval-driven fixes*:
  - read the heatmap row by row (`ragging-02`, `fee-04`, `phd-02`);
  - compare #3 → #16 and #12 → #15 (the regression);
  - read [EVAL_FINDINGS.md](EVAL_FINDINGS.md) and be able to tell findings 1, 4 and 9 in 60 seconds each.
- **Interview:**
  - "How do you know your RAG system works?" Answer with the RAG triad and your golden set.
  - "How would you add an LLM judge, and how would you trust it?"

### M12. The API and UI layer (Flask + React) and auth
- **Code:**
  - `app.py` (blueprints), `core/auth.py` (Basic auth, constant-time compare).
  - `routes/admin.py` (eval endpoints, 202 + background thread).
  - `pages/Admin.js` (axios with auth).
- **Watch:**
  - "Python Flask tutorial", **Corey Schafer** (parts 1–3) ⏱1h.
  - "React in 100 seconds", **Fireship**, then "React hooks (useEffect, useCallback, useMemo)" ⏱30m.
- **Notes:**
  - Request lifecycle of `POST /chat`.
  - Why the eval run returns `202 Accepted` and is polled.
  - The admin auth hole we closed (A3).
- **Self-check:** why did `EvalsPanel` need a memoized `auth` object?
- **Interview:** "How would you make the long-running eval job production-grade?" (a queue such as RQ/Celery, idempotent runs, progress events).

### M13. Running it anywhere (ops)
- **Code:** `setup.ps1`, `run.ps1`, `scripts/make_portable_zip.ps1`, `.env.example`.
- **Watch:** "PostgreSQL in 100 seconds", **Fireship** ⏱3m; "Docker in 100 seconds", **Fireship** ⏱3m.
- **Notes:**
  - What's portable vs machine-specific.
  - The two Windows gotchas: a shared port 5001, and hardlinks inside OneDrive.
- **Interview:** "Walk me through deploying this for free" (see the deployment plan in GAP_ANALYSIS).

### M14. LLM product UX and provider abstraction
- **Code:**
  - `ChatApp.js`: `Typewriter` (time-based char reveal; click to skip), `ThinkingIndicator` (pipeline stages while waiting), `GroundingBadge` (live eval shown to users).
  - `services/llm_service.py` (Ollama vs OpenAI-compatible APIs).
  - `styles/normbridge-theme.css` (design tokens, motion, `prefers-reduced-motion`).
- **Watch:**
  - "Streaming LLM responses (SSE) explained" ⏱15m.
  - "OpenAI-compatible APIs / Groq quickstart" ⏱10m.
- **Notes:**
  - Perceived vs actual latency: why a staged "thinking" panel plus a typewriter make a 60 s CPU answer feel responsive.
  - Typewriter (client-side reveal of a finished answer) vs true token streaming (server sends tokens as they're generated).
  - Why surface eval results to users (trust, and they know when to check the source).
  - How one provider switch lets the same RAG pipeline run locally (Ollama) or in the cloud (Groq).
- **Self-check:**
  - Why does the typewriter use `setTimeout` and elapsed time instead of `requestAnimationFrame`? (rAF pauses in background tabs)
  - What changes in the system when `LLM_PROVIDER=openai`, and what stays the same?
- **Interview:**
  - "How would you add real token streaming end to end?" (Flask `Response(stream_with_context)` with SSE → `EventSource`/`fetch` reader in React → run evals on the final text.)
  - "How do you avoid vendor lock-in with LLM providers?"

### M15. Advanced RAG concepts + interview drill
- **Read:** [ADVANCED_RAG_CONCEPTS.md](ADVANCED_RAG_CONCEPTS.md). It covers every well-known technique (HyDE, multi-query, RRF, parent–child, contextual retrieval, CRAG/Self-RAG, GraphRAG, MMR, LLM-as-judge, …): whether NormBridge AI has it and what to say if it doesn't.
- **Code:**
  - `services/query_service.py` (follow-up rewriting + drift guard);
  - `services/retrieval_utils.py` (RRF);
  - `core/session.py` (signed identity);
  - `scripts/judge_run.py` (LLM judge + Cohen's kappa);
  - `.github/workflows/tests.yml` (CI).
- **Watch:**
  - "RAG from scratch" playlist, **LangChain** (query translation: multi-query, RAG-Fusion, HyDE, decomposition) ⏱2h.
  - "Contextual Retrieval", **Anthropic** blog (read) ⏱20m.
  - "Who validates the validators?" (LLM-judge alignment) ⏱20m.
- **Self-check:**
  - Why can't you add cosine and BM25 scores directly?
  - What did the drift guard catch ("condoned" dropped)?
  - Why must identity come from a signed token and not from the request body?
  - What does a kappa of 0.5 mean?
- **Interview:** answer the "12 likely questions" at the end of ADVANCED_RAG_CONCEPTS.md out loud, in under 90 seconds each.

### M16. Production features: streaming, chat history, tracing, routing, re-indexing, held-out evals, deployment
- **Code:**
  - `POST /chat/stream` + `frontend/src/streamChat.js` (SSE over `fetch`; stage → token → done);
  - `services/conversation_service.py` + the history effect in `ChatApp.js`;
  - `services/tracing.py` + `components/TracesPanel.js`;
  - `query_service.is_yes_no_question` + `YESNO_MODEL`;
  - `services/chunking.py`;
  - `scripts/make_heldout_set.py`;
  - `deploy/hf-space/*` + `docs/DEPLOYMENT.md`.
- **Watch / read:**
  - "Server-Sent Events vs WebSockets" (any) ⏱10m;
  - "OpenTelemetry in 100 seconds" ⏱3m, then the OTel Python "getting started" (read) ⏱20m;
  - Anthropic "Contextual Retrieval" (read) ⏱20m.
- **Notes:**
  - Why SSE (one-way, works through HTTP proxies, auto-parsed) and why `fetch` instead of `EventSource` (it can't POST or send an auth header).
  - The history bug: localStorage was read only on page load, so re-login wrote an empty list over the saved one. Why the server must be the source of truth, and what's PII-masked and why.
  - Routing by measurement: 1.5B got 3/7 yes/no verdicts right, 3B got 6/7. Pay the extra latency only where it buys correctness.
  - Multi-document: *add* evidence, never replace it (the `phd-02` regression).
  - Held-out sets: generated by a different model, verbatim spans, review only drops cases. Why you never tune on it.
- **Self-check:**
  - Where does time-to-first-token come from in the trace?
  - Why are guardrails and evals run on the final text, not the streamed tokens?
  - What breaks if `SESSION_SECRET` changes in production?
- **Interview:**
  - "How would you add streaming to an existing RAG API without losing auth, audit and evals?"
  - "How do you know your improvements aren't overfitted to your test set?"

---

## The 60-second pitch (memorise this)

> "NormBridge AI is a self-hosted RAG assistant over 20 official SRM AP policies, several of which are scanned PDFs.
> - Ingestion uses the PDF text layer and falls back to GLM-OCR through Ollama, with results cached by file hash.
> - Retrieval is hybrid: vector search in ChromaDB plus BM25, filtered by the user's role and fused with Reciprocal Rank Fusion. Follow-up questions are rewritten into standalone ones first. A cross-encoder then picks the right document and chunks, contextual compression trims the prompt, and a local Qwen2.5 model answers in about 5–6 seconds on a CPU laptop. Cache layers bring repeats down to 0.4 s.
> - It's secured with signed session tokens plus four layers: query validation before retrieval, role and tenant filters inside the search, a fixed prompt template, and a PII-masked audit log.
> - I built a deterministic eval layer: every live answer is scored for groundedness and numeric faithfulness. A 54-question golden set covers injection, access-control, multi-turn and yes/no-verdict cases, and runs from the admin console or CI. I check it with an LLM judge and measure the judge's agreement with Cohen's kappa.
> - The evals drove every fix. For example, they exposed that long documents beat the correct short one, which I fixed with doc-level re-ranking, and an offline replay showed that compression dropped facts, which I fixed with a bigger budget for the top chunk."

---

## How we'll study in the chat

For each module, say **"teach M<n>"** and I'll:
1. explain the concept in simple steps using NormBridge AI's code;
2. give a 5-question quiz;
3. ask 2 interview questions and grade your answers.

Suggested pace:
- Day 1: M1–M5.
- Day 2: M6–M10c (including M7b hybrid retrieval, M10b latency, M10c security).
- Day 3: M11–M16, then mock interview.
