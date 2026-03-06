# Pace and Space

Pace and Space is a Phoenix Suns basketball analytics app focused on deep offensive and defensive analysis using NBA tracking, play-by-play, and processed possession-level metrics.

This project is built for local-first development on an Apple Silicon Mac and should favor simple, inspectable, data-driven implementations over overly abstract architecture.

## Primary Goals

- Build a reliable local analytics workflow for Suns basketball data.
- Focus on both offense and defense, not highlight-chasing.
- Prefer measurable basketball concepts:
  - spacing
  - pace
  - shot quality
  - defensive contests
  - rotations
  - matchup pressure
  - possession outcomes
- Keep the codebase modular, readable, and easy to extend.

## Current Project Scope

The app should eventually support:

1. ingesting source data from APIs and/or local files
2. validating and normalizing tracking/play data
3. calculating derived basketball metrics
4. generating charts, summaries, and blog-ready insights
5. powering a lightweight app or dashboard experience

## Security and Privacy Policy

Pace and Space is designed to keep the repository secure, lightweight, and privacy-conscious.

Key rules:

- Credentials must never be committed to the repository.
- All secrets must live in local `.env` files or secure secret stores.
- The repository should only contain schemas, code, and minimal test fixtures.
- Large datasets and tracking files belong in local storage, not version control.
- Any personal or sensitive data should be anonymized or removed.

If a file risks exposing credentials, private infrastructure, or unnecessary personal data, it must not be committed.

## AI Roadmap

Pace and Space includes a deliberate AI layer, but AI should only operate on top of validated basketball data and processed metrics.

### AI Feature Priority

#### Phase 1 — MVP

**Possession Intelligence**

- Generate structured natural-language explanations for a possession using processed metrics.
- Input should be normalized possession data and derived metrics, not raw tracking dumps.
- Output should be concise, analyst-friendly basketball explanations suitable for dashboards, reports, and blog writing.

#### Phase 2 — Next Feature

**Defensive Breakdown Detector**

- Detect likely defensive mistakes using tracking-derived features.
- Examples:
  - late closeout
  - blown switch
  - missed help rotation
  - failed tag
  - over-help leading to open corner shot
- This feature should remain rules-first or hybrid before becoming fully model-driven.

#### Phase 3+ — Stretch Goal

**Court Pattern Recognition**

- Classify offensive actions and play structures from tracking data.
- Examples:
  - pick and roll
  - dribble handoff
  - flare screen
  - Spain pick and roll
  - ghost screen
- This should only be pursued after the possession and defensive event pipelines are stable.

## AI Design Principles

- AI does not replace the analytics pipeline.
- AI interprets structured outputs from the analytics pipeline.
- Do not send raw full-game tracking data into an LLM by default.
- Prefer compact, structured summaries as model inputs.
- If the AI makes a heuristic or uncertain claim, it should be labeled accordingly.
- All AI-generated text should be basketball-literate, concise, and traceable to metrics.

## Preferred AI Providers

The architecture should support interchangeable providers:

- local LLM via Ollama / LLaMA for privacy-first workflows
- Claude API for stronger reasoning and cleaner writing
- OpenAI API for flexible structured generation

Provider choice should be abstracted behind a small interface.

## Suggested AI Module Layout

- `src/ai/provider.py`
- `src/ai/possession_explainer.py`
- `src/ai/defensive_breakdown_detector.py`
- `src/ai/prompts.py`
- `src/ai/schemas.py`

## AI Output Style

AI output should be:

- concise
- evidence-based
- basketball-specific
- suitable for analysts and serious fans
- free of exaggerated media-style hype

Bad example:

- "The Suns absolutely clamped them and crushed their spacing."

Better example:

- "Phoenix compressed driving space early, forced a second-side reset, and contested the final jumper with a late but effective closeout."

## AI Build Priority

When choosing what to build next, prioritize:

1. possession explanations from structured metrics
2. rule-based detection of defensive breakdowns
3. hybrid AI + rules interpretation of defensive failures
4. offensive action classification from tracking patterns

## Development Environment

- Machine: Apple Silicon MacBook Air M4
- Memory budget: 24GB RAM
- OS: macOS
- Python: 3.12+
- Preferred execution: local-first
- GPU acceleration: PyTorch MPS when applicable

## Core Engineering Priorities

- correctness over cleverness
- low memory overhead
- minimal dependencies
- explicit schemas
- reproducible data processing
- readable output suitable for analysis and writing

## Build and Test Commands

### Environment Setup

- `python3 -m venv .venv`
- `source .venv/bin/activate`
- `pip install -r requirements.txt`

### Common Commands

- `pytest tests/`
- `python -m src.scraper --game-id 0022500898`
- `python -m src.processor --input data/raw/game_coords.parquet`
- `python -m src.azure_connect --game-id 0022500898`
- `python -m src.app`

Adjust module entry points if the package layout changes.

## Expected Directory Structure

- `src/` — application code
- `tests/` — automated tests
- `data/raw/` — raw downloaded or ingested files
- `data/staging/` — intermediate normalized files
- `data/processed/` — derived metrics and outputs
- `docs/` — project documentation and technical notes
- `notebooks/` — exploratory analysis only, not core production logic

## Data Handling Rules

- Raw tracking data is large and sensitive. Do not log raw frame-level payloads unless explicitly requested for debugging.
- Prefer aggregated or processed metrics in logs.
- Raw and intermediate data should remain git-ignored.
- All transformations should be deterministic where possible.

## App/Product Tone

The app should feel:

- sharp
- modern
- basketball-literate
- minimalist
- analytic rather than sensational

Avoid gimmicky UI or exaggerated sports media language.

## Git Commit Style

Use a commit style that is:

- professional
- readable by non-engineers
- slightly upbeat when natural
- descriptive enough to explain why the change matters

Format:

`[Area] Summary: Why this matters.`

Examples:

- `[Scraper] Fast Break: Added March game filtering so Suns pulls are easier to target.`
- `[Processor] Clean Look: Normalized possession fields to reduce downstream parsing errors.`
- `[Defense] Tight Coverage: Added contest-distance calculations for perimeter shots.`
- `[Cleanup] Clear Skies: Removed stale temp outputs and tightened ignore rules.`

Do not force puns if they make the message worse.

## What Claude Should Optimize For

When making implementation choices, prefer:

1. simpler code over clever abstractions
2. explicit schemas over inferred structures
3. memory-efficient reads over full-file loads
4. local reproducibility over cloud convenience
5. basketball-valid metrics over vague narrative conclusions
