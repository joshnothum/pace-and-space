# ROADMAP.md
# Pace and Space Development Roadmap

Pace and Space is a Phoenix Suns analytics project focused on extracting meaningful basketball insights from tracking data, play-by-play data, and derived possession metrics.

The project emphasizes:

- disciplined analytics
- reproducible data pipelines
- minimalist engineering
- explainable AI-assisted insights

The goal is not to build a giant sports platform.
The goal is to build a **focused Suns analytics engine** capable of powering deep basketball analysis.

---

# 1. Guiding Principles

## Data First
All conclusions must originate from measurable data.

AI can interpret results, but the analytics pipeline must generate the evidence.

## Minimalist Architecture
Small modules, simple pipelines, and explicit schemas.

Avoid unnecessary frameworks or over-engineering.

## Local First
Development should run reliably on a local Apple Silicon machine.

Cloud services should only be used when they provide real value.

## Explainability
Metrics, models, and AI outputs should always be traceable back to measurable features.

---

# 2. Project Phases

The project will be developed in clear stages to avoid uncontrolled scope expansion.

---

# Phase 0 — Foundations

This phase establishes the engineering structure and rules of the project.

### Goals

Create the core project architecture so development is stable and reproducible.

### Deliverables

Project configuration:

- `CLAUDE.md`
- `AGENTS.md`
- `SCHEMA.md`
- `AI_ARCHITECTURE.md`
- `ROADMAP.md`
- `.env.example`

Development structure:

```
src/
data/
tests/
docs/
notebooks/
```

Initial dependencies:

- pandas / polars
- pyarrow
- nba_api
- azure-storage-blob
- pytest

Environment management:

- python virtual environment
- direnv automatic activation

### Exit Criteria

The repository is structured, documented, and ready for feature development.

---

# Phase 1 — Data Ingestion & Normalization

This phase builds the **data foundation** for all future analytics.

### Goals

Ingest and normalize basketball data into a consistent structure.

### Data Sources

Possible sources include:

- CourtOptix tracking data
- PlayByPlayV3 from `nba_api`
- locally stored parquet tracking exports

### Features

Implement modules:

```
src/scraper.py
src/azure_connect.py
src/normalizer.py
```

Responsibilities:

- download or ingest tracking data
- validate schema
- normalize records
- store raw files in `data/raw`
- store normalized files in `data/staging`

### Exit Criteria

The project can ingest a game and produce normalized tracking datasets.

---

# Phase 2 — Possession Engine

This phase converts tracking and event data into **possession-level analytics**.

### Goals

Segment games into possessions and compute useful metrics.

### Features

Implement:

```
src/possessions/engine.py
src/metrics/spacing.py
src/metrics/defense.py
```

Key metrics:

- possession duration
- offensive spacing
- defender proximity
- contest score
- shot quality estimate
- defensive rotation count

Outputs stored in:

```
data/processed/possessions.parquet
```

### Exit Criteria

A full game can be processed into possession-level metrics.

---

# Phase 3 — AI Possession Intelligence (MVP AI)

This is the **first AI feature**.

### Goal

Generate basketball explanations for possessions using structured metrics.

### Feature

Module:

```
src/ai/possession_explainer.py
```

Input:

```
PossessionExplanationInput
```

Output:

```
PossessionExplanationOutput
```

AI should:

- interpret possession metrics
- describe offensive and defensive dynamics
- produce concise basketball explanations

### Supported AI providers

- local LLaMA via Ollama
- Claude API
- OpenAI API

### Exit Criteria

Possessions can be processed and explained by the AI layer.

---

# Phase 4 — Defensive Breakdown Detector

This feature identifies defensive failures automatically.

### Goal

Detect and label defensive breakdowns using tracking-derived metrics.

### Candidate breakdown types

- late closeout
- missed rotation
- blown switch
- failed help
- overhelp leading to open shot

### Implementation Strategy

Step 1
Rule-based detection of candidate events.

Step 2
Optional AI explanation of the event.

Modules:

```
src/ai/defensive_breakdown_detector.py
src/defense/events.py
```

Outputs stored in:

```
data/processed/defense_events.parquet
```

### Exit Criteria

The system can flag and explain defensive breakdown events.

---

# Phase 5 — Analytics App

Once the analytics pipeline works, build a simple interface.

### Goal

Allow users to explore Suns analytics outputs.

### Possible tools

- Streamlit
- lightweight web UI
- CLI reports

Example features:

- possession explorer
- defensive breakdown viewer
- game summary generation
- chart visualizations

Module:

```
src/app.py
```

### Exit Criteria

Users can explore processed analytics through a simple interface.

---

# Phase 6 — Game Reports & Blog Output

This phase enables **content generation**.

### Goal

Turn analytics outputs into structured written analysis.

### Feature

Module:

```
src/ai/game_report_generator.py
```

Inputs:

- possession explanations
- defensive events
- team-level metrics

Outputs:

- blog-ready game summaries
- analytical reports

Example output:

```
Suns Defensive Report

Phoenix held Denver to 0.92 points per possession in the half court.
Aggressive nail help forced eight late-clock attempts.
Ryan Dunn led the team with five strong contests inside six feet.
```

### Exit Criteria

The system can generate a coherent game summary automatically.

---

# Phase 7 — Court Pattern Recognition (Stretch Goal)

This is an advanced research feature.

### Goal

Classify offensive actions from tracking data.

### Examples

- pick and roll
- dribble handoff
- flare screen
- Spain pick and roll
- ghost screen

### Possible methods

- rules-based detection
- ML classification models
- hybrid AI + feature engineering

Module:

```
src/ai/pattern_classifier.py
```

### Status

Experimental.

Only begin after earlier phases are stable.

---

# 3. Version Milestones

## Version 0.1
Foundations complete.

## Version 0.2
Data ingestion and normalization working.

## Version 0.3
Possession engine operational.

## Version 0.4
AI possession explanations available.

## Version 0.5
Defensive breakdown detector working.

## Version 1.0
Analytics app and report generation available.

---

# 4. Non-Goals

To maintain focus, the project intentionally avoids:

- fantasy sports integrations
- betting predictions
- player scouting systems
- fully autonomous coaching tools
- social media automation
- live in-game analytics

The project is focused on **deep basketball analysis**, not real-time sports media.

---

# 5. Success Criteria

Pace and Space succeeds if it can:

- ingest real game data
- compute meaningful possession metrics
- identify defensive breakdowns
- generate AI-assisted explanations
- produce publishable Suns analytics insights

---

# 6. Long-Term Vision

If the system becomes stable, it could evolve into:

- a Suns analytics blog
- a public dashboard
- a research platform for basketball analytics
- a portfolio project demonstrating applied AI + sports analytics

The project should remain:

- disciplined
- analytically honest
- technically clean
- enjoyable to work on
