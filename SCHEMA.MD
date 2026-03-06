# SCHEMA.md

# Pace and Space Data Structures

This document defines the expected data structures used by Pace and Space.

The goal is to prevent schema drift and stop the assistant from inventing fields or guessing types.

---

# 1. Raw Tracking Input Schema

## Source

Primary source: Azure Blob Storage CourtOptix tracking exports

## Typical Location

`/tracking/2025-26/`

## Format

Parquet (`.parquet`)

## Raw Tracking Record

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `game_id` | string | yes | NBA game identifier, e.g. `0022500898` |
| `timestamp_ms` | int64 | yes | Unix epoch timestamp in milliseconds |
| `game_clock_seconds` | float | yes | Time remaining in the current period, in seconds |
| `period` | int | yes | Regulation periods are 1-4, overtime is 5+ |
| `person_id` | string | no | NBA player identifier for tracked person; may be null for ball-only rows depending on source format |
| `team_id` | string | no | NBA team identifier; Phoenix Suns is `1610612756` |
| `object_type` | string | yes | Expected values may include `player` or `ball` depending on feed |
| `x_coord` | float | yes | Court X coordinate in feet |
| `y_coord` | float | yes | Court Y coordinate in feet |
| `z_coord` | float | no | Height/elevation in feet; often used for ball arc or body point elevation |
| `skeletal_data` | struct / nested object | no | Pose-estimation body point map when available |
| `ball_handler_id` | string | no | NBA player ID currently marked as ball-handler |
| `event_id` | string | no | Upstream event identifier if provided by source |
| `frame_id` | int64 | no | Sequential frame identifier if provided by source |

## Notes

- Exact upstream CourtOptix exports may vary by season or delivery format.
- Code should validate available columns before processing.
- Do not assume every record contains `skeletal_data`.
- Do not assume every record represents a player; some feeds include ball rows.

---

# 2. Skeletal Data Schema

`skeletal_data` is a nested structure containing tracked joint coordinates for a player.

## Expected Usage

We primarily care about:

- `LEFT_WRIST`
- `RIGHT_WRIST`
- `NOSE`
- `LEFT_ANKLE`
- `RIGHT_ANKLE`

These are used for derived features such as:

- hand height during contests
- defensive stance width
- body orientation approximations
- visual contest heuristics

## Example Shape

```json
{
  "LEFT_WRIST": { "x": 21.4, "y": 11.2, "z": 6.1 },
  "RIGHT_WRIST": { "x": 22.0, "y": 11.0, "z": 6.0 },
  "NOSE": { "x": 21.7, "y": 10.8, "z": 5.6 },
  "LEFT_ANKLE": { "x": 21.2, "y": 9.5, "z": 0.4 },
  "RIGHT_ANKLE": { "x": 22.1, "y": 9.4, "z": 0.4 }
}
```

## Validation Rules

Joint map keys should be treated as optional unless a downstream metric explicitly requires them.

Missing joints should not crash unrelated workflows.

Metrics depending on missing joints should return `null` or a clearly documented fallback.

---

# 3. Normalized Internal Tracking Schema

After ingestion, raw tracking data may be normalized into a cleaner internal structure.

## Recommended Normalized Fields

| Field | Type | Required | Description |
|------|------|------|-------------|
| game_id | string | yes | NBA game identifier |
| frame_id | int64 | no | Sequential frame ID if available |
| timestamp_ms | int64 | yes | Frame timestamp |
| period | int | yes | Period number |
| game_clock_seconds | float | yes | Seconds remaining in period |
| person_id | string | no | Player identifier |
| team_id | string | no | Team identifier |
| object_type | string | yes | player or ball |
| x_coord | float | yes | Normalized court X |
| y_coord | float | yes | Normalized court Y |
| z_coord | float | no | Height/elevation |
| ball_handler_id | string | no | Current ball-handler |
| skeletal_data | object | no | Nested pose data |
| source_file | string | yes | Source parquet filename |
| ingested_at | string / datetime | yes | Ingestion timestamp |

---

# 4. Processed Possession-Level Metrics Schema

Processed outputs should be stored separately from raw tracking rows.

## Recommended Output Location

- `data/processed/possessions.parquet`
- `data/processed/defense_events.parquet`
- `data/processed/offense_events.parquet`
- `data/processed/game_summary.json`

## Possession Metrics Record

| Field | Type | Required | Description |
|------|------|------|-------------|
| game_id | string | yes | NBA game identifier |
| possession_id | string | yes | Internal possession identifier |
| period | int | yes | Period number |
| start_game_clock_seconds | float | yes | Possession start clock |
| end_game_clock_seconds | float | yes | Possession end clock |
| offense_team_id | string | yes | Offensive team |
| defense_team_id | string | yes | Defensive team |
| points_scored | int | yes | Points scored during possession |
| result_type | string | yes | Examples: made_shot, missed_shot, turnover, foul, free_throws |
| pace_seconds_used | float | no | Possession duration |
| average_spacing_feet | float | no | Derived spacing metric |
| average_defender_proximity | float | no | Mean defender distance to primary offensive player or shooter |
| shot_quality_estimate | float | no | Heuristic or modeled estimate; document method |
| rotation_count | int | no | Count of major defensive rotations if modeled |
| contest_score | float | no | Derived defensive contest metric |
| created_at | string / datetime | yes | Record creation timestamp |

---

# 5. Defensive Event Schema

This project can use named defensive event objects, but they should remain analytically grounded.

## Example Defensive Event Record

```json
{
  "event_id": "DEF-2026-0001",
  "game_id": "0022500898",
  "period": 4,
  "player_ids": ["1630537", "1642263"],
  "event_type": "collapse",
  "intensity_score": 92.4,
  "is_blocked_shot": true,
  "closest_defender_distance_feet": 0.4,
  "duration_seconds": 3.2
}
```

## Field Definitions

| Field | Type | Required | Description |
|------|------|------|-------------|
| event_id | string | yes | Internal event identifier |
| game_id | string | yes | NBA game identifier |
| period | int | yes | Period number |
| player_ids | array[string] | yes | Players involved in event |
| event_type | string | yes | Example values: contest, trap, collapse, rotation, block |
| intensity_score | float | no | Composite score; method must be documented |
| is_blocked_shot | bool | no | Whether event includes a blocked shot |
| closest_defender_distance_feet | float | no | Closest defender-to-ball or defender-to-shooter distance |
| duration_seconds | float | no | Event duration |
| source_possession_id | string | no | Related possession identifier |

---

# 6. Schema Rules for Claude

When generating code in this repository:

- Do not invent new schema fields without documenting them here.
- Do not rename existing fields casually.
- Validate field existence before use.
- Treat missing nested skeletal fields as expected edge cases.
- Document heuristic metrics clearly.
- Prefer Parquet for large tabular outputs.
- Prefer JSON only for compact summaries or configuration-like outputs.

---

# 7. Memory-Efficient Loading Guidance

Use column projection whenever possible.

## Pandas Example

```python
import pandas as pd

tracking_df = pd.read_parquet(
    "data/raw/game_data.parquet",
    columns=[
        "game_id",
        "timestamp_ms",
        "game_clock_seconds",
        "period",
        "person_id",
        "team_id",
        "x_coord",
        "y_coord",
        "z_coord",
        "skeletal_data",
        "ball_handler_id",
    ],
)
```

## PyArrow Example

```python
import pyarrow.parquet as pq

tracking_table = pq.read_table(
    "data/raw/game_data.parquet",
    columns=[
        "game_id",
        "timestamp_ms",
        "game_clock_seconds",
        "period",
        "person_id",
        "team_id",
        "x_coord",
        "y_coord",
        "z_coord",
        "skeletal_data",
        "ball_handler_id",
    ],
)
```

---

# 8. Important Warning

CourtOptix delivery details may change.

If a real source file conflicts with this document, code should:

1. Inspect the real schema.
2. Report the mismatch clearly.
3. Update the normalization layer deliberately.
4. Avoid silent assumptions.

---

---

# 9. AI Input and Output Schemas

This section defines the structures used by the AI layer.

AI features should consume validated processed data, not raw frame dumps by default.

## 9.1 Possession Intelligence Input Schema

This schema is the preferred input for the first AI feature: possession explanation.

### PossessionExplanationInput

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `game_id` | string | yes | NBA game identifier |
| `possession_id` | string | yes | Internal possession identifier |
| `period` | int | yes | Period number |
| `offense_team_id` | string | yes | Offensive team identifier |
| `defense_team_id` | string | yes | Defensive team identifier |
| `start_game_clock_seconds` | float | yes | Possession start clock |
| `end_game_clock_seconds` | float | yes | Possession end clock |
| `pace_seconds_used` | float | no | Possession duration |
| `points_scored` | int | yes | Points scored on the possession |
| `result_type` | string | yes | Possession result |
| `average_spacing_feet` | float | no | Average offensive spacing |
| `average_defender_proximity` | float | no | Average defender proximity |
| `shot_quality_estimate` | float | no | Heuristic or modeled shot quality |
| `rotation_count` | int | no | Defensive rotations identified |
| `contest_score` | float | no | Contest metric |
| `primary_event_tags` | array[string] | no | Optional tags such as `drive_kick`, `late_clock`, `corner_three`, `paint_touch` |
| `notes` | string | no | Optional analyst or pipeline notes |

## Example

```json
{
  "game_id": "0022500898",
  "possession_id": "POS-2234",
  "period": 3,
  "offense_team_id": "1610612756",
  "defense_team_id": "1610612743",
  "start_game_clock_seconds": 418.2,
  "end_game_clock_seconds": 410.0,
  "pace_seconds_used": 8.2,
  "points_scored": 0,
  "result_type": "missed_shot",
  "average_spacing_feet": 21.3,
  "average_defender_proximity": 2.1,
  "shot_quality_estimate": 0.44,
  "rotation_count": 3,
  "contest_score": 78.4,
  "primary_event_tags": ["drive_kick", "late_clock"]
}
```

## 9.2 Possession Intelligence Output Schema

### PossessionExplanationOutput

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `game_id` | string | yes | NBA game identifier |
| `possession_id` | string | yes | Internal possession identifier |
| `summary` | string | yes | Main basketball explanation |
| `confidence_label` | string | no | Example values: `high`, `medium`, `low`, `heuristic` |
| `supporting_factors` | array[string] | no | Key metrics or conditions used in explanation |
| `flagged_limitations` | array[string] | no | Missing data or uncertainty notes |
| `generated_by` | string | yes | AI provider or module name |
| `created_at` | string / datetime | yes | Generation timestamp |

## Example

```json
{
  "game_id": "0022500898",
  "possession_id": "POS-2234",
  "summary": "Phoenix created decent initial spacing, but the defense rotated quickly and forced a contested late-clock attempt after the second-side action stalled.",
  "confidence_label": "medium",
  "supporting_factors": [
    "pace_seconds_used=8.2",
    "average_spacing_feet=21.3",
    "rotation_count=3",
    "contest_score=78.4"
  ],
  "flagged_limitations": [],
  "generated_by": "ollama_llama3",
  "created_at": "2026-03-06T10:15:00Z"
}
```

## 9.3 Defensive Breakdown Detector Input Schema

### DefensiveBreakdownInput

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `game_id` | string | yes | NBA game identifier |
| `possession_id` | string | yes | Related possession identifier |
| `period` | int | yes | Period number |
| `frame_window_start_ms` | int64 | no | Start of evaluated sequence |
| `frame_window_end_ms` | int64 | no | End of evaluated sequence |
| `defender_ids` | array[string] | yes | Defenders involved |
| `offender_ids` | array[string] | yes | Offensive players involved |
| `rotation_count` | int | no | Number of identified rotations |
| `average_closeout_distance_feet` | float | no | Average closeout distance |
| `max_help_distance_feet` | float | no | Furthest helper displacement |
| `late_rotation_seconds` | float | no | Delay in help or rotation timing |
| `contest_score` | float | no | Defensive contest metric |
| `shot_result` | string | no | Shot outcome if sequence ends in a shot |
| `event_tags` | array[string] | no | Sequence labels |

## 9.4 Defensive Breakdown Detector Output Schema

### DefensiveBreakdownOutput

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `game_id` | string | yes | NBA game identifier |
| `possession_id` | string | yes | Related possession identifier |
| `breakdown_detected` | bool | yes | Whether a breakdown was detected |
| `breakdown_type` | string | no | Example values: `late_closeout`, `missed_rotation`, `blown_switch`, `failed_help`, `overhelp_corner_release` |
| `summary` | string | no | Human-readable explanation |
| `confidence_label` | string | no | Example values: `high`, `medium`, `low`, `heuristic` |
| `supporting_factors` | array[string] | no | Supporting metric evidence |
| `generated_by` | string | yes | Detector name or provider |
| `created_at` | string / datetime | yes | Generation timestamp |

## 9.5 Court Pattern Recognition Schema

This is a future feature and should not be treated as stable yet.

### Candidate Pattern Labels

- `pick_and_roll`
- `dribble_handoff`
- `flare_screen`
- `spain_pick_and_roll`
- `ghost_screen`
- `isolation`
- `post_entry`
- `unknown`

### Rules

- Classification must include confidence.
- Unsupported certainty is not allowed.
- This feature should remain marked experimental until validated against labeled examples.

# Environment Configuration

## `.env.example`

This file defines environment variables needed to run the project.
Do **not** commit real credentials. Use this template to create your own `.env`.

```dotenv
# Azure
AZURE_STORAGE_ACCOUNT_NAME=
AZURE_STORAGE_CONTAINER_NAME=
AZURE_STORAGE_ACCOUNT_KEY=
AZURE_STORAGE_CONNECTION_STRING=

# NBA / API / App Settings
NBA_USER_AGENT=PaceAndSpace/0.1
DEFAULT_TEAM_ID=1610612756
DEFAULT_SEASON=2025-26

# Local Paths
RAW_DATA_DIR=data/raw
STAGING_DATA_DIR=data/staging
PROCESSED_DATA_DIR=data/processed

# App
APP_ENV=development
LOG_LEVEL=INFO
```

---

# Recommended Project Structure

```
pace-and-space/
├── CLAUDE.md
├── AGENTS.md
├── SCHEMA.md
├── .env.example
├── requirements.txt
├── src/
├── tests/
├── docs/
├── notebooks/
└── data/
    ├── raw/
    ├── staging/
    └── processed/
```

---

# Summary

This document establishes:

- the **tracking data schema**
- the **normalized internal representation**
- the **derived possession and defensive metrics**
- the **rules Claude must follow when generating code**
- the **environment configuration template**

The goal is to ensure Pace and Space remains:

- deterministic
- memory efficient
- analytics-driven
- reproducible
