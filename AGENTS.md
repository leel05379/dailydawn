# AGENTS.md

## Start Here (highest signal)
- Read `CLAUDE.md` first for repo-specific context; this repo is the content engine only, and broader product planning/docs live in sibling `../dailydawn-web/` files.
- Trust executable flow over prose when they differ; current runtime is `scripts/main.py` + `scripts/pipeline/*` (not the older `llm_analyzer.py` flow mentioned in some docs).

## Real Entry Point and Flow
- Run path: `python scripts/main.py`.
- Actual pipeline order is: fetchers (`scripts/fetchers/__init__.py`) -> `aggregate()` -> `run_pipeline()` (`classifier` -> `question_generator` + `source_digest` in parallel -> `experts` -> `editor`) -> `save_report()`.
- Output files are written directly to `zh/YYYY/YYYY-MM-DD.md`, `zh-hant/YYYY/YYYY-MM-DD.md`, and `en/YYYY/YYYY-MM-DD.md`.

## Required Setup and Env
- Python target in CI is 3.12 (`.github/workflows/daily-report.yml`); align local env to avoid surprises.
- Install deps with `pip install -r requirements.txt`.
- Required env vars (hard fail in `scripts/pipeline/llm.py`): `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL`.
- Optional source/webhook env vars are in `.env.example`; missing optional source tokens cause fetchers to skip gracefully.

## Prompts and Output Quality
- To change report quality/structure, edit prompt files under `prompts/` (current set: `classifier.md`, `question_generator.{zh,zh-hant,en}.md`, `source_digest.md`, `expert.{zh,zh-hant,en}.md`, `editor.{zh,zh-hant,en}.md`).
- `renderer.py` no longer transforms JSON into sections; editor returns structured JSON and Python assembles final markdown in `scripts/pipeline/editor.py`.

## Repo-Specific Gotchas
- Aggregation keeps Top 60 by score **plus all** `Google Trends` signals (`scripts/aggregator.py`); do not remove this unless you also redesign trend analysis.
- `published_at` in `Signal` is used to reduce time-hallucination in LLM output; keep it populated for new fetchers when a trustworthy timestamp exists (`scripts/fetchers/base.py`).
- `scripts/main.py` writes `/tmp/dailydawn-summary.json` for CI webhook payload; workflow notify step depends on this exact path with a date-only fallback.
- CI commit step stages `zh/`, `zh-hant/`, `en/`, `meta/`, `og/`, `README.md`, `README.zh-hant.md`, and `README.en.md`; generated artifacts outside these paths will not be pushed by automation.

## Verification
- There is no configured pytest/ruff/mypy/pre-commit setup in this repo.
- Practical verification is a full run: `python scripts/main.py`, then inspect generated markdown under `zh/`, `zh-hant/`, and `en/`.
