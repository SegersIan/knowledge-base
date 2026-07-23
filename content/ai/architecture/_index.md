---
bookCollapseSection: true
title: "AI & Architecture"
math: true
tags: ["AI", "Architecture"]
---

# AI & Architecture

DECISION STEP
│
├─ GATE 0 ── Should this step exist at all?
│            ├─ no  → DELETE / REDESIGN THE PROCESS
│            ├─ no  → HUMAN DOES IT
│            └─ yes ↓
│
├─ GATE 1 ── Can a competent human write down the rule?
│            └─ yes → [A] DETERMINISTIC LOGIC
│                     (code · decision tables · rules engine · DMN)
│            └─ no  ↓
│
├─ GATE 2 ── Is this "choose the best combination under constraints"?
│            └─ yes → [B] OPTIMISATION / SEARCH
│                     (MIP · CP-SAT · heuristics · simulation)
│            └─ no  ↓
│
├─ GATE 3 ── Structured/historical inputs + labelled outcomes?
│            └─ yes → [C] LEARNED MODEL
│                     ├─ C1 statistical / actuarial (GLM, GAM, credibility)
│                     ├─ C2 classic ML (GBM, RF, ranking, clustering)
│                     └─ C3 fine-tuned / small specialised model
│            └─ no  ↓
│
└─ GATE 4 ── FOUNDATION-MODEL LADDER — start at rung 0, justify every step up
             ├─ R0 retrieval only          — find, rank, surface. No generation.
             ├─ R1 single call             — one bounded call inside your code.
             ├─ R2 bounded workflow        — many calls, YOU wrote the sequence.
             ├─ R3 constrained agent       — model picks order, fixed toolset, capped.
             └─ R4 autonomous agent        — open objective, open toolset, long horizon.