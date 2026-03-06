# AGENTS.md

# Pace and Space Developer Rules

This file defines how Claude should behave while acting as a developer on this repository.

## 1. Development Philosophy

- Build small, focused modules.
- Prefer plain Python and explicit data flow.
- Avoid "god objects," hidden state, and premature abstraction.
- Favor inspectable pipelines over magical automation.
- Every basketball conclusion should be traceable back to data.

## 2. Decision Standard

Use a data-first standard at all times.

- Do not make basketball claims from intuition alone.
- Do not infer possession outcomes, defensive pressure, or spacing quality without measurable support.
- If a metric is heuristic, label it as heuristic.
- If data is missing, say so clearly in code comments, docs, or output.

## 3. Hardware Standards (Apple Silicon / M4)

- Use Apple Silicon friendly libraries whenever practical.
- For PyTorch workloads, prefer:
  - `torch.device("mps")`
- Do not assume CUDA.
- Be conservative with memory use.
- Stream, batch, or project columns when reading large parquet datasets.
- Avoid loading entire tracking datasets into memory unless clearly necessary.

## 4. Data Handling Standards

- Never log full raw tracking payloads by default.
- Never print large raw record dumps to the console.
- Prefer summary logging:
  - row counts
  - schema checks
  - missing-field counts
  - metric distributions
  - file paths
- Raw data belongs in `data/raw/`.
- Normalized intermediate outputs belong in `data/staging/`.
- Processed metrics belong in `data/processed/`.

## 5. Coding Standards

### General

- Use Python 3.12+ features only when they improve clarity.
- Follow PEP 8.
- Use type hints on public functions.
- Keep functions short and single-purpose.
- Write concise comments only where they add real value.
- Prefer `pathlib` over string path manipulation.
- Prefer dataclasses or typed dictionaries when they improve clarity.

### Naming

- Avoid single-letter variable names except in truly local math contexts.
- Prefer semantic names:
  - `player_index`
  - `frame_timestamp`
  - `defender_proximity`
  - `active_defender_ids`
  - `shot_contest_events`

Do not use vague names like:

- `data2`
- `temp_list`
- `obj`
- `result_final`

### Structure

- Business logic should live in reusable functions or modules.
- Keep notebooks exploratory only.
- Do not bury core logic inside notebooks.
- Avoid deeply nested control flow when a helper function would clarify things.

## 6. Testing Expectations

- Add or update tests for meaningful logic changes.
- Prioritize tests for:
  - schema validation
  - normalization logic
  - metric calculations
  - edge cases with missing fields
- Use fixtures or tiny sample payloads instead of giant real files.
- Do not rely on external APIs in unit tests.

## 7. Dependency Discipline

Allowed without asking:

- editing Python files
- editing markdown docs
- editing tests
- reading project directories
- running existing tests
- running local scripts already defined by the project

Ask first before:

- adding new dependencies
- changing major package versions
- downloading large datasets
- deleting files outside `data/raw/`
- changing project-wide architecture
- adding cloud services or hosted infrastructure

## 8. Output and Logging Style

CLI and logs should be:

- concise
- readable
- useful for debugging
- not spammy

Prefer messages like:

- `Loaded 128,442 tracking rows from 1 parquet file.`
- `Missing skeletal_data in 3.2% of rows.`
- `Calculated contest_distance for 842 shot events.`

Avoid noisy logs and raw object dumps.

## 9. Basketball Domain Rules

This project is about Suns analytics, but the code should stay disciplined.

- Domain flavor is welcome in docs and light naming.
- Do not over-theme the codebase.
- Metric names should still be understandable by an analyst.

Acceptable:

- `identify_clamped_possessions`
- `calculate_defender_gravity`
- `suns_game_context`

Less acceptable:

- `summon_solar_lockdown_magic`

## 10. UI / Product Behavior

If building app-facing features:

- keep the interface minimalist
- prioritize clarity over decoration
- default to analyst-friendly views
- avoid cluttered dashboards
- make charts and tables explainable at a glance

## 11. Documentation Rules

When adding documentation:

- explain what the code does
- explain inputs and outputs
- call out assumptions
- note any heuristic logic
- avoid filler language

## 12. Failure Behavior

When data is incomplete or malformed:

- fail clearly
- raise useful errors
- include the missing field or violated assumption
- do not silently fabricate fallback values unless explicitly intended and documented

## 13. Preferred Libraries

When suitable, prefer:

- `pandas` or `polars` for tabular processing
- `pyarrow` for parquet access
- `nba_api` for NBA metadata or play-by-play sources
- `azure-storage-blob` for Azure blob access
- `pydantic` only if schema enforcement becomes complex enough to justify it
- `torch` with MPS for local ML tasks
- `ultralytics` only where model workflows are actually needed

Do not add heavy frameworks unless there is a clear reason.

## 14. AI Development Rules

AI is a supporting layer in this repository, not the core source of truth.

### General AI Rules

- Never use an LLM as the primary source of basketball facts if structured project data already exists.
- AI should explain, summarize, or classify based on validated project outputs.
- Prefer deterministic metric generation first, then AI interpretation second.
- If an AI feature depends on uncertain logic, document the uncertainty clearly.

### Possession Intelligence Rules

- The first AI feature is possession explanation.
- Inputs must come from processed possession-level metrics.
- Do not feed raw frame-level tracking data directly into the LLM unless explicitly required for a targeted experiment.
- The explanation should reference actual measurable values when useful:
  - possession duration
  - spacing
  - defender proximity
  - contest score
  - shot quality estimate
  - result type
- Explanations should be short and readable, usually 1 to 4 paragraphs or a structured JSON object plus summary text.

### Defensive Breakdown Detector Rules

- This is the second AI feature priority.
- Start with rule-based or hybrid detection before pure model inference.
- Defensive breakdown labels should be tied to measurable thresholds whenever possible.
- Candidate breakdown types include:
  - late_closeout
  - missed_rotation
  - blown_switch
  - failed_help
  - overhelp_corner_release
- If a breakdown label is heuristic, the code and output must say so.

### Court Pattern Recognition Rules

- This is a later-stage feature.
- Do not begin implementation until the ingestion, normalization, possession pipeline, and defensive event pipeline are stable.
- Avoid pretending to classify plays beyond the evidence supported by the data.
- Classification confidence should be explicit.

### Provider Abstraction Rules

- LLM provider access should be abstracted behind a small interface.
- The rest of the codebase should not depend directly on a specific vendor SDK where avoidable.
- Support should be designed for:
  - local Ollama / LLaMA
  - Claude API
  - OpenAI API

### Prompt Design Rules

- Prompts should be stored in code or prompt templates, not scattered inline everywhere.
- Prompts should request basketball-specific, evidence-based language.
- Prompts should forbid unsupported speculation.
- Prompts should prefer structured outputs when downstream parsing matters.

### AI Output Rules

- Do not produce fake certainty.
- Do not invent causes unsupported by the metrics.
- Do not use generic hype language.
- Output should sound like a smart analyst, not a TV panelist.
- Keep summaries compact by default.

### Privacy / Cost Rules

- Default to local-first AI when practical.
- Cloud API calls should use compact, summarized inputs rather than raw full datasets.
- Avoid unnecessary token-heavy prompts.
- Never transmit secrets, credentials, or unrelated local data to model providers.

## Security, Privacy, and Repository Hygiene

This repository must never contain sensitive credentials or unnecessary personal data.

### Credentials

Never commit or track:

- API keys
- access tokens
- database credentials
- Azure connection strings
- private endpoints
- authentication headers

Credentials must always live in:

- `.env` files
- local environment variables
- secure secret managers if used later

Only `.env.example` should exist in the repository.

### Personal Data (PII)

Avoid storing personal data whenever possible.

If PII appears in source datasets:

- remove it
- obfuscate it
- hash or anonymize identifiers

The project should operate on IDs, metrics, and derived analytics rather than personal data fields.

### Data Size Discipline

Do not commit large datasets.

The repository should remain lightweight.

Never track:

- raw tracking dumps
- full parquet datasets
- large CSV exports
- video files
- large sample datasets

Use:

- schema examples
- very small synthetic fixtures
- minimal test samples

### Data Directory Policy

The following directories must be ignored by git:

```
data/raw/
data/staging/
data/processed/
```

These contain large or generated artifacts.

### Test Data Policy

Test datasets must be:

- tiny
- synthetic
- anonymized

Avoid real tracking data unless heavily reduced and scrubbed.

### Security Review Rule

Before any commit or pull request, confirm that the repository does not include:

- credentials
- private endpoints
- PII
- large datasets
- temporary outputs

When unsure, remove the data and recreate it locally.

### Guiding Principle

The repository should remain:

- secure
- privacy-conscious
- lightweight
- reproducible
