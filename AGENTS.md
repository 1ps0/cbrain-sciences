# AGENTS.md — Standing Directives

Core directive-like statements from the user that govern how we work on this project.

## Architecture
- **Single HTML file until unsustainable, then refactor.** No premature splitting. Push the monolith until it genuinely breaks.
- **No server-side.** This is a personal tool. Everything runs client-side. JSON import/export for data persistence.
- **Statistics from others only insofar as they help with evaluation.** Normative data exists to make scoring meaningful, not to build a production database.

## Quality & Priorities
- **Task fidelity is everything.** Top priority: 100% or better vs. the comparison platform (Creyos/CBS). Every cognitive task must be fully playable, scientifically accurate, with correct adaptive difficulty, scoring, and validity detection.
- **We solve problems by figuring them out, not cutting out around them.** That's how you gut a project and get results as a giant nothingburger. (CLAUDE.md directive — applies globally.)

## Process
- **Keep this file updated** with new directives as they emerge in conversation.
- **BLOCKERS.md** is the decision log — blocking items, decisions, and questions get logged there. Subagent swarms pause on blockers and prompt the user.
