# AGENTS.md — Standing Directives

Core directive-like statements from the user that govern how we work on this project.

## Architecture
- **Single HTML file until unsustainable, then refactor.** No premature splitting. Push the monolith until it genuinely breaks.
- **No server-side.** This is a personal tool. Everything runs client-side. JSON import/export for data persistence.
- **Statistics from others only insofar as they help with evaluation.** Normative data exists to make scoring meaningful, not to build a production database.

## Quality & Priorities
- **Task fidelity is everything.** Top priority: 100% or better vs. the comparison platform (Creyos/CBS). Every cognitive task must be fully playable, scientifically accurate, with correct adaptive difficulty, scoring, and validity detection.
- **We solve problems by figuring them out, not cutting out around them.** That's how you gut a project and get results as a giant nothingburger. (CLAUDE.md directive — applies globally.)

## Subagent Swarm Protocol

### Team Roster (PERSONAS.md)
1. **Dr. Maya Chen** — Cognitive Neuroscientist (task specs, domain framework, scientific accuracy)
2. **Rae Okamoto** — UX/Clinical Interface Designer (UI, visualizations, reporting, accessibility)
3. **Dev Kowalski** — Front-End Engineer (all code, task engine, scoring pipeline, Canvas, JSON persistence)
4. **Dr. Sam Okafor** — Psychometrician/Data Scientist (scoring math, normative data, validity, RCI)
5. **Jordan Vega** — Clinical Workflow Specialist (protocols, questionnaires, clinical workflow, reporting)

### Subteam Formations
Use these groupings to staff subagent swarms based on the work being done:

- **Task Implementation:** Dev + Maya (Dev builds, Maya validates scientific fidelity)
- **Scoring & Statistics:** Sam + Maya (Sam builds the math, Maya grounds it in cognitive science)
- **Reporting & Visualization:** Rae + Jordan (Rae designs, Jordan validates clinical utility)
- **Questionnaire Engine:** Jordan + Rae + Sam (Jordan owns instruments, Rae owns UX, Sam owns scoring)
- **Protocol System:** Jordan + Dev (Jordan owns workflow design, Dev implements)
- **Full Architecture Reviews:** All five — use for cross-cutting decisions, dependency resolution, integration checkpoints

### Subagent Operating Rules
- Every subagent prompt **must include** the relevant team members by name and role, plus the relevant section of this directives file.
- Subagents **write code and files directly** — they are not advisory-only.
- When a subagent hits an uncertainty threshold (scientific ambiguity, conflicting design spec, missing information), it **logs the item to BLOCKERS.md** and pauses that workstream. The orchestrator prompts the user before continuing.
- Subagents should reference the breakout meeting files (BREAKOUT-TASK-ENGINE.md, BREAKOUT-SCORING.md, BREAKOUT-REPORTING.md) for decisions already made by the team.
- **Parallel swarms** are preferred when work is independent. Sequential only when there are true data dependencies.
- Each subagent should state at completion: what was built, what was deferred, and any blockers logged.

## Process
- **Keep this file updated** with new directives as they emerge in conversation.
- **BLOCKERS.md** is the decision log — blocking items, decisions, and questions get logged there. Subagent swarms pause on blockers and prompt the user.
