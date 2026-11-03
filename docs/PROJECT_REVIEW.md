# NormBridge AI: hard judge review (final)

This is written the way a strict hiring panel or hackathon judge would read the project. It lists what holds up under questioning and what doesn't. Every number is reproducible on this machine (commands at the end).

## Verdict

**8.8 / 10: a complete, measured, secured, deployable RAG product. More than enough for an AI-engineer interview, provided you can explain the trade-offs below.**

What lifts it above typical RAG demos:
- **Measured:**
  - a 54-case golden set **plus a 20-case held-out set** that was never used for tuning (the 7-point gap between them is reported);
  - live per-answer evals;
  - an LLM judge with measured agreement (kappa);
  - traces with per-stage p50/p95.
- **Secured:** signed identity, staff OTP, and four RAG security layers.
- **Product-grade:** streaming, server-side chat history, query routing, multi-document answers and a free cloud deployment path.

Every fix in `GAP_ANALYSIS.md` is tied to a measured failure, including the two times a fix made things worse and was corrected (prompt rule F11, multi-document replacement H5).

It is still not a 10:
- Generation quality is capped by small CPU models (two remaining golden failures are the model hedging or misreading).
- The eval sets are small (±5–9 pp).
- `routes/chat.py` is one long function.

## Scorecard

| # | Criterion | Weight | Score | Evidence | What stops it scoring higher |
|---|---|---|---|---|---|
| 1 | Problem and product fit | 10% | 8.5 | 20 real policies (several scanned); answers with page evidence; refusals; staff-only documents; **chat history survives logout/refresh/devices** | Single tenant in practice; no feedback-to-eval-set loop yet |
| 2 | Retrieval | 20% | 9.0 | **Structure-aware chunking** (tables keep headers) + **contextual chunk headers**; hybrid vector + BM25 fused with **RRF**; role filters inside both searches; doc-level and chunk-level cross-encoder; **multi-document answers**; follow-up rewriting with a drift guard. **Golden doc hit 100%, held-out 90%** | No chunk-level recall@k (no labelled gold chunks); no CRAG-style re-query when retrieval is weak |
| 3 | Evaluation rigour | 20% | 9.5 | Live RAG-triad metrics; 54 golden cases (refusal, injection, ACL, multi-turn, yes/no verdict); **20 held-out generated cases with verbatim spans**; CLI gate; **46 unit tests**; CI; LLM judge with kappa and analysed disagreements | Sets are small; held-out questions are model-generated (human review only drops bad items) |
| 4 | Security | 15% | 8.5 | Signed, expiring session tokens; staff OTP; injection blocked before retrieval (100%); RBAC inside search, cache, PDF/compare endpoints and **chat history** (0 leaks); fixed prompt slots; PII-masked audit, history and traces | Regex layer-1 detection is bypassable; no per-user `/chat` rate limit; token in localStorage |
| 5 | Performance and cost | 10% | 8.5 | ~45 s → **6–7.6 s avg** on CPU; **streaming** (first tokens well before the full answer); 0.4 s cache hits; root causes measured with traces (prefill, threads, IPv6 trap, rerank pool); ₹0 cloud path at ~1–2 s with Groq | p95 13.5 s locally because yes/no questions use the 3B model (a deliberate correctness/latency trade-off) |
| 6 | Engineering quality | 10% | 8.0 | Clear services (chunking, retrieval_utils, query, prompt, llm, security, session, conversation, tracing, eval); env-driven; portable; CI; deploy kit; cloud path tested locally | `routes/chat.py` still one long function; no API integration tests against a test DB |
| 7 | UX | 10% | 8.5 | Dark full-screen UI, ChatGPT-style lane, **live token streaming with real pipeline stages**, grounding badge, sources, "Searched as", model picker, voice, persistent history; admin Evals/Security/Traces | Mobile layout not polished; no inline citations |
| 8 | Docs and reproducibility | 5% | 9.0 | README, laptop setup, **step-by-step deployment guide**, gap analysis (sections A–H), RAG concepts map, learning roadmap (M1–M16), eval and judge reports | – |

Weighted: 0.85 + 1.80 + 1.90 + 1.275 + 0.85 + 0.80 + 0.85 + 0.45 = **8.775 ≈ 8.8 / 10**.

## Stories to tell (each is real and documented)

**Show, don't tell:** open Admin → **Evals & Quality**:
- the timeline and heatmap show when each problem was caught and which run fixed it;
- **Compare #3 → #16** opens any fixed case with both answers side by side.

The written version, with real quoted answers, is [EVAL_FINDINGS.md](EVAL_FINDINGS.md).

1. **Role spoofing** (`/chat` trusted the body email). Fixed with signed tokens; verified with no-token, forged and spoofed requests.
2. **Chat history vanished after re-login.** The root cause was the frontend overwriting localStorage with an empty list; the fix made the server the source of truth.
3. **The evaluator passed self-contradicting yes/no answers.** The pass rate *dropped* when the test got stricter, which is the right outcome.
4. **The yes-bias** was measured on identical contexts (1.5B 3/7, prompt fix 4/7, 3B 6/7). The fix was **routing**, not more prompting.
5. **Multi-document answers first regressed `phd-02`** (evidence was replaced); the fix was to add evidence, never replace it.
6. **Held-out vs golden: 85% vs 96%.** The gap is how much the hand-written set flatters the system.
7. **Latency is profiled with traces:** the rerank pool p95 was 6.4 s, and capping it took golden p95 from 18.4 s to 13.5 s.

## Is this alone sufficient for the interview?

**For RAG / applied-LLM roles: yes.** Be able to explain, without notes:
- the pipeline end to end;
- hybrid + RRF, bi- vs cross-encoder;
- why deterministic evals first and the judge only after measuring its agreement;
- held-out vs golden;
- the security and history stories;
- routing and streaming;
- the deployment architecture.

**What it does *not* show** (pair it with CareHarbor AI, or be ready to discuss):
- agents and tool calling (MCP), planning, human-in-the-loop;
- fine-tuning or embeddings training;
- GPU serving and horizontal scaling.

## Remaining gaps, in priority order (what to say if asked "what next?")

| Priority | Gap | Plan |
|---|---|---|
| 1 | Small-model generation errors (`phd-02` hedging, `conv-01` wrong figure) | In the cloud the 8B/70B Groq models answer; locally, a "verify before answering" pass for answers that contradict their own excerpt |
| 2 | No CRAG-style fallback when retrieval is weak | Grade the context with the cross-encoder score; below a threshold, re-query (keywords only / rewritten) or abstain |
| 3 | Eval sets small; no chunk-level recall@k | Label gold chunks for 50 questions; grow the held-out set from 👎 feedback, written by someone else |
| 4 | `routes/chat.py` is one long function | Split it into pipeline stages (validate → rewrite → retrieve → rank → generate → evaluate) with typed inputs and outputs; integration tests against a test DB |
| 5 | Token in localStorage, no `/chat` rate limit | httpOnly cookie + CSRF; per-user rate limit (Redis in multi-instance deployments) |

## Reproduce the evidence

```powershell
backend\.venv\Scripts\python -m pytest tests -q                    # 46 passed
backend\.venv\Scripts\python scripts\run_evals.py                  # golden set (54)   -> evals\reports\run-*.md
backend\.venv\Scripts\python scripts\run_evals.py --set heldout    # held-out set (20) -> evals\reports\heldout-run-*.md
backend\.venv\Scripts\python scripts\judge_run.py                  # LLM judge + kappa -> evals\reports\judge-run-*.md
```

Admin → **Evals & Quality**, **Security** and **Traces** show the same data in the UI.
