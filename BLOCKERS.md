# BLOCKERS.md — Decision Log

Blocking items, decisions, and questions that arise during the swarm buildout. Subagents log items here when they hit uncertainty thresholds. The user is prompted before work continues past a blocker.

## Status Key
- **OPEN** — Needs user input before work can proceed
- **DECIDED** — Resolved, decision recorded
- **DEFERRED** — Pushed to a later phase or v2

---

## Blockers

*(None yet — swarm buildout has not started)*

---

## Decisions

| # | Date | Topic | Decision | Decided By |
|---|------|-------|----------|------------|
| D1 | 2026-03-22 | Fidelity standard | 95% gameplay + construct equivalence + reporting exceeds Creyos | Team (Icebreaker) |
| D2 | 2026-03-22 | Visualization tech | SVG for all report visualizations, Canvas for task rendering only | Rae + Dev (Breakout) |
| D3 | 2026-03-22 | Radar chart | Killed — replaced with grouped domain bars | Rae + Jordan (Breakout) |
| D4 | 2026-03-22 | Timed task tab-switch | Clock keeps running, event logged for validity | Dev + Maya (Breakout) |
| D5 | 2026-03-22 | Bayesian adjustment | adjusted_z = r_tt × z_raw (simple reliability shrinkage) | Sam + Maya (Breakout) |
| D6 | 2026-03-22 | RCI thresholds | Asymmetric: z_crit 1.28 decline, 1.645 improvement | Sam + Maya (Breakout) |
| D7 | 2026-03-22 | Normative data approach | Parametric curves with per-task parameters, not hand-specified cells | Sam + Maya (Breakout) |
| D8 | 2026-03-22 | Age norm interpolation | Linear interpolation between bin midpoints (no boundary cliffs) | Sam (Breakout) |
| D9 | 2026-03-22 | Print/PDF strategy | @media print CSS, zero dependencies | Rae + Jordan (Breakout) |
| D10 | 2026-03-22 | Domain composites | Hampshire et al. 3-factor + Concentration, threshold 0.40 | Sam + Maya (Breakout) |

---

## Open Questions

*(Tracked here when they don't block work but need eventual resolution)*

| # | Topic | Question | Raised By |
|---|-------|----------|-----------|
| Q1 | Everyday activity examples | Who writes the age-stratified, classification-specific example text? Need curated content per task × age bracket × classification level. | Jordan (Breakout) |
| Q2 | Dementia screener classifier | V1 can't train an ML model — should we implement a simplified rule-based heuristic instead, or defer entirely? | Jordan + Sam |
| Q3 | Double Trouble RT validity | Need specific reaction time bounds per trial type (CC/CI/IC/II) — design doc gives ranges but implementation needs exact thresholds | Sam |
