# CLAUDE.md — Lesson 4: Deep Research & Advanced Evaluation

## Project Overview
Fictional company "Ofek Rechev" (אופק רכב). The research agent takes a manager's question, searches internal docs + the (fake) web, opens documents, and writes a cited answer. This exercise builds what evaluates it: a task dataset, code evaluators, LLM judges, version comparison, and a no-regression CI gate.
- Default backend is a free deterministic mock (`LLM_BACKEND=sim`): no Anthropic key needed, same input -> same score. Real Claude is optional (`LLM_BACKEND=anthropic`, costs money; use `--only` and `--trials 1`).
- Langfuse (same project/keys as Lesson 3) for tracing, datasets (`research/ofek-regression`), experiments. Without keys everything runs locally and results go to `runs/`.
- README.md is in Hebrew and is the source of truth for the exercise.

## Repository Map
- `research/` — the agent. `agent.py` (loop, core), `llm.py` (sim + real model), `prompts.py` (versions `v1`, `v2`, add `v3`; `ACTIVE` = version the CI gate checks), `corpus.py`, `tracing.py`, `config.py`, `pricing.py`
- `corpus/company/` (general/, models/; includes superseded 2023/2024 docs) and `corpus/web/` (article, forum, SEO listicle)
- `evals/tasks.jsonl` — 20 provided tasks; `evals/my_tasks.jsonl` — my 10 tasks (`m01`–`m10`)
- `evals/code_evaluators.py` — `citations_fetched`, `primary_share`, `my_evaluator` (TODOs)
- `evals/judges.py` — `claim_checks`, `coverage` (TODOs); prompts `CLAIM_JUDGE`, `NUGGET_JUDGE`
- `evals/labels.csv` — 30 claims for manual `human_label` (`SUPPORTED` / `NOT_SUPPORTED`)
- `evals/experiment.py` (runs each task x3 trials, all evaluators), `evals/metrics.py`, `evals/claims.py`
- `build_dataset.py` (upload to Langfuse), `run_experiment.py` (one prompt version), `compare.py` (two runs: metrics, paired test, flips), `validate_judge.py` (TPR/TNR vs labels.csv), `check_setup.py` (verify setup)
- `gate.py` + `thresholds.json` + `baseline.json` (created by `--approve`) — quality gate; `.github/workflows/eval-gate.yml` — PR check
- `REPORT.md` — report template; `runs/` — local outputs (git-ignored)

## Exercise Requirements & Workflow
1. **Dataset**: 20 existing + 10 custom tasks (30 total) covering 6 categories: `single`, `comparison`, `synthesis`, `stale`, `no_source`, `seo_bait`; at least 2 `no_source`. Every fact must be verified in the corpus. Task schema: `input{question, as_of}`, `expected_output{must_cover[{id,text,vital}], must_not_say, preferred_sources, known_gaps}`, `metadata{category, answerable}`. One JSON object per line, double quotes, no trailing commas. Check with `python check_setup.py`; upload with `python build_dataset.py` (re-run after adding tasks).
2. **Code evaluators**: `citations_fetched` (cited doc_ids minus `output["fetched"]`; empty -> 1.0 else 0.0), `primary_share` (share of citations with `TIER.get(host(url), 3) == 1`), `my_evaluator` (own check for a failure seen in answers; returns `Evaluation(name, value, comment)`).
3. **Judges**: `claim_checks` (per claim x cited source -> citation recall, precision, groundedness), `coverage` (each `must_cover` nugget vs answer; vital weighted x2; also `vital_covered`). Manually label `evals/labels.csv`, then `python validate_judge.py` (TPR/TNR for judge vs simple code check).
4. **Version comparison**: `python run_experiment.py --prompt v1|v2`, `python compare.py prompt-v1 prompt-v2 [--metric vital_covered]`. Inspect 3 flips (Langfuse or `runs/*.json`), write improved `v3` in `research/prompts.py`, compare against v2. The sim model reacts only to trigger phrases in the prompt (see README table: `רק מקור שפתחת`, `מקור רשמי`, `מה לא מצאת`, `בתוקף`, `כל חלקי השאלה`, `עד שלוש טענות`, `השמיטי טענה`).
5. **Report**: `REPORT.md` with metrics table, TPR/TNR, 3 flips explained, public Langfuse comparison link (Datasets -> pick dataset + both runs -> copy link).
6. **CI/CD gate (challenge)**: implement the TODO no-regression rule in `check` in `gate.py` against `baseline.json` (a missing result counts as failure; a task in baseline but absent from the dataset fails). `python gate.py --prompt v2` must be blocked; `python gate.py --prompt v3 --approve` saves baseline. Update `why` in `thresholds.json` if a threshold changes. GitHub: secrets `LANGFUSE_PUBLIC_KEY`/`LANGFUSE_SECRET_KEY`, set `ACTIVE = "v3"` in PR 1 (passes), a harmful change in PR 2 (fails with PR comment). No-secrets fallback: replace the action step with `- run: python gate.py`.

## Rules & Safety
- Never read, print, commit or expose `.env`, API keys, or `runs/` (all git-ignored; verify before any commit/push). Keep `.env.example` secret-free.
- Use the project venv: `.venv/bin/python` (or `source .venv/bin/activate`).
- Follow existing code conventions; keep changes modular and minimal; fill in TODOs rather than restructuring.
- Do not modify provided baseline files (`evals/tasks.jsonl`, `corpus/`, `thresholds.json` limits, existing `v1`/`v2` prompts) unless explicitly asked.
- Commit or push only when asked.
