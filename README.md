# VibesCheck — AI-Powered Relationship Health Analyser

A personal research prototype that analyses real chat conversation exports to produce a rigorous, data-driven assessment of relationship health — covering communication patterns, emotional dynamics, attachment style, and long-term sustainability.

> Input: a raw chat export (e.g. WhatsApp).
> Output: an Overall Relationship Health Score (0–100) with full transparent breakdown.

---

## What it does

VibesCheck runs an exported chat conversation through a 13-step LLM-powered pipeline that extracts 28 communication dimensions, maps them to 13 interpersonal traits, predicts the relationship stage, and synthesises everything into a single health score with confidence intervals.

It is designed to be honest — not a feel-good tool. False positives (saying a relationship is healthy when it is not) are treated as more harmful than false negatives.

---

## Pipeline overview

```
RAW CHAT EXPORT
      ↓
[1]  Auto-Tune Sessionizer       — finds optimal conversation boundary parameters
[2]  Sessionize                  — splits messages into coherent conversation sessions
[3]  Session QA & Annotation     — flags questions, repairs, empathy, hedges, humour, etc.
[4]  Raw Metric Extraction        — computes raw values for all 28 dimensions (no scoring yet)
[5]  Session EDA                  — exploratory analysis per session
[6]  HC-DS + Digest               — high-context digest summary per session
[7]  28D Scoring (1–5 scale)      — within-dyad normalised scores for each dimension
[8]  13T Trait Mapping            — maps 28 dimensions to 13 interpersonal traits
[9]  Session Briefs               — per-session narrative summaries
[10] Final Couple Summary         — aggregated summary across all sessions
[11] Relationship Stage Prediction (RSP)    — classifies stage RS1–RS7
[12] Stage-Adaptive Narrative Engine (SANE) — generates stage-appropriate narrative
[13] Overall Relationship Health Score (ORHS) ← synthesises all above
      ↓
FINAL OUTPUT
```

---

## The 28 Dimensions (28D)

Communication is measured across 28 dimensions including:

| Dimension | What it measures |
|-----------|-----------------|
| D01 — Response Latency | How quickly each person responds |
| D06 — Turn Alternation | Balance of conversational exchange |
| D09 — Closure Rate | Whether conversations reach natural endings |
| D10 — Unanswered Questions | Questions left ignored or dropped |
| D17 — Gratitude Markers | Frequency of appreciation and acknowledgement |
| D19 — Empathy Markers | Emotional attunement and validation |
| D20 — Repair Attempts | Recovery from conflict or tension |
| D23 — Reassurance Seeking | Anxiety-driven reassurance patterns |
| D24 — Planful Behaviour | Future orientation and shared planning |
| D25 — Topic Diversity | Range of conversation topics |
| D27 — Moral Alignment | Shared values and ethical consistency |
| D28 — Humour & Playfulness | Lightness and laughter in the relationship |
| ... | + 16 additional dimensions |

---

## The 13 Traits (13T)

The 28 dimensions are mapped to 13 interpersonal traits including attachment style, conflict style, emotional regulation, communication reciprocity, and long-term compatibility indicators.

---

## Overall Relationship Health Score (ORHS)

The ORHS is computed from five weighted components:

| Component | Weight | What it captures |
|-----------|--------|-----------------|
| Foundation | 25% | Engagement frequency, consistency, investment |
| Communication Quality | 30% | 28D critical dimensions, red flag penalties |
| Emotional Health | 20% | Attachment style, emotional regulation |
| Trajectory | 15% | Relationship stage + velocity + stability |
| Sustainability | 10% | Conflict resolution, growth capacity, shared values |

**Formula:**
```
ORHS = Σ(w_c × S_c × C_c × P_c)
Final score ∈ [0, 100] with 95% confidence intervals
```

Score interpretation:
- **85–100** — Top 5%. Strong foundation, excellent communication, healthy trajectory
- **70–84** — Well-functioning with minor areas for growth
- **50–69** — Functioning but notable gaps; active attention needed
- **30–49** — Multiple red flags; professional support recommended
- **0–29** — Severe dysfunction; urgent intervention advised

---

## Sessionizer

A key challenge in analysing chat data is defining where conversations begin and end. VibesCheck uses an **auto-tuned hybrid sessionizer** that selects optimal boundary parameters by scoring across 7 quality metrics:

- Time-gap detection (adaptive local threshold)
- Topic-shift detection (adjacency Jaccard similarity)
- Turn-taking cues (speaker switches + lull detection)
- Message density drops

Parameters are swept across a grid and the winner is selected automatically before any analysis begins.

---

## Tech stack

- **LLM pipeline**: GPT / Claude — each step is a structured JSON-only prompt fed to an LLM
- **Logic specification**: full deterministic spec in `/logic/` (equations, variable glossary, copy-paste prompts)
- **Input**: any plain-text chat export (WhatsApp, iMessage, etc.)
- **Output**: structured JSON + human-readable narrative

---

## Project structure

```
vibescheck.me/
├── logic/
│   ├── MasterSpec_Sessionizing_28D_13T.html     — full pipeline spec v1.0 (steps 1–10)
│   ├── unified_pipeline_spec.html               — full pipeline spec v1.1 (steps 1–13, incl. ORHS)
│   └── relationship_stage_pipelines.html        — relationship stage prediction logic
├── v0 logic 28 traits master file copy.csv      — 28-dimension trait definitions
└── v0 logic 28 traits master file copy.numbers  — Numbers spreadsheet version
```

---

## Status

Personal research prototype. The logic specification is complete (v1.1). Implementation is in progress.

---

## Author

Silvia Adinda — personal research project, 2025
