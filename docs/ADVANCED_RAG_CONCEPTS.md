# RAG concepts map: what NormBridge AI implements, and what to say about the rest

Use this before an interview. Every well-known RAG technique is listed with:
- its status here: ✅ implemented, 🟡 partly, ⏭️ not implemented;
- where to find it in the code;
- a short answer you can give.

For the ones not implemented, the honest "why not, and how I'd add it" *is* the strong answer.

---

## 1. Ingestion and indexing

| Concept | Status | Where | What to say |
|---|---|---|---|
| Document parsing + OCR | ✅ | `services/ocr_service.py`, `data/ocr_cache/` | Use the text layer when it exists; scanned pages go to GLM-OCR via Ollama with fallbacks; the output is cached by file hash so OCR runs once |
| Chunking (fixed size + overlap, section-aware) | ✅ | `rag_service.chunk_text_intelligently` (300 words, 50 overlap, section titles kept) | Overlap stops a rule being cut in half; section titles travel with the chunk as metadata |
| Table-aware / structure-aware chunking | ✅ | `services/chunking.py`, `tests/test_chunking.py` | The document is chunked as one stream of blocks across pages. Lists and clauses aren't cut at page breaks, table rows keep their header row, and continuation chunks carry "[section (continued)]" |
| Semantic chunking (split where embedding similarity drops) | ⏭️ | – | Policies already have numbered clauses, so structural splits beat semantic splits here; I'd A/B it with the golden set |
| Parent–child / small-to-big / sentence-window retrieval | 🟡 | contextual compression does the reverse (big chunk → relevant sentences) | Retrieve small precise units, then give the LLM the surrounding parent section. I'd store clause-level children with a parent-chunk id |
| Contextual retrieval (prepend document/section context to each chunk) | ✅ | `chunking.contextual_text`, used for embeddings, BM25 and the cross-encoder | "Employee Grievance Redressal Policy > 4. Procedure" is embedded with the chunk, so near-duplicate policies separate. The stored and displayed text stays clean |
| Metadata filtering | ✅ | `audience`, `tenant_id`, `pdf` in Chroma + Postgres | Filters run **inside** the search (security), not after it |
| Embedding model choice | ✅ | `nomic-embed-text` (768-d, local) | Chosen for local/free use; I'd benchmark alternatives on recall@k with the golden set before switching |
| Vector index (HNSW / IVF / PQ) | ✅ | ChromaDB (HNSW, cosine) | HNSW is a graph index: log-time approximate search, with a tunable recall/speed trade-off (`ef`, `M`). 438 vectors don't need IVF/PQ |
| Index freshness / versioning | ✅ | upload, delete and reset invalidate the caches; recency rule picks the newest version | Stale caches are a classic RAG bug (gap C3) |

## 2. Query side

| Concept | Status | Where | What to say |
|---|---|---|---|
| **Conversational query rewriting** (multi-turn memory) | ✅ | `services/query_service.py`, golden cases `conv-*` | Only follow-ups are rewritten (cheap heuristic gate), using a fixed template. A **drift guard** rejects rewrites that drop the user's key terms. The rewritten query is validated again. The UI shows "Searched as: …" |
| Multi-query / RAG-Fusion (LLM paraphrases, fused with RRF) | 🟡 | RRF fuses vector + BM25 rankings | Adding 3 paraphrases would cost about 3 extra LLM calls on CPU. I'd enable it only when retrieval confidence is low |
| HyDE (embed a hypothetical answer) | ⏭️ | – | It helps when questions and documents use different vocabulary. Here BM25 + the cross-encoder already cover that, and HyDE adds a full LLM call (~2 s) |
| Query routing / intent classification | ✅ (model routing) / 🟡 (intents) | `query_service.is_yes_no_question`, `YESNO_MODEL` / `YESNO_API_MODEL`; greeting/list/off-topic guards | Yes/no questions go to a bigger model because of a measured verdict bias (1.5B: 3/7 verdicts right, 3B: 6/7). Everything else stays on the fast model. Intent guards are still keyword-based (C13) |
| Query decomposition / step-back (multi-hop) | ⏭️ | – | Needed for "compare the hostel and transport refund rules"; I'd decompose, retrieve per sub-question, then merge |
| Input validation (prompt injection) | ✅ | `security_service.validate_query`, before retrieval | See section 6 |

## 3. Retrieval and ranking

| Concept | Status | Where | What to say |
|---|---|---|---|
| Dense (vector) retrieval | ✅ | `semantic_search` | Captures meaning, but blurs exact terms |
| Sparse / keyword retrieval (BM25) | ✅ | `rag_service.keyword_search` | Nails exact terms ("vacate", "UGC"); built in-memory, role-filtered, rebuilt when the corpus changes |
| **Hybrid search + Reciprocal Rank Fusion** | ✅ | `services/retrieval_utils.reciprocal_rank_fusion`, `routes/chat.py` | RRF uses ranks, not scores, because cosine and BM25 scores aren't comparable: `score = Σ 1/(60 + rank)` |
| Cross-encoder re-ranking | ✅ | `cross_encoder_scores`, chunk-level + **document-level** | A bi-encoder is fast and approximate; a cross-encoder reads question + chunk together. Document-level re-ranking fixed the long-document bias (C1) |
| MMR / diversity | ⏭️ | gap C15 (duplicate evidence) | MMR trades relevance against redundancy; useful when the top chunks repeat each other |
| Contextual compression | ✅ | `compress_chunk` (top chunk 220 words, others 70) | Shrinks the prompt about 2× for CPU speed. Validated offline: facts kept went from 34/38 to 38/38 after the top-chunk budget change |
| "Lost in the middle" | ✅ | best chunk first, only the top 3 chunks sent | LLMs use the start and end of the context best, so keep the context short and ordered |
| Multi-document answers | ✅ | `routes/chat.py` (runner-up within `MULTI_DOC_MARGIN` on the cross-encoder) | The second policy's best chunk replaces the weakest chunk, so the prompt stays the same size. Every excerpt is labelled with its document, and the prompt says "if two policies differ, say which says what" |

## 4. Generation

| Concept | Status | Where | What to say |
|---|---|---|---|
| Grounded prompt + fixed template | ✅ | `prompt_service.py` | Constant system prompt, data-only slots, a "say it's not mentioned" rule |
| Citations | 🟡 | sources with page numbers in the UI | Inline `[n]` markers are stripped because a 1.5B model mis-numbers them; sources are shown as evidence cards |
| Abstention / confidence gating | ✅ | score threshold, low-confidence gate, refusal logging | A correct refusal is a good answer; I measure false vs correct refusals |
| Corrective RAG (CRAG) / Self-RAG | ⏭️ | – | Grade the retrieved context first, then re-query or refuse if it's weak. I'd use the cross-encoder score as the grader, which costs no extra LLM call |
| Agentic RAG (tools, planning) | ⏭️ here | (CareHarbor AI covers agents + MCP tools) | Policy Q&A doesn't need multi-step tools; agents add latency and failure modes |
| GraphRAG | ⏭️ | – | Useful for entity-relationship questions across many documents (who approves what, across policies); overkill for 20 flat policies |
| Streaming | ✅ | `POST /chat/stream` (SSE: stage → token → done), `frontend/src/streamChat.js` | The pipeline runs in a worker thread with a copy of the request context, so auth, audit and evals still apply. Guardrails and evals run on the final text, which replaces the streamed draft. The UI falls back to `/chat` if streaming fails |
| Model routing (small vs large model) | ✅ | `YESNO_MODEL` (local), `YESNO_API_MODEL` (cloud) | Route by question type, measured: the bigger model only where the small one is measurably wrong |

## 5. Evaluation

| Concept | Status | Where | What to say |
|---|---|---|---|
| RAG triad (context relevance, groundedness, answer relevance) | ✅ | `eval_service.evaluate_answer`, on every live answer | Deterministic, free, reproducible |
| Golden set + regression gate | ✅ | 54 cases (facts, refusals, injection, access control, **multi-turn**, **yes/no polarity**); `run_evals.py --min-pass-rate` | Every fix in GAP_ANALYSIS is tied to a measured failure |
| Held-out / generated eval set | ✅ | `scripts/make_heldout_set.py`, `evals/heldout_set.json` (20 cases), `run_evals.py --set heldout` | Generated by a different model with **verbatim** answer spans (checkable), human review only *drops* bad items with a stated reason, never used for tuning: guards against overfitting the hand-written set |
| **LLM-as-judge, with agreement measured** | ✅ | `scripts/judge_run.py` (judge = a different, bigger model) | A judge is only trusted after measuring agreement (Cohen's kappa) with labelled results; the disagreements are read one by one |
| Retrieval metrics (recall@k, MRR, nDCG) | 🟡 | `doc_hit` ≈ document-level hit@1 | Chunk-level recall@k needs labelled gold chunks per question; that's the next labelling task |
| Online feedback | ✅ | 👍/👎, star ratings, "report inaccuracy" | Feeds new golden cases |
| CI | ✅ | `.github/workflows/tests.yml` | Unit tests + UI build on every push; golden evals run locally (they need Ollama + Postgres) |

## 6. Security, privacy, ops

| Concept | Status | Where | What to say |
|---|---|---|---|
| Prompt-injection defence (direct + indirect) | ✅ | `validate_query`; `sanitize_for_slot` on user **and** retrieved text | Regex is layer 1 of 4; it isn't enough alone |
| Access control in retrieval (RBAC, multi-tenant) | ✅ | filters inside vector + BM25 search, role-partitioned cache | Never filter after generation: the model has already seen the data |
| **Authenticated identity** | ✅ | `core/session.py` signed, expiring tokens | The role comes from a server-signed token, never from an email the client sends (the earlier version could be spoofed) |
| PII masking + audit trail | ✅ | `mask_pii`, `rag_audit`, Admin → Security | Log decisions and ids, never full documents or raw PII |
| Caching (semantic, embedding, re-rank, KV prefix) | ✅ | `rag_service`, `/admin/cache` | 4.9 s → 0.4 s on a hit; the answer cache is partitioned by role |
| Latency profiling | ✅ | `timings` in every `/chat` response | Prefill dominated on CPU, so I shrank the prompt and used all cores (~45 s → ~6 s) |
| Tracing / observability (OpenTelemetry, Langfuse) | ✅ | `services/tracing.py`, Admin → Traces, optional OTLP export | Spans per stage with time-to-first-token, p50/p95 per stage. Traces hold no question text (privacy) |
| Conversation memory / chat history | ✅ | `services/conversation_service.py`, `/conversations` | Server-side, owner-only (signed identity). It fixed a real bug where re-login overwrote localStorage history; the user's own typed PII is masked |
| Fine-tuning vs RAG vs long context | – | – | RAG for facts that change and need citations; fine-tuning for style or format; long context is costly per query and still suffers "lost in the middle" |

---

## The 12 questions you're most likely to get, with answers from this project

1. **"Walk me through your RAG pipeline."**
   - Validate the query, then check the role-partitioned semantic cache.
   - Rewrite follow-ups, then run hybrid retrieval (vector + BM25, role-filtered) fused with RRF.
   - Use the cross-encoder to pick the document and then the chunks; compress the context.
   - Generate with the fixed template, then run the guardrails and the live evals.
2. **"How do you evaluate it?"**
   - Live RAG-triad metrics on every answer, plus a 54-case golden set with a CI-style gate.
   - An LLM judge whose agreement with the scorer is measured with kappa.
3. **"Why hybrid search? Why RRF?"** Dense retrieval misses exact terms and BM25 misses paraphrases. Their scores aren't comparable, so fuse by rank.
4. **"Bi-encoder vs cross-encoder?"** Recall vs precision, and the cost of each; use a cross-encoder only on a short candidate list.
5. **"How do you handle follow-up questions?"** Gated rewriting, a drift guard, re-validation, and showing the rewritten query to the user.
6. **"How do you stop hallucinations?"** Grounded template, abstention threshold, numeric-faithfulness check, refusal evals, and showing the sources.
7. **"How do you secure a RAG system?"** The four layers plus signed identity; give one concrete bug (the spoofable role) and its fix.
8. **"Your answer takes 40 s. Fix it."** Measure each stage, shrink the prefill, use all threads, keep the model warm, cache, and pick the smallest model that passes the evals.
9. **"How do you trust an LLM judge?"** Use a different model and compare it against labelled results with kappa; read the disagreements; never let the judge be the only gate.
10. **"Chunk size, how did you choose it?"** Policies are clause-structured, so 300 words with overlap and section titles. Validate with fact retention, not intuition.
11. **"When would you NOT use RAG?"** Static, small knowledge (put it in the prompt), or style/format needs (fine-tune).
12. **"What would you do next?"** CRAG-style re-query when retrieval is weak, parent–child retrieval, an embedding intent classifier, cookie-based sessions, a bigger human-written held-out set.
