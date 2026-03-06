# PROJECT_CONTEXT.md

# Pace and Space — Project Context

This document defines domain knowledge, constants, and assumptions used throughout the Pace and Space analytics system.

It exists to prevent the codebase (and AI coding agents) from guessing basketball details or inventing project conventions.

---

# 1. Project Overview

**Pace and Space** is a Phoenix Suns analytics project designed to analyze offensive and defensive basketball performance using tracking data, possession segmentation, and derived metrics.

The system focuses on:

- possession-level analysis
- spacing metrics
- defensive pressure
- contest quality
- rotation behavior
- pace and tempo
- AI-assisted basketball explanations

The project is designed as a **data-first analytics engine** rather than a sports media platform.

---

# 2. Team Context

Primary team analyzed:

| Team | Value |
|-----|------|
| Team Name | Phoenix Suns |
| Team ID | 1610612756 |
| Conference | Western |
| Division | Pacific |

Most analytics and examples in the project will focus on Suns games.

However, the system should remain **generalizable to other NBA teams**.

---

# 3. Court Geometry

The project assumes standard NBA court dimensions.

| Measurement | Value |
|-------------|------|
| Court Length | 94 feet |
| Court Width | 50 feet |
| Hoop Height | 10 feet |
| Three Point Distance (Arc) | 23.75 feet |
| Corner Three Distance | 22 feet |
| Free Throw Line | 15 feet from backboard |

Tracking coordinate systems should be normalized to:

```
X axis: 0 → 94 (baseline to baseline)
Y axis: 0 → 50 (sideline to sideline)
```

---

# 4. Game Structure

Standard NBA game structure assumptions:

| Parameter | Value |
|----------|------|
| Regulation Periods | 4 |
| Period Length | 12 minutes |
| Overtime Length | 5 minutes |
| Shot Clock | 24 seconds |
| Offensive Rebound Reset | 14 seconds |

Possession duration should always be measured relative to **game clock and shot clock context when available**.

---

# 5. Possession Definition

A possession typically ends when one of the following occurs:

- made field goal
- defensive rebound
- turnover
- end of period
- free throw sequence completion

Edge cases include:

- offensive rebounds (same possession continues)
- loose ball fouls
- jump balls

The possession engine should treat **offensive rebounds as continuation events unless otherwise defined**.

---

# 6. Spacing Concepts

Spacing metrics attempt to quantify how well the offense stretches the defense.

Possible spacing indicators include:

- average distance between offensive players
- convex hull area of offensive player positions
- distance between ball handler and nearest defender
- weakside defender displacement

Spacing values are usually measured in **feet**.

Typical offensive spacing ranges:

| Spacing Type | Range |
|--------------|------|
| Poor spacing | < 15 ft |
| Average spacing | 15–20 ft |
| Good spacing | 20–25 ft |
| Excellent spacing | 25+ ft |

These ranges are heuristic and may be refined later.

---

# 7. Defensive Pressure Concepts

Defensive pressure is often represented by proximity and contest metrics.

Key concepts:

- **Defender proximity**: distance between shooter and nearest defender
- **Contest score**: derived metric combining proximity, hand height, and timing
- **Closeout distance**: distance traveled by defender during shot contest
- **Rotation count**: number of defensive rotations during possession

Typical defender proximity interpretations:

| Distance | Interpretation |
|---------|---------------|
| < 2 ft | Heavy contest |
| 2–4 ft | Good contest |
| 4–6 ft | Light contest |
| > 6 ft | Open shot |

These ranges are approximate and may evolve.

---

# 8. Pace Concepts

Pace refers to how quickly a team executes possessions.

Possession duration categories:

| Duration | Interpretation |
|----------|---------------|
| < 6 seconds | Transition / early offense |
| 6–12 seconds | Quick half-court action |
| 12–18 seconds | Normal half-court offense |
| > 18 seconds | Late clock |

These categories help the AI explanation layer describe offensive flow.

---

# 9. Defensive Breakdown Types

The system may detect several defensive breakdown patterns.

Examples:

| Breakdown Type | Description |
|----------------|-------------|
| late_closeout | Defender arrives too late to contest shooter |
| missed_rotation | Help defender fails to rotate on time |
| blown_switch | Expected defensive switch does not occur |
| failed_help | Weakside help defender does not engage |
| overhelp_corner_release | Too much help leaves corner shooter open |

These labels should remain **descriptive rather than judgmental**.

---

# 10. AI Interpretation Philosophy

AI components should follow these principles:

- interpret structured analytics outputs
- avoid inventing basketball facts
- cite metrics when possible
- acknowledge uncertainty when evidence is weak
- remain concise and analytical

AI should sound like a **basketball analyst**, not a sports talk host.

Bad style:

> "The Suns absolutely locked them down and destroyed the play."

Preferred style:

> "Phoenix collapsed the driving lane early, forcing a reset and a contested late-clock jumper."

---

# 11. Data Privacy & Repository Hygiene

The repository must remain:

- secure
- lightweight
- privacy-conscious

Rules:

- Never commit credentials.
- Never commit raw tracking datasets.
- Never commit large parquet or CSV files.
- Use `.env` for secrets.
- Only commit `.env.example`.

Sensitive data should be:

- removed
- anonymized
- obfuscated when necessary.

---

# 12. Directory Conventions

Expected project structure:

```
pace-and-space/
├── CLAUDE.md
├── AGENTS.md
├── SCHEMA.md
├── AI_ARCHITECTURE.md
├── ROADMAP.md
├── PROJECT_CONTEXT.md
├── .env.example
├── requirements.txt
│
├── src/
├── tests/
├── docs/
├── notebooks/
│
└── data/
    ├── raw/
    ├── staging/
    └── processed/
```

Large datasets should always live in the `data/` directory and remain git-ignored.

---

# 13. Terminology

| Term | Meaning |
|-----|-------|
| Possession | Continuous offensive sequence |
| Spacing | Offensive player distribution |
| Contest | Defensive challenge of a shot |
| Rotation | Defensive help movement |
| Breakdown | Defensive failure event |

These terms should be used consistently across the project.

---

# 14. Long-Term Vision

Pace and Space may evolve into:

- a Suns analytics dashboard
- a basketball research platform
- a blog or publication driven by data insights
- a portfolio project demonstrating sports analytics and AI integration

The system should remain:

- technically disciplined
- analytically honest
- easy to extend
- enjoyable to maintain
