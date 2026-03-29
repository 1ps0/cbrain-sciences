# BUILD-PLAN.md — v1 Implementation Plan

Detailed phase-by-phase build plan for the Cognitive Assessment Platform, structured for subagent swarm execution. Each phase specifies what gets built, who leads, dependencies, acceptance criteria, and subagent prompt requirements.

**Target artifact:** `cognitive-assessment.html` — a single self-contained HTML file.
**Estimated total size:** 20,000–35,000 lines (task engines ~5K, scoring ~3K, normative data ~3K, reporting/viz ~5K, questionnaires ~4K, protocols/workflow ~3K, CSS ~2K, data layer ~1K, clinical content ~4K+).

---

## Phase 0: Foundation

**Goal:** Build the HTML shell, CSS framework, module skeleton, data layer, Canvas infrastructure, timing system, and input abstraction. Every subsequent phase plugs into this scaffold.

**Team:** Dev (lead), Sam (scoring stubs + normative data JSON), Rae (CSS framework + BEM conventions)

**Dependencies:** None — this is the root.

### 0A: HTML Shell + CSS Framework

**What gets built:**
- DOCTYPE, meta viewport, charset
- `<style>` block with BEM naming conventions and task-specific prefixes
- CSS custom properties for the theme (colors, fonts, spacing, classification palette)
- Layout grid for platform shell: sidebar nav, main content area, Canvas overlay
- `.task-*__*` BEM class structure stubbed for all 12 tasks
- `@media print` skeleton (page breaks, hide chrome)
- `@media (max-width: 768px)` responsive breakpoints
- WCAG 2.1 AA: 4.5:1 contrast ratios, 44px minimum touch targets, visible focus indicators

**Acceptance criteria:**
- [ ] File opens in browser and renders a clean shell with nav sidebar and content area
- [ ] All BEM class prefixes documented in a comment table-of-contents
- [ ] CSS custom properties cover: classification colors (red/gray/green + teal), font stack, spacing scale
- [ ] Print stylesheet hides nav, forces white background, sets page margins
- [ ] Responsive: sidebar collapses to hamburger below 768px

**Subagent prompt must include:**
- AGENTS.md single-file directive
- BREAKOUT-REPORTING.md Exchange 45 (whitespace commitment, 24px minimum section padding)
- BREAKOUT-REPORTING.md Exchange 49 (responsive breakpoints: 1024px+ for reports, 320px admin)
- Rae's role from PERSONAS.md
- BEM convention from ICEBREAKER.md (`.task-spatial-span__grid` pattern)

**Estimated complexity:** ~800 lines CSS, ~50 lines HTML structure

---

### 0B: Module Skeleton + Utilities

**What gets built:**
- Namespaced module objects stubbed with public API signatures:
  - `TaskEngine` — task orchestration, current task pointer, game loop
  - `ScoringEngine` — raw→standard→percentile pipeline (stubs)
  - `NormativeData` — lookup and interpolation (stubs)
  - `ReportEngine` — report generation (stubs)
  - `ProtocolManager` — protocol definitions and administration flow (stubs)
  - `QuestionnaireEngine` — instrument rendering and scoring (stubs)
  - `DataLayer` — patient records, JSON import/export, session management
- Utility functions:
  - `mulberry32(seed)` — seeded PRNG (15 lines, from BREAKOUT-TASK-ENGINE.md Dev [31])
  - `Timer` object — `performance.now()` backbone (from BREAKOUT-TASK-ENGINE.md Dev [3])
  - `roundTo(value, decimals)` — deterministic rounding (from BREAKOUT-SCORING.md)
  - `normalCDF(x)` — Abramowitz & Stegun approximation (from BREAKOUT-SCORING.md)
  - `shuffle(array, prng)` — Fisher-Yates
  - UUID generator for patient IDs

**Acceptance criteria:**
- [ ] All 7 module objects exist with documented public API methods (can be empty functions)
- [ ] `mulberry32` produces identical sequences from identical seeds across Chrome/Safari/Firefox
- [ ] `Timer.elapsed()` returns sub-millisecond values via `performance.now()`
- [ ] `normalCDF(0)` returns 0.5, `normalCDF(1.96)` returns ~0.975
- [ ] `roundTo(1.23456789, 4)` returns 1.2346
- [ ] Module comment block at file top serves as table of contents with line-number anchors

**Subagent prompt must include:**
- BREAKOUT-TASK-ENGINE.md Dev [79] (file organization — 6 sections)
- BREAKOUT-SCORING.md (normalCDF implementation, roundTo specification)
- BREAKOUT-TASK-ENGINE.md Dev [31] (mulberry32 implementation)
- AGENTS.md (deterministic reproducibility requirement)
- Dev's role from PERSONAS.md

**Estimated complexity:** ~600 lines JS

---

### 0C: Canvas Infrastructure + Input System

**What gets built:**
- Single Canvas element, full-viewport, DPR-aware resolution (`canvas.width = rect.width * devicePixelRatio`)
- `canvasCoords(event)` — pointer event to Canvas-internal coordinate transform (from BREAKOUT-TASK-ENGINE.md Dev [13])
- Hit region system: `registerHitRegion(x, y, w, h, id, shape)`, `testHit(pointerX, pointerY)` — rebuilt every frame (from BREAKOUT-TASK-ENGINE.md Dev [11])
- Unified pointer event system: `pointerdown`, `pointerup`, `pointermove` with `performance.now()` timestamp capture as first line of handler (from BREAKOUT-TASK-ENGINE.md Dev [17])
- `visibilitychange` handler: timed tasks don't pause (log interruption), untimed tasks pause and resume (from BREAKOUT-TASK-ENGINE.md Dev [5])
- Inactivity timeout: 30s → "Continue?" dialog, 60s additional → task terminates with `abandoned` flag (from ICEBREAKER.md Dev)
- Exit task button: persistent corner button, sets `forceTerminate` flag (from BREAKOUT-TASK-ENGINE.md Dev [83])
- `requestAnimationFrame` game loop with `currentTask` delegation pattern (from BREAKOUT-TASK-ENGINE.md Dev [81])

**Acceptance criteria:**
- [ ] Canvas renders crisp on Retina displays (2x DPR)
- [ ] Hit regions correctly detect taps inside circles and rectangles
- [ ] Pointer coordinates are accurate after CSS scaling
- [ ] `performance.now()` timestamp captured before any processing in pointer handler
- [ ] Visibility change pauses/resumes correctly based on task `timed` flag
- [ ] Game loop delegates to `currentTask.update()` and `currentTask.render()` at ~60fps
- [ ] Exit button visible during task execution, triggers graceful termination

**Subagent prompt must include:**
- BREAKOUT-TASK-ENGINE.md Dev [3-17] (timing, Canvas, hit regions, pointer events, DPR)
- BREAKOUT-TASK-ENGINE.md Dev [81-83] (game loop, completion check, exit mechanism)
- BREAKOUT-TASK-ENGINE.md Maya [4-6] (visibility change policy, stimulus timing)
- Dev's role from PERSONAS.md

**Estimated complexity:** ~500 lines JS

---

### 0D: Data Layer

**What gets built:**
- `DataLayer` module with full implementation:
  - Patient CRUD: create (UUID, name, DOB, sex, optional handedness/education/notes), read, update, delete
  - Assessment result storage: per-patient, per-session, full trial-level data
  - JSON export: complete patient records + all assessment data + computed scores + metadata
  - JSON import: parse, UUID-based merge-on-import with confirmation data, create new for unknown UUIDs
  - LocalStorage convenience cache (read/write on changes, fallback if unavailable)
- Patient data schema:
  ```
  { id: UUID, name, dob, sex, handedness?, education?, notes?,
    sessions: [{ id, date, protocol, tasks: [resultObject], questionnaires: [resultObject] }] }
  ```

**Acceptance criteria:**
- [ ] Create patient → UUID generated, stored in memory and LocalStorage
- [ ] Export produces valid JSON containing all patient and session data
- [ ] Import with existing UUID merges sessions (no duplicates)
- [ ] Import with new UUID creates new patient record
- [ ] Required fields enforced: name, DOB, sex
- [ ] Round-trip: export → import → export produces identical JSON

**Subagent prompt must include:**
- BREAKOUT-REPORTING.md Exchange 35-37 (patient management, UUID, merge-on-import, required fields)
- ICEBREAKER.md (JSON import/export as source of truth, LocalStorage as cache)
- Dev and Jordan roles from PERSONAS.md

**Estimated complexity:** ~400 lines JS

---

### 0E: Adaptive Engines + Scoring Function Stubs

**What gets built:**
- `createStaircase(config)` — shared staircase for Memory domain + Digit Span (from BREAKOUT-TASK-ENGINE.md Dev [19])
  - Parameters: `startLevel`, `floor`, `ceiling`
  - Logic: +1 correct, -1 error, 3 consecutive floor failures terminates
  - Score: average of correct levels
  - `consecutiveFloorFails` resets on success at floor
- `createTimedAdaptive(config)` — shared timed adaptive for Reasoning + Feature Match (from BREAKOUT-TASK-ENGINE.md Dev [27])
  - Parameters: `startLevel`, `floor`, `ceiling`, `duration`
  - Logic: +1 level on correct, -1 on error, time-bounded
- `createTokenSearchState(startBoxes)` — Token Search wrapper (from BREAKOUT-TASK-ENGINE.md Dev [25])
- Five scoring function types (from BREAKOUT-TASK-ENGINE.md Dev [63]):
  - Type A: `scoreStaircaseAvg(correctLevels)` — Spatial Span, Digit Span, Number Ladder, Paired Associates
  - Type B: `scoreWeightedCMP(trials, config)` — Rotations, Polygons, Odd One Out, Feature Match (configurable correct/incorrect weights)
  - Type C: `scoreCMI(trials)` — Double Trouble, Grammatical Reasoning
  - Type D: `scoreSpatialPlanning(puzzles, maxPoints)` — Spatial Planning
  - Type E: `scoreTokenSearch(problemScores)` — Token Search

**Acceptance criteria:**
- [ ] Staircase: level 4 start, correct→5, correct→6, error→5, works correctly
- [ ] Staircase: 3 consecutive failures at floor terminates
- [ ] Staircase: score is average of correct levels (not max)
- [ ] Timed adaptive: `isExpired()` returns true after duration
- [ ] All 5 scoring functions produce correct outputs for known test inputs
- [ ] Type B scoring accepts parameterized weights per task

**Subagent prompt must include:**
- BREAKOUT-TASK-ENGINE.md Maya [18-24] (staircase rules, consecutive failure logic)
- BREAKOUT-TASK-ENGINE.md Dev [19-27] (staircase code, timed adaptive code, token search)
- BREAKOUT-TASK-ENGINE.md Dev [63-65], Maya [64-66] (scoring functions, Type B parameterization)
- BREAKOUT-SCORING.md (raw score formulas per task)
- Sam and Maya roles from PERSONAS.md

**Estimated complexity:** ~400 lines JS

---

### Phase 0 — Aggregate Acceptance

- [ ] `cognitive-assessment.html` opens in Chrome/Safari/Firefox and renders the platform shell
- [ ] Canvas is visible and responsive to pointer events
- [ ] All 7 module namespaces exist with public API stubs
- [ ] Utilities (PRNG, Timer, CDF, rounding) pass unit checks in console
- [ ] Data layer supports full patient CRUD + JSON round-trip
- [ ] Adaptive engines and scoring functions produce correct outputs
- [ ] File has a clear section-based organization with comment TOC

**Total Phase 0 estimated lines:** ~2,800

---

## Phase 1: Proving Ground (4 Reference Tasks)

**Goal:** Implement 4 tasks — one per cognitive domain — that exercise every subsystem: staircase, timed execution, timed+adaptive, number pad input, Canvas rendering, stimulus generation, and scoring types A/B/C. This phase proves the architecture before scaling to 12 tasks.

**Team:** Dev (lead implementation), Maya (scientific validation per task), Sam (scoring integration), Rae (task UI polish)

**Dependencies:** Phase 0 complete (Canvas, input, adaptive engines, scoring stubs, data layer)

### 1A: Spatial Span (Memory Domain)

**Task properties:** Untimed, adaptive (staircase), Memory domain, scoring Type A
**Proves:** Staircase engine, Canvas grid rendering, sequential tap input, study→recall paradigm, visibility pause behavior

**What gets built:**
- `TaskSpatialSpan` object implementing standard interface: `init`, `start`, `render`, `handleInput`, `update`, `getResults`, `cleanup`
- Config constants: `startLevel: 4`, `floor: 2`, `gridSize: 16` (4x4), `flashDuration: 1000ms`, `flashGap: 500ms`, `preSequenceDelay: 1000ms`, `postSequenceDelay: 500ms`
- State machine phases: INSTRUCTIONS → PRACTICE → STUDY (sequence flashing) → RECALL (tap collection) → FEEDBACK → next trial or COMPLETE
- Stimulus generation: `generateSpatialSpanSequence(level, gridSize, prng)` — Fisher-Yates shuffle, take first N (from BREAKOUT-TASK-ENGINE.md Dev [91])
- Regular 4x4 grid layout (matching CBS/Creyos reference, not classical Corsi irregular — from BREAKOUT-TASK-ENGINE.md Maya [88])
- Recall: collect N taps, show visual feedback per tap (highlight + sequence number), evaluate only after Nth tap — no undo (from BREAKOUT-TASK-ENGINE.md Maya [92-94])
- Stimulus timing by elapsed time, not frame count (from BREAKOUT-TASK-ENGINE.md Dev [7])
- Per-trial sub-seed from master PRNG (from BREAKOUT-TASK-ENGINE.md Dev [35])
- Result object: `{ taskId, score, trials: [{level, correct, rt, timestamp}], metadata: {seed, startTime, endTime, visibilityChanges, terminationReason} }`

**Acceptance criteria:**
- [ ] Grid of 16 boxes renders centered on Canvas
- [ ] Sequence flashes boxes one at a time with correct timing (1000ms on, 500ms gap)
- [ ] Player can tap boxes in order; tapped boxes highlight with sequence number
- [ ] Correct sequence → staircase advances (+1)
- [ ] Incorrect sequence → staircase retreats (-1, floor 2)
- [ ] 3 consecutive failures at floor → task terminates
- [ ] Score = average of difficulty levels on correct trials (not max span)
- [ ] Trial-level data logged with timestamps
- [ ] Tab visibility change pauses the task (untimed behavior)
- [ ] Same PRNG seed produces identical sequence

**Subagent prompt must include:**
- BREAKOUT-TASK-ENGINE.md Maya [18-22] (staircase rules), Dev [87-95] (Spatial Span specifics: grid size, sequence generation, no undo, evaluation after full sequence)
- BREAKOUT-TASK-ENGINE.md Maya [86-90] (regular grid layout decision, 4x4, paradigmVariant note)
- BREAKOUT-TASK-ENGINE.md Dev [33-35] (per-trial sub-seeds)
- BREAKOUT-TASK-ENGINE.md Maya [80] (result object structure)
- Phase 0 module APIs (Canvas, hit regions, staircase, Timer)
- Dev and Maya roles from PERSONAS.md

**Estimated complexity:** ~300 lines JS

---

### 1B: Double Trouble (Concentration Domain)

**Task properties:** Timed (90s), non-adaptive (fixed difficulty), Concentration domain, scoring Type C
**Proves:** Timed engine, complex trial type generation (Stroop CC/CI/IC/II), binary choice input, text rendering on Canvas, block-balanced randomization

**What gets built:**
- `TaskDoubleTrouble` object with standard interface
- Trial generator: 4-condition Stroop (CC/CI/IC/II) with block-balanced distribution — balanced blocks of 4 types, shuffled (from BREAKOUT-TASK-ENGINE.md Maya [106])
- Stimulus generation per Maya [70]:
  1. Pick `targetWord` from color set, `targetInk` ≠ `targetWord`
  2. `correctInk = targetWord` (match target MEANING to response INK)
  3. CC/CI controls whether correct response word matches its own ink
  4. IC/II controls whether distractor word matches its own ink
  5. Random left/right placement of correct/distractor
- Pre-generate 100+ trials (from BREAKOUT-TASK-ENGINE.md Maya [70])
- Color set: red, blue, green, yellow (minimum 4 for Stroop paradigm)
- Binary response: two large word-buttons below target display
- Timer bar rendering showing remaining time
- Score: `correct - incorrect` (Type C)
- Per-trial data: `{ trialType (CC/CI/IC/II), correct, rt, stimulusOnset }`
- Stroop-specific validity data: median RT on incongruent trials, congruent-incongruent RT difference

**Acceptance criteria:**
- [ ] Target word displays in mismatched ink color
- [ ] Two response options display with their own ink colors
- [ ] CC/CI/IC/II conditions appear in roughly equal proportions (block-balanced)
- [ ] 90-second timer visible; task terminates on expiry
- [ ] Score = correct - incorrect, displayed after task
- [ ] RT captured at `performance.now()` on pointerdown
- [ ] Trial-level data includes trial type and RT
- [ ] Timer does NOT pause on tab visibility change (timed behavior)
- [ ] Same seed produces identical trial sequence

**Subagent prompt must include:**
- BREAKOUT-TASK-ENGINE.md Maya [66-70] (Double Trouble Stroop specification, CC/CI/IC/II, generation algorithm)
- BREAKOUT-TASK-ENGINE.md Maya [106] (block-balanced trial types)
- BREAKOUT-TASK-ENGINE.md Maya [4-5] (timed tasks don't pause on visibility change)
- BREAKOUT-SCORING.md (Double Trouble scoring: `correct - incorrect/2`, validity: max 26, RT checks)
- Phase 0 module APIs
- Dev and Maya roles

**Estimated complexity:** ~300 lines JS

---

### 1C: Rotations (Reasoning Domain)

**Task properties:** Timed (90s), adaptive, Reasoning domain, scoring Type B
**Proves:** Timed + adaptive engine, procedural grid stimulus generation, rotation/mirror validation, binary choice on complex visual stimuli

**What gets built:**
- `TaskRotations` object with standard interface
- Timed adaptive engine: 90s, difficulty scales grid size (3x3→4x4→5x5) and shape variety
- Grid generation with asymmetry guarantee: `generateAsymmetricGrid()` + `hasRotationalSymmetry()` check (from BREAKOUT-TASK-ENGINE.md Dev [53])
- Rotation: `rotateGrid90CW()` coordinate transform (from BREAKOUT-TASK-ENGINE.md Dev [57])
- Mirror: `mirrorGridHorizontal()` + optional rotation (from BREAKOUT-TASK-ENGINE.md Dev [57])
- Mirror validation: mirrored grid ≠ any rotation of original (from BREAKOUT-TASK-ENGINE.md Maya [54])
- Difficulty curve (from BREAKOUT-TASK-ENGINE.md Dev [55]):
  - Easy: 3x3, binary fill, 90° or 180° rotation only
  - Hard: 5x5, multi-shape cells, all rotation amounts, denser fill
- Two-panel side-by-side rendering (left: original, right: rotated or mirrored)
- Binary response: "Same" / "Different" buttons
- Score: `correct × level - incorrect × 1` (Type B, flat -1 penalty per BREAKOUT-TASK-ENGINE.md Maya [64])

**Acceptance criteria:**
- [ ] Two grids render side-by-side, clearly distinguishable
- [ ] "Same" trials show a valid rotation; "Different" trials show a mirror
- [ ] No degenerate grids (symmetric grids that look identical under rotation)
- [ ] No ambiguous mirror trials (mirror doesn't match any rotation)
- [ ] Difficulty adapts: correct → harder, incorrect → easier
- [ ] 90-second timer; task terminates on expiry
- [ ] Score increases with difficulty level on correct answers
- [ ] Grid complexity visually increases with difficulty

**Subagent prompt must include:**
- BREAKOUT-TASK-ENGINE.md Maya [52-56] (Rotations paradigm, grid generation, rotation vs mirror, difficulty scaling)
- BREAKOUT-TASK-ENGINE.md Dev [53-57] (asymmetric grid generation, rotation/mirror code, validation)
- BREAKOUT-TASK-ENGINE.md Maya [64] (Type B scoring: correct = +level, incorrect = -1 flat)
- Phase 0 timed adaptive engine API
- Dev and Maya roles

**Estimated complexity:** ~400 lines JS

---

### 1D: Digit Span (Verbal Domain)

**Task properties:** Untimed, adaptive (staircase), Verbal domain, scoring Type A
**Proves:** Number pad input mode, visual sequential digit presentation, verbal domain coverage

**What gets built:**
- `TaskDigitSpan` object with standard interface
- Config: `startLevel: 4`, `floor: 3` (from BREAKOUT-TASK-ENGINE.md Dev [19])
- Visual digit presentation: digits displayed sequentially (one per second) in center of screen, with inter-digit interval
- Number pad renderer: 0-9 buttons, plus backspace/submit, Canvas-drawn with hit regions
- Sequence generation: random digits (0-9, no consecutive repeats) using per-trial PRNG sub-seed
- Recall: player enters digits via number pad; display shows entered digits
- Evaluation: exact sequence match required
- `paradigmVariant: "visual_sequential"` metadata (not classical auditory, per ICEBREAKER.md Maya)
- Score: average of difficulty levels on correct trials (Type A, same staircase as Spatial Span)

**Acceptance criteria:**
- [ ] Digits display one at a time in center of Canvas
- [ ] Number pad renders with 44px+ touch targets
- [ ] Player can enter digit sequence; entered digits visible
- [ ] Correct sequence → staircase advances
- [ ] Incorrect → staircase retreats (floor 3)
- [ ] 3 consecutive floor failures → terminates
- [ ] Score = average of correct difficulty levels
- [ ] Paradigm variant noted in result metadata
- [ ] Tab visibility change pauses (untimed behavior)

**Subagent prompt must include:**
- ICEBREAKER.md Maya (visual sequential presentation, 0.7 correlation with auditory, paradigmVariant)
- BREAKOUT-TASK-ENGINE.md Maya [14] (number pad input mode)
- Staircase rules from Phase 0E
- Dev and Maya roles

**Estimated complexity:** ~250 lines JS

---

### 1E: Phase 1 Scoring Integration

**What gets built:**
- Wire all 4 tasks through the scoring pipeline:
  - Raw score calculation using Type A (Spatial Span, Digit Span), Type B (Rotations), Type C (Double Trouble)
  - Normative lookup for these 4 tasks from embedded JSON
  - Age-interpolated norms (linear interpolation between bin midpoints, from BREAKOUT-SCORING.md)
  - Bayesian regression-to-mean: `adjusted_z = r_tt × z_raw` (from BREAKOUT-SCORING.md)
  - Standard score: `100 + 15 × adjusted_z`
  - Percentile + SEM confidence band (±1 SEM, 68% level)
  - Classification: Below Average ≤87, Average 88-112, Above Average ≥113
- Validity detection for these 4 tasks:
  - Max score bounds check
  - Score ≤ 0 → "Task Not Completed"
  - Double Trouble specific: incongruent median RT < 450ms, Stroop effect < 50ms
- Embed normative data JSON for all 12 tasks (future-proofing — data from BREAKOUT-SCORING.md complete dataset)
- Store computed scores in DataLayer alongside raw results

**Acceptance criteria:**
- [ ] Raw score → standard score pipeline produces correct results for known test inputs
- [ ] Age interpolation eliminates cliff effects at bin boundaries
- [ ] Bayesian adjustment shrinks extreme scores toward 100
- [ ] Percentile and classification match expected values
- [ ] Validity flags trigger correctly (max score exceeded, zero score, Double Trouble RT)
- [ ] All computed scores stored in patient session data
- [ ] `roundTo(x, 4)` applied at z-score, adjustment, composite, and percentile steps
- [ ] Same inputs produce identical outputs across browsers

**Subagent prompt must include:**
- BREAKOUT-SCORING.md complete pipeline specification (Steps 1-7)
- BREAKOUT-SCORING.md normative JSON dataset (all 12 tasks, all cells)
- BREAKOUT-SCORING.md validity detection (max score bounds, RT checks, three validity states)
- BREAKOUT-SCORING.md deterministic reproducibility (rounding to 4 decimal places)
- Sam and Maya roles

**Estimated complexity:** ~800 lines JS (including embedded normative JSON ~400 lines)

---

### Phase 1 — Aggregate Acceptance

- [ ] All 4 tasks are playable start-to-finish in the browser
- [ ] Each task produces correct scores matching scoring formulas
- [ ] Scores flow through the full pipeline: raw → validity → norms → Bayesian → standard → percentile → classification
- [ ] Task orchestrator sequences tasks with inter-task transitions
- [ ] Results persist in DataLayer and export correctly to JSON
- [ ] One task per domain exercised: Memory (Spatial Span), Concentration (Double Trouble), Reasoning (Rotations), Verbal (Digit Span)
- [ ] All subsystems proven: staircase, timed, timed+adaptive, number pad input, Canvas rendering

**Total Phase 1 estimated lines:** ~2,050

---

## Phase 2: Scoring Engine + Normative Data (Full)

**Goal:** Complete the scoring pipeline for all 12 tasks: domain composites, RCI/meaningful change detection, and the Concentration domain (which has no task built yet but will have scoring infrastructure ready).

**Team:** Sam (lead), Maya (validation), Dev (integration)

**Dependencies:** Phase 1 complete (scoring pipeline proven for 4 tasks, normative JSON embedded)

### 2A: Domain Composite Calculation

**What gets built:**
- Hampshire et al. 3-factor domain composites: STM, Reasoning, Verbal (from BREAKOUT-SCORING.md)
- Factor loading threshold ≥ 0.40:
  - **STM:** Spatial Span (0.72), Digit Span (0.68), Token Search (0.58), Paired Associates (0.55)
  - **Reasoning:** Odd One Out (0.75), Spatial Planning (0.68), Rotations (0.55), Grammatical Reasoning (0.52), Number Ladder (0.48), Polygons (0.45)
  - **Verbal:** Double Trouble (0.65), Grammatical Reasoning (0.48)
- Composite formula: `Z_composite = Σ(loading × Z_adj) / Σ(loading)` → standard score `100 + 15 × Z_composite`
- Invalid tasks excluded from composites; minimum 2 valid tasks per domain required
- Hardcoded composite reliability estimates: STM 0.82, Reasoning 0.88, Verbal 0.62
- Verbal domain flagged as low-reliability in output
- Concentration domain: Feature Match + Double Trouble, equal weighting (no published factor loadings — from ICEBREAKER.md Maya)
- Overall composite: all valid tasks, equal weighting

**Acceptance criteria:**
- [ ] Domain composites computed correctly from adjusted z-scores
- [ ] Invalid tasks excluded; domain marked "insufficient data" if < 2 valid tasks
- [ ] Verbal composite reliability flag present in output
- [ ] Concentration composite uses equal weighting
- [ ] Composite standard scores are on the 100/15 scale

**Subagent prompt must include:**
- BREAKOUT-SCORING.md (factor loadings table, composite formula, Mosier reliability, Verbal domain discussion)
- ICEBREAKER.md (Concentration domain equal weighting)
- Sam and Maya roles

**Estimated complexity:** ~300 lines JS

---

### 2B: Reliable Change Index (RCI)

**What gets built:**
- Full RCI implementation operating on raw scores (not adjusted):
  - `SE_diff = σ × sqrt(2 × (1 - r_tt))` where σ is normative SD
  - Practice effect: `PE(n) = PE_max × min(log(n) / log(N_asymptote), 1.0)` (from BREAKOUT-SCORING.md)
  - Baseline comparison (vs attempt 1): `PE = PE(attempt_current)`
  - Asymmetric thresholds: `decline = PE - 1.28 × SE_diff`, `improve = PE + 1.645 × SE_diff`
  - Classification: Meaningful Decline / No Meaningful Change / Meaningful Improvement
- Practice effect parameters per task (from BREAKOUT-SCORING.md):
  - Feature Match: PE_max 1.3, N_asymptote 5
  - Spatial Planning: PE_max 2.5, N_asymptote 6 (largest)
  - Spatial Span: PE_max 0.5, N_asymptote 3 (smallest)
  - (all 12 tasks parameterized)
- v1 scope: baseline comparison only (consecutive comparison deferred)

**Acceptance criteria:**
- [ ] RCI correctly identifies meaningful decline at p < 0.10 one-tailed
- [ ] RCI correctly identifies meaningful improvement at p < 0.05 one-tailed
- [ ] Practice effects are asymmetric and diminish with attempt number
- [ ] Operates on raw scores, not Bayesian-adjusted scores
- [ ] PE plateaus at PE_max after N_asymptote attempts
- [ ] No RCI computed if only 1 session exists

**Subagent prompt must include:**
- BREAKOUT-SCORING.md (RCI specification, asymmetric z_crit, practice effect model, PE parameters per task)
- Sam and Maya roles

**Estimated complexity:** ~200 lines JS

---

### Phase 2 — Aggregate Acceptance

- [ ] Domain composites (STM, Reasoning, Verbal, Concentration) compute correctly
- [ ] RCI produces meaningful change classifications for multi-session patients
- [ ] Practice effects correctly shift thresholds for early vs late attempts
- [ ] Complete scoring pipeline: raw → validity → norms → Bayesian → standard → percentile → classification → domain composite → RCI
- [ ] All pipeline outputs stored in DataLayer

**Total Phase 2 estimated lines:** ~500

---

## Phase 3: Remaining Tasks (8 tasks)

**Goal:** Implement the remaining 8 cognitive tasks, completing the full 12-task battery. Each task slots into the proven architecture from Phase 1.

**Team:** Dev (lead implementation), Maya (scientific validation), Sam (per-task scoring wire-up)

**Dependencies:** Phase 0 + Phase 1 complete (architecture proven). Phase 2 can run in parallel — scoring integration happens after both complete.

### 3A: Memory Domain — Token Search, Number Ladder, Paired Associates

These three tasks share the staircase engine and complete the STM domain.

#### Token Search
**Task properties:** Untimed, adaptive (staircase + custom), Memory domain, scoring Type E

**What gets built:**
- `TaskTokenSearch` object with standard interface
- `createTokenSearchState(startBoxes)` wrapper around staircase
- Core mechanic: N boxes with N-1 tokens, 1 empty. Subject searches for tokens one at a time. After finding a token, ALL boxes close (visual reset). Error = revisiting a depleted box. (from BREAKOUT-TASK-ENGINE.md Maya [114-116])
- Box states: closed (unknown), opened briefly (token found or empty), then all reset to closed
- Empty box can be opened multiple times without penalty
- Score: average tokens found per problem (Type E)

**Acceptance criteria:**
- [ ] Boxes render as closed, open briefly on tap to reveal contents
- [ ] All boxes visually reset after each token find
- [ ] Revisiting a depleted box triggers error and ends the problem
- [ ] Opening the empty box is allowed without penalty
- [ ] Staircase adjusts: all tokens found → +1 boxes, error → -1 boxes
- [ ] Score = average tokens found per problem

**Estimated complexity:** ~300 lines JS

#### Number Ladder
**Task properties:** Untimed, adaptive (staircase), Memory domain, scoring Type A

**What gets built:**
- `TaskNumberLadder` object
- 5x5 grid, numbered squares at random positions, 2000ms simultaneous display, then hide
- Recall: tap positions in ascending numerical order (1, 2, 3, ...)
- Immediate termination on first incorrect tap (reveal correct position) — differs from Spatial Span's full-sequence evaluation (from BREAKOUT-TASK-ENGINE.md Maya [110])
- Score: mean items per correct problem (Type A variant)

**Acceptance criteria:**
- [ ] Numbers display simultaneously at random grid positions for 2000ms
- [ ] Numbers disappear; grid shows blank boxes
- [ ] Tap correct position → highlight confirmed, advance to next number
- [ ] Tap wrong position → reveal correct position, trial ends (incorrect)
- [ ] Staircase adjusts correctly

**Estimated complexity:** ~250 lines JS

#### Paired Associates
**Task properties:** Untimed, adaptive (staircase), Memory domain, scoring Type A

**What gets built:**
- `TaskPairedAssociates` object
- Study phase: N boxes open sequentially, each revealing a unique shape-color object (2000ms per reveal, 500ms gap)
- Test phase: object shown → subject taps the box where it was hidden. Test order randomized (different from study order).
- Object pool: 15+ distinct shape-color combinations (from BREAKOUT-TASK-ENGINE.md Dev [101])
- All-or-nothing trial scoring: all pairs correct = advance, any error = decrease (from BREAKOUT-TASK-ENGINE.md Maya [98])
- Detailed trial log records which pairs were correct/incorrect

**Acceptance criteria:**
- [ ] Boxes open one at a time during study phase with correct timing
- [ ] Test phase presents objects in random order (not study order)
- [ ] Subject taps box to assign object; visual feedback on tap
- [ ] All-or-nothing: one wrong placement = incorrect trial
- [ ] Objects are visually distinct (different shape AND color)
- [ ] Trial-level data records per-pair accuracy

**Estimated complexity:** ~350 lines JS

---

### 3B: Reasoning Domain — Polygons, Odd One Out, Spatial Planning

These three tasks use the timed adaptive engine and complete the Reasoning domain.

#### Polygons
**Task properties:** Timed (90s), adaptive, Reasoning domain, scoring Type B

**What gets built:**
- `TaskPolygons` object
- Reference panel: N semi-transparent overlapping irregular polygons (alpha ~0.4, different colors) (from BREAKOUT-TASK-ENGINE.md Maya [58-60])
- Target panel: single shape — either one of the overlapping shapes (same) or a distractor (different)
- Polygon generation: `generatePolygon(sides, cx, cy, avgRadius, irregularity, prng)` (from BREAKOUT-TASK-ENGINE.md Dev [59])
- Overlapping layout: `placeOverlappingShapes()` with controlled offset (from BREAKOUT-TASK-ENGINE.md Dev [61])
- Distractor: same side count but different vertices at easy; different side count at hard
- Target shown at SAME size and orientation as in composite — no transform (from BREAKOUT-TASK-ENGINE.md Maya [60])
- Difficulty: 2→5 overlapping shapes, increasing distractor similarity
- Binary response: "Same" / "Different"

**Acceptance criteria:**
- [ ] Overlapping polygons render with semi-transparency, clearly distinguishable
- [ ] "Same" target is visually identical to one component shape
- [ ] "Different" distractor is similar but distinct
- [ ] Difficulty scales by number of overlapping shapes and distractor similarity
- [ ] No transform on target shape (same size/orientation)

**Estimated complexity:** ~400 lines JS

#### Odd One Out
**Task properties:** Timed (180s), adaptive, Reasoning domain, scoring Type B (correct = +level, no penalty)

**What gets built:**
- `TaskOddOneOut` object
- 3x3 grid of items with 5 feature dimensions: shape, color, size, fill, orientation (from BREAKOUT-TASK-ENGINE.md Maya [48])
- Feature space config: 6 shapes, 6 colors, 3 sizes, 3 fills, 4 orientations
- Constructive generation algorithm (from BREAKOUT-TASK-ENGINE.md Maya [44-46]):
  - Level 1: one rule, one varying feature; all non-rule features constant
  - Level 2: one rule, multiple varying features; no-singleton constraint on non-rule dimensions
  - Level 3: multiple rules, more active dimensions
- Validation: `validateGrid()` — no alternative odd-one-out solutions (from BREAKOUT-TASK-ENGINE.md Dev [45])
- Non-rule feature distribution: `distributedValues()` guaranteeing no singletons (from BREAKOUT-TASK-ENGINE.md Dev [47])
- Shape rendering: parametric `drawShape(ctx, shape, x, y, size, color, fill, orientation)` including fill patterns for stripes
- Response: tap one of 9 grid cells
- Score: correct = +level, incorrect = no penalty (from BREAKOUT-SCORING.md)
- **Major challenge:** Procedural stimulus generation with validation is the most complex stimulus generator in the battery.

**Acceptance criteria:**
- [ ] All 5 feature dimensions render correctly (including striped fill, rotated shapes)
- [ ] Exactly one item is the odd one out, identifiable by exactly one rule
- [ ] No alternative solutions exist (validation passes)
- [ ] Difficulty visibly increases (more active features, subtler rules)
- [ ] Shapes remain legible at minimum grid cell size (~80px)
- [ ] Reject-and-regenerate loop is bounded and deterministic

**Estimated complexity:** ~500 lines JS (most complex task)

#### Spatial Planning
**Task properties:** Timed (180s), adaptive (difficulty = optimal move count), Reasoning domain, scoring Type D

**What gets built:**
- `TaskSpatialPlanning` object
- Tower of London: 3 pegs (heights 3, 2, 1), 3 numbered balls
- BFS solver: `buildOptimalMoveTable()` — compute optimal moves from goal state to all reachable states (from BREAKOUT-TASK-ENGINE.md Dev [37])
  - State space is small (~hundreds of valid states)
  - Run at init time, cache as lookup table
- Puzzle generation: pick random state where optimal_moves = target difficulty (2→7 moves)
- Goal state visible at all times (smaller reference image) (from BREAKOUT-TASK-ENGINE.md Maya [40])
- Interaction: tap top ball to pick up → tap peg to place (if room)
- Score: `efficiency = max(0, MAX_POINTS - (actual_moves - optimal_moves))`, summed across puzzles (Type D, MAX_POINTS default 3) (from BREAKOUT-TASK-ENGINE.md Maya [38])
- Capture `firstMoveLatency` per puzzle (from BREAKOUT-TASK-ENGINE.md Dev [41])
- Subject works through progressively harder puzzles in 180s

**Acceptance criteria:**
- [ ] BFS solver produces correct optimal move counts for all reachable states
- [ ] Puzzles at each difficulty level are solvable in the stated optimal moves
- [ ] Goal state is always visible during solving
- [ ] Only top ball on a peg can be moved; peg capacity enforced
- [ ] Score correctly penalizes suboptimal solutions
- [ ] First-move latency captured per puzzle
- [ ] Difficulty progresses 2-move → 3-move → ... → 6-7-move

**Estimated complexity:** ~450 lines JS (including BFS solver ~100 lines)

---

### 3C: Remaining Tasks — Feature Match, Grammatical Reasoning

#### Feature Match
**Task properties:** Timed (90s), adaptive, Concentration domain, scoring Type B

**What gets built:**
- `TaskFeatureMatch` object
- Two side-by-side grids of abstract shapes (from BREAKOUT-TASK-ENGINE.md Maya [104])
- "Same" trials: identical grids. "Different" trials: exactly one cell differs
- Difficulty scales grid size (2x2→5x5) and difference subtlety (shape swap at easy, rotation at hard) (from BREAKOUT-TASK-ENGINE.md Dev [103])
- Block-balanced 50/50 same/different in 10-trial blocks (from BREAKOUT-TASK-ENGINE.md Maya [104])
- Binary response: "SAME" / "DIFFERENT" — no spatial identification required (from BREAKOUT-TASK-ENGINE.md Maya [104])
- Score: `correct × level - incorrect × 1` (Type B)

**Acceptance criteria:**
- [ ] Two grids render side-by-side with clear separation
- [ ] "Same" grids are identical; "Different" grids differ in exactly one cell
- [ ] Difficulty progression visible (grid size increases, differences become subtler)
- [ ] 50/50 balance per 10-trial block
- [ ] Binary response only (not spot-the-difference)

**Estimated complexity:** ~300 lines JS

#### Grammatical Reasoning
**Task properties:** Timed (90s), non-adaptive (fixed difficulty), Verbal domain, scoring Type C

**What gets built:**
- `TaskGrammaticalReasoning` object
- Display: two shapes arranged vertically (circle and square)
- Statement: e.g., "Circle is not below square" — subject evaluates TRUE or FALSE
- 8 syntactic conditions: 2 (subject) × 2 (relation: above/below) × 2 (negation) (from BREAKOUT-TASK-ENGINE.md Maya [72-76])
- Pre-generate 100+ trials balanced across all 8 conditions
- Truth table validation per Dev [77]: exhaustive test of all 16 combinations
- Score: `correct - incorrect` (Type C)

**Acceptance criteria:**
- [ ] Two shapes render with clear spatial relationship
- [ ] Statement renders in readable font below shapes
- [ ] TRUE/FALSE buttons for response
- [ ] Truth computation is correct for all 16 combinations (unit-tested)
- [ ] 8 syntactic conditions balanced across trials
- [ ] Score = correct - incorrect

**Estimated complexity:** ~250 lines JS

---

### Phase 3 — Aggregate Acceptance

- [ ] All 12 cognitive tasks are playable start-to-finish
- [ ] Each task produces correct raw scores per its scoring type
- [ ] All tasks produce standardized result objects with trial-level data
- [ ] Task orchestrator can sequence any combination of tasks
- [ ] Scoring pipeline processes all 12 tasks through raw → standard → percentile → classification
- [ ] Domain composites compute with all available tasks
- [ ] Validity detection operational for all tasks (max score bounds + Double Trouble RT)

**Total Phase 3 estimated lines:** ~2,800

---

## Phase 4: Questionnaires

**Goal:** Implement all 12 questionnaire instruments with auto-scoring, clinical cutoffs, and 3 renderer types.

**Team:** Jordan (lead — instrument specs), Rae (UX), Dev (implementation), Sam (scoring validation)

**Dependencies:** Phase 0D (DataLayer for storing results). Can run in parallel with Phases 2-3.

### 4A: Questionnaire Engine + Renderers

**What gets built:**
- `QuestionnaireEngine` module with full implementation
- Three renderers (from BREAKOUT-REPORTING.md Exchange 26):
  1. **Likert Renderer:** configurable N-point scale with anchor text labels. Desktop: scrollable full instrument. Mobile: paginated 3-4 items per page. Horizontal buttons for ≤4 options, vertical radio for 5+ (from BREAKOUT-REPORTING.md Exchange 27).
  2. **Binary Renderer:** yes/no questions (for ORT and similar)
  3. **Custom Renderer:** per-item response structures (for IADL)
- Two administration modes (from BREAKOUT-REPORTING.md Exchange 29-30):
  - **Patient mode:** clean, large text, neutral completion message ("Questionnaire complete. Your responses have been recorded."), no scores displayed
  - **Clinician mode:** denser layout, running total visible, item-level detail accessible
- Always show anchor text labels, never bare numbers (from BREAKOUT-REPORTING.md Jordan Exchange 27)
- Auto-scoring on completion: total score, subscale scores, severity classification
- Results route to DataLayer; patient never sees scores/classifications
- 44px minimum touch targets, proper radio group semantics, ARIA labels

**Acceptance criteria:**
- [ ] Likert renderer handles 4-point, 5-point, and 7-point scales
- [ ] Binary renderer handles yes/no questions
- [ ] Custom renderer handles IADL's per-item structure
- [ ] Patient mode shows no scores; clinician mode shows running total
- [ ] Mobile pagination works (3-4 items per page with progress indicator)
- [ ] Auto-scoring produces correct total and subscale scores
- [ ] All items accessible via keyboard; screen reader compatible

**Subagent prompt must include:**
- BREAKOUT-REPORTING.md Exchange 25-30 (questionnaire UX: renderer types, modes, mobile pagination, anchor labels)
- Jordan and Rae roles from PERSONAS.md
- Phase 0 DataLayer API

**Estimated complexity:** ~600 lines JS + HTML/CSS

---

### 4B: All 12 Questionnaire Instruments

**What gets built:**
- Data objects for all 12 instruments, each containing:
  - Instrument name and description
  - Items array (text + response options + scoring values)
  - Subscale definitions (where applicable)
  - Scoring rules (total, subscales, conditional logic)
  - Cutoff thresholds per severity level
  - Interpretive text per range
- Instruments (from ICEBREAKER.md Jordan):
  1. **PHQ-9** — Depression. 4-point Likert, 0-27, cutoffs 5/10/15/20
  2. **GAD-7** — Anxiety. 4-point Likert, 0-21, cutoffs 5/10/15
  3. **PCL-5** — PTSD. 5-point severity, 0-80, cutoff 33, 4 cluster scores
  4. **AUDIT** — Alcohol use. Mixed response types, 0-40, cutoff 8
  5. **ASRS** — ADHD screening. 5-point frequency
  6. **SWAN** — ADHD rating. 7-point scale
  7. **VADRS** — ADHD clinician rating
  8. **ISI** — Insomnia. Likert
  9. **ESS** — Sleepiness. Likert
  10. **ORT** — Orientation. Binary (yes/no factual questions)
  11. **IQCODE-SR** — Informant cognitive decline. Likert
  12. **IADL** — Functional status. Custom per-item responses
- Licensing verification: all instruments must be free for non-commercial clinical use (from ICEBREAKER.md Maya)

**Acceptance criteria:**
- [ ] All 12 instruments render correctly with appropriate renderer type
- [ ] Auto-scoring matches published scoring rules for each instrument
- [ ] Cutoff classifications match published clinical cutoffs
- [ ] Subscale scores compute where applicable (PCL-5 clusters, etc.)
- [ ] No item text paraphrased or reordered (validated instruments, exact fidelity)
- [ ] Licensing status documented per instrument

**Subagent prompt must include:**
- ICEBREAKER.md (questionnaire overview, licensing concern, scoring complexity)
- BREAKOUT-REPORTING.md Exchange 21 (questionnaire score bars: per-instrument scale, severity zones)
- Jordan role (owns instrument specs), Sam role (owns scoring validation)
- Published instrument scoring manuals (reference as needed)

**Estimated complexity:** ~2,500 lines (data objects ~2,000 lines, integration ~500 lines)

---

### Phase 4 — Aggregate Acceptance

- [ ] All 12 questionnaires administerable in both patient and clinician modes
- [ ] Auto-scoring correct for all instruments
- [ ] Clinical cutoffs and severity classifications match published values
- [ ] Results stored in DataLayer per-session
- [ ] Mobile experience: paginated, 3-4 items per page, progress indicator

**Total Phase 4 estimated lines:** ~3,100

---

## Phase 5: Protocols + Clinical Workflow

**Goal:** Build the protocol system (pre-built + custom), patient management UI, and assessment administration flow.

**Team:** Jordan (lead — clinical workflow), Dev (implementation), Rae (UX)

**Dependencies:** Phase 1 (tasks), Phase 4 (questionnaires), Phase 0D (DataLayer)

### 5A: Protocol Definitions

**What gets built:**
- Protocol data structures (JSON objects per ICEBREAKER.md Dev):
  ```
  { name, description, tasks: [{taskId, order, required}],
    questionnaires: [{instrumentId, order, required}],
    estimatedTime, reportTemplate }
  ```
- Pre-built protocols (from ICEBREAKER.md Jordan):
  1. **Dementia Screener** — ~2 tasks + screening questionnaires, ~15 min
  2. **Dementia Assessment** — 6 tasks + 4 questionnaires, ~45 min
  3. **ADHD Assessment** — selected tasks + ADHD-specific questionnaires
  4. **Full Battery** — all 12 tasks + selected questionnaires, ~90 min
  5. **Custom** — clinician-defined combination
- Fixed task order for pre-built protocols (from BREAKOUT-REPORTING.md Jordan Exchange 33)
- Report notes if non-standard order used

### 5B: Protocol Selection + Administration Flow

**What gets built:**
- Protocol selection screen: cards layout (from BREAKOUT-REPORTING.md Exchange 31-32):
  - Card: title (18px bold), subtitle ("6 tasks + 4 questionnaires · ~45 min"), expandable detail
  - Custom card: dashed border with "+" icon
- Custom protocol builder (from BREAKOUT-REPORTING.md Exchange 32-33):
  - Left: checklist of available tasks and questionnaires (toggle switches on mobile)
  - Right: selected items in administration order
  - Desktop: drag-to-reorder. Mobile: up/down arrow buttons
  - "Suggest order" button (heuristic: alternate task types, intersperse questionnaires)
  - Save as named custom protocol for reuse
- Administration flow:
  1. Select/create patient
  2. Select protocol
  3. Choose administration method (patient self-administer vs clinician-administered)
  4. Execute tasks and questionnaires in protocol order
  5. Skip allowed but logged (shows in report)
  6. Session data saved to DataLayer on completion

### 5C: Patient Management UI

**What gets built:**
- Patient list: searchable table (name, ID, DOB, last assessment date)
- Add patient form: name (required), DOB (required), sex (required), handedness (optional), education (optional dropdown), notes (optional free text)
- DOB auto-calculates age for normative group lookup
- Import/export UI: "Save Session" (JSON download), "Load Session" (JSON file upload)
- Merge-on-import confirmation dialog: "Found 3 patients. 1 existing (2 new sessions). 2 new. Proceed?" (from BREAKOUT-REPORTING.md Exchange 36)

**Acceptance criteria (Phase 5 aggregate):**
- [ ] All 5 protocol cards render with correct descriptions and component lists
- [ ] Custom builder allows selecting any combination of tasks/questionnaires
- [ ] Drag-to-reorder works on desktop; arrow buttons work on mobile
- [ ] Administration flow: patient → protocol → method → execute → results
- [ ] Skipped components logged with "skipped" flag in report
- [ ] Patient CRUD works: create, view list, search, select
- [ ] JSON export/import round-trips correctly with merge-on-import
- [ ] Fixed task order enforced for pre-built protocols

**Subagent prompt must include:**
- BREAKOUT-REPORTING.md Exchange 31-37 (protocol cards, custom builder, patient management, merge-on-import)
- ICEBREAKER.md (protocol definitions, clinical workflow)
- Jordan and Rae roles

**Total Phase 5 estimated lines:** ~2,000

---

## Phase 6: Reporting + Visualization

**Goal:** Build the complete clinical report with all visualization components, using SVG for all charts. This is the primary clinical deliverable.

**Team:** Rae (lead — design/SVG), Dev (implementation), Jordan (clinical content), Sam (data plumbing)

**Dependencies:** Phase 2 (complete scoring pipeline), Phase 3 (all tasks), Phase 4 (questionnaires), Phase 5 (protocols)

### 6A: SVG Chart Component Library

**What gets built — 6 visualization types, all SVG:**

1. **Horizontal Bar Chart** (Summary page):
   - Score range 55-145 (3 SD each direction)
   - Below/Average/Above zone background fills
   - Axis labels at 70, 85, 100, 115, 130 (classification boundaries)
   - Threshold lines at 87 and 113
   - Score + percentile label per bar: `79 (8th %ile)`
   - Validity hatching (SVG pattern overlay) + footnote icon for flagged tasks
   - Tasks ranked lowest-to-highest (deficits first)

2. **Bell Curve** (Individual task pages):
   - Standard normal PDF as SVG `<path>`, 200-point Gaussian sampling (from BREAKOUT-REPORTING.md Exchange 12)
   - Shaded percentile region (SEM confidence band, semi-transparent teal fill)
   - Patient score marker: vertical line + dot on curve + standard score label
   - Classification label inline above score marker, color-coded
   - Dashed reference lines at 87 and 113
   - X-axis: standard scores. Secondary: percentile annotations at key points
   - `aria-label` and `<desc>` for screen reader accessibility
   - B&W fallback: hatching patterns for classification zones

3. **Trend Line** (Individual task pages):
   - Up to 7 data points, connected lines
   - Regression line at 4+ points only (from BREAKOUT-REPORTING.md Exchange 14)
   - Horizontal reference lines at 87 and 113
   - Meaningful change arrows: ↑ (green, improved), ↓ (red, declined), ↔ (gray, stable)
   - Arrow direction carries information (not just color) — dual encoding
   - Tooltip on screen: "Improved vs baseline (RCI = 2.3)". Footnote in print.
   - Segment coloring: green/red/gray between data points based on RCI

4. **Domain Grouped Bars** (replaces radar chart):
   - Tasks grouped by cognitive domain (STM, Reasoning, Verbal, Concentration)
   - Section headers with domain composite score
   - Domain composite as diamond marker overlay on same axis
   - Same visual language as Summary horizontal bars
   - Consistent 55-145 axis

5. **Questionnaire Score Bars**:
   - Per-instrument horizontal bar spanning 0 to instrument max score
   - Severity zone fills (e.g., PHQ-9: Minimal/Mild/Moderate/Moderately Severe/Severe)
   - Cutoff markers as vertical lines with labels
   - Patient score marker + severity label inline
   - Grouped by protocol

6. **Heatmap** (Longitudinal Overview, 3+ sessions only):
   - Rows: tasks. Columns: sessions (dates)
   - Diverging color scale: warm red (below 87) → neutral off-white (average) → cool teal (above 113)
   - Numeric scores inside cells on desktop
   - Texture patterns for accessibility (diagonal lines below avg, dots above avg)
   - `aria-label` per cell

**Acceptance criteria:**
- [ ] All 6 chart types render as SVG (not Canvas)
- [ ] Charts scale cleanly at any DPI (vector)
- [ ] Every chart has `aria-label` and/or `<desc>` with programmatic text description
- [ ] Dual encoding: no information by color alone
- [ ] B&W print: hatching/pattern fallbacks for all classification indicators
- [ ] Bell curve visually smooth (200-point path)
- [ ] Trend line regression appears only at 4+ data points
- [ ] Heatmap only renders with 3+ sessions

**Subagent prompt must include:**
- BREAKOUT-REPORTING.md Exchange 4-24 (all 6+1 viz specs, radar→grouped bars decision, heatmap color scale)
- BREAKOUT-REPORTING.md Exchange 45-46 (accessibility: `aria-label`, `<desc>`, dual encoding)
- BREAKOUT-REPORTING.md Exchange 12 (200-point Gaussian for bell curve)
- Rae's role from PERSONAS.md

**Estimated complexity:** ~2,000 lines (SVG generation JS)

---

### 6B: Report Layout + Summary Page

**What gets built:**
- Report as a DOM subtree (screen view = print target, per ICEBREAKER.md Rae)
- **Summary Page layout** (from BREAKOUT-REPORTING.md Exchange 2-5):
  1. Patient demographics header (compact bar: name, DOB, age, sex, assessment date)
  2. Validity banner: green if all valid, amber/red alert box listing flagged tasks with reasons
  3. Horizontal bar chart: all administered tasks, ranked lowest→highest
  4. Domain grouped bars section
  5. Overall composite score
- Navigation for multi-page report (task pages, questionnaire pages, protocol summary)

**Acceptance criteria:**
- [ ] Summary page answers "Is this patient impaired? Where?" in under 30 seconds
- [ ] Validity banner appears BEFORE scores (from BREAKOUT-REPORTING.md Jordan Exchange 2)
- [ ] Tasks ranked lowest-first (deficits draw the eye)
- [ ] Protocol drives content — only administered tasks shown
- [ ] Clinician-readable: hierarchy obvious, scores contextualized, narrative implicit

**Estimated complexity:** ~400 lines

---

### 6C: Individual Task Pages

**What gets built:**
- Per-task report page (from BREAKOUT-REPORTING.md Exchange 7):
  - **Top strip (10%):** Task name + one-line description
  - **Left column, upper (40%):** Bell curve with shaded percentile range
  - **Right column, upper (40%):** Classification box + everyday activity examples
  - **Bottom half (50%):** Trend chart spanning full width, with meaningful change arrows
- Everyday activity examples: JSON lookup by task × classification × age bracket (18-39, 40-64, 65+) (from BREAKOUT-REPORTING.md Exchange 8-10)
  - 12 tasks × 3 classifications × 3 age brackets = ~108 entries, 2-3 examples each
  - Content authored by Jordan + Maya
- Each task page fits on one printed page (`page-break-before: always`)

**Acceptance criteria:**
- [ ] 2-column upper layout renders correctly (bell curve left, classification right)
- [ ] Full-width trend chart below
- [ ] Everyday examples are age-appropriate and clinically relevant
- [ ] Each task page fits one printed page
- [ ] Score + percentile + classification + examples all visible together
- [ ] Visual-first: bell curve gives gestalt before reading numbers

**Estimated complexity:** ~600 lines (including everyday examples JSON ~300 lines)

---

### 6D: Questionnaire Results + Protocol Summaries

**What gets built:**
- Questionnaire results section: instrument score bars grouped by protocol
- Protocol-specific summaries (from BREAKOUT-REPORTING.md Exchange 41-42):
  - **Dementia Assessment:** DSM-5 classification panel
    - Bold heading: "DSM-5 Classification"
    - Classification text: "Major Neurocognitive Disorder" / "Mild" / "None detected"
    - Supporting statement: which domains impaired, degree, functional status (IADL)
    - Non-collapsible clinical caveat in styled callout (light yellow, border, icon)
  - **ADHD Assessment:** 14-marker breakdown table
    - 14 rows: marker name, met/not met/partially met
    - Summary count: "9 of 14 markers present"
    - Overall classification
    - Same caveat callout
- Classification algorithms: rules specified by Jordan, thresholds from Sam

**Acceptance criteria:**
- [ ] Questionnaire bars render with correct per-instrument scales and cutoffs
- [ ] Dementia summary produces correct DSM-5 classification from task + questionnaire scores
- [ ] ADHD summary produces 14-marker breakdown
- [ ] Clinical caveat is always visible, non-collapsible, in styled callout
- [ ] "This classification is algorithmically derived and should be confirmed by clinical judgment"

**Subagent prompt must include:**
- BREAKOUT-REPORTING.md Exchange 21-22 (questionnaire bars), Exchange 41-43 (protocol summaries, DSM-5, ADHD, caveat)
- Jordan and Sam roles (clinical rules + statistical thresholds)

**Estimated complexity:** ~800 lines

---

### 6E: Print Stylesheet

**What gets built:**
- `@media print` CSS as first-class deliverable (from BREAKOUT-REPORTING.md Exchange 40-41):
  - Strip navigation chrome
  - Force white backgrounds
  - `page-break-before: always` on each task section and questionnaire section
  - No element with `break-inside: avoid` larger than a single page
  - Running headers: patient name + assessment date (CSS `@page` where supported, fallback HTML header)
  - B&W safe: all classifications readable in grayscale (hatching patterns)
  - Proper margins for clinical filing
  - Tooltips replaced by footnotes
  - Validity hover text becomes footnote references
- Target: Chrome and Safari as primary browsers for "Save as PDF"
- `window.print()` as the PDF export mechanism (zero-dependency)

**Acceptance criteria:**
- [ ] Print preview shows clean multi-page report with no browser chrome
- [ ] Each task section starts on a new page
- [ ] No chart or visualization cut off by page break
- [ ] B&W print: all classifications distinguishable without color
- [ ] Running headers on each page
- [ ] "Save as PDF" from Chrome produces clinical-quality document

**Estimated complexity:** ~400 lines CSS

---

### Phase 6 — Aggregate Acceptance

- [ ] Complete clinical report generates from patient assessment data
- [ ] Summary page, individual task pages, questionnaire results, protocol summary all render
- [ ] All 6 visualization types working as SVG
- [ ] Print produces a clean multi-page PDF via browser dialog
- [ ] Report feels clinician-authored: clinical terminology, whitespace, visual hierarchy
- [ ] Accessible: screen reader traversable, dual-encoded, contrast compliant
- [ ] Responsive: full report at 1024px+, simplified summary card below 768px

**Total Phase 6 estimated lines:** ~4,200

---

## Phase 7: Integration + Polish

**Goal:** End-to-end workflow testing, cross-phase integration, responsive design pass, accessibility audit, and final verification.

**Team:** All five — full architecture review formation

**Dependencies:** All prior phases complete

### 7A: End-to-End Workflow Testing

**What gets tested:**
- Complete clinical workflow: create patient → select protocol → administer tasks → administer questionnaires → generate report → export JSON → import on fresh instance → verify data integrity
- Every protocol: Dementia Screener, Dementia Assessment, ADHD Assessment, Full Battery, Custom
- Multi-session scenario: same patient, 3 assessments, verify trend charts and RCI arrows
- Edge cases:
  - Patient exits task mid-trial (abandoned flag, partial data preserved)
  - Tab visibility change during timed vs untimed task
  - All tasks flagged invalid (domain composites show "insufficient data")
  - Browser refresh during assessment (LocalStorage recovery)

### 7B: Cross-Phase Integration Verification

**What gets verified:**
- Scoring pipeline processes all 12 tasks correctly end-to-end
- Domain composites include/exclude tasks correctly based on validity
- RCI computes correctly across multiple sessions with practice effects
- Protocol summaries (DSM-5, ADHD markers) produce correct classifications from real score combinations
- Questionnaire scores feed correctly into protocol-specific logic
- Report visualizations render correctly with real (not synthetic test) data

### 7C: Responsive Design Pass

**What gets built/verified:**
- Admin interface functional at 320px (from BREAKOUT-REPORTING.md Exchange 38)
- Task execution: minimum viable viewport per task (coordinate with Maya for per-task minimum)
- Reports: full layout at 1024px+, simplified summary card below 768px (from BREAKOUT-REPORTING.md Exchange 38-39)
- Mobile summary card: score list + classifications + trend arrows, no bell curves/heatmaps
- "View Full Report" button expands to complete layout or prompts landscape rotation

### 7D: Accessibility Audit

**What gets verified:**
- Admin interface: WCAG 2.1 AA (from BREAKOUT-REPORTING.md Exchange 45)
  - All interactive elements have visible focus indicators
  - 4.5:1 contrast ratio for normal text, 3:1 for large text
  - Full keyboard navigation
  - Screen reader support for all admin functions
- Reports: all SVG charts have `aria-label` + `<desc>` with programmatic text descriptions
- Questionnaires: proper radio group semantics, labeled options, live region for pagination
- Dual encoding verified everywhere (color + pattern/text/direction)

### 7E: Final JSON Export/Import Verification

**What gets verified:**
- Complete assessment data round-trips: export → import → export produces identical JSON
- Exported JSON contains: patient demographics, all assessment results, all raw trial data, all computed scores, all questionnaire responses, metadata (seeds, timestamps, versions)
- Import handles: new patients, existing patients (merge sessions), malformed JSON (graceful error)
- Normative data version (`1.0-synthetic`) embedded in export for provenance

### 7F: Content Review

**What gets verified:**
- Everyday activity examples: clinically appropriate per task × classification × age bracket (Jordan reviews)
- Questionnaire item text: exact fidelity to published instruments (Jordan verifies)
- Classification labels: clinical terminology ("Below Average" not "Low Score") per BREAKOUT-REPORTING.md Exchange 51
- Report disclaimer: synthetic normative data caveat present per BREAKOUT-SCORING.md
  - "Normative comparisons use synthetic data modeled on published cognitive aging research (Hampshire et al., 2012). Scores are approximate and should not be used as sole basis for clinical diagnosis."

---

### Phase 7 — Aggregate Acceptance

- [ ] Full clinical workflow runs without errors for all 5 protocols
- [ ] Multi-session patient shows correct trend charts and RCI classifications
- [ ] All 12 tasks produce scores that flow correctly through the complete pipeline
- [ ] Domain composites, RCI, and protocol summaries all verified
- [ ] Responsive: works at 320px (admin), 768px (simplified reports), 1024px+ (full reports)
- [ ] Accessible: keyboard navigable, screen reader traversable, contrast compliant
- [ ] JSON round-trip verified
- [ ] Clinical content reviewed and approved
- [ ] File opens and runs completely offline — no network requests
- [ ] Single HTML file, no external dependencies

**Total Phase 7 estimated lines:** ~500 (fixes, polish, responsive CSS)

---

## Execution Summary

| Phase | What | Lead | Parallel? | Est. Lines | Key Risk |
|-------|------|------|-----------|------------|----------|
| **0** | Foundation | Dev | — | ~2,800 | Module boundaries wrong → cascading refactors |
| **1** | 4 Reference Tasks | Dev + Maya | — | ~2,050 | Architecture doesn't generalize beyond ref tasks |
| **2** | Scoring Engine | Sam | ∥ with Phase 3 | ~500 | Composite math errors → invalid clinical outputs |
| **3** | 8 Remaining Tasks | Dev + Maya | ∥ with Phase 2 | ~2,800 | Odd One Out stimulus generation complexity |
| **4** | Questionnaires | Jordan + Rae | ∥ with Phases 2-3 | ~3,100 | Item fidelity / licensing issues |
| **5** | Protocols + Workflow | Jordan + Dev | After 1, 4 | ~2,000 | Workflow feels like tech demo, not clinical tool |
| **6** | Reporting + Viz | Rae + Dev | After 2, 3, 4, 5 | ~4,200 | SVG complexity, print layout edge cases |
| **7** | Integration + Polish | All | After all | ~500 | Cross-phase integration bugs |
| | | | **Total** | **~18,000** | |

**Parallelism map:**
```
Phase 0 ──→ Phase 1 ──→ Phase 2 ──┐
                    │               ├──→ Phase 6 ──→ Phase 7
                    ├──→ Phase 3 ──┘
                    │
                    ├──→ Phase 4 ──→ Phase 5 ──┘
```

Phases 2, 3, and 4 can execute as parallel swarms once Phase 1 completes. Phase 6 requires all upstream phases. Phase 7 is the final sequential integration pass.

---

## Open Questions → BLOCKERS.md

Items that need resolution before or during implementation:

1. **Number Ladder presentation duration** — fixed 2000ms or adaptive (shorter at higher difficulty)? Needs reference verification. (BREAKOUT-TASK-ENGINE.md outstanding items)
2. **Feature Match score range calibration** — Type B scoring with level weighting should produce range ~6-289 per reference. Need to derive exact formula or accept our own scale. (BREAKOUT-TASK-ENGINE.md outstanding items)
3. **Rotations/Polygons penalty magnitude** — confirmed flat -1 per incorrect in breakout, but Maya flagged possible calibration needed. (BREAKOUT-TASK-ENGINE.md outstanding items)
4. **Spatial Planning MAX_POINTS** — default 3, configurable. Verify against reference. (BREAKOUT-TASK-ENGINE.md Maya [38])
5. **Digit Span start level and floor** — assumed 4/3 from staircase defaults. Verify. (BREAKOUT-TASK-ENGINE.md outstanding items)
6. **Questionnaire licensing audit** — Jordan to verify all 12 instruments are free for non-commercial clinical use. (ICEBREAKER.md Maya)
7. **Everyday activity examples content** — Jordan + Maya to author ~108 entries. Blocks Phase 6C. (BREAKOUT-REPORTING.md Exchange 9-10)
8. **DSM-5 classification algorithm** — Jordan to specify exact rules mapping task scores + questionnaire results to NCD classifications. Blocks Phase 6D. (BREAKOUT-REPORTING.md Exchange 41-42)
9. **ADHD 14-marker specification** — Jordan + Sam to define markers and statistical thresholds. Blocks Phase 6D. (BREAKOUT-REPORTING.md Exchange 41-42)
10. **Consecutive comparison RCI** — deferred from v1. Confirm this is acceptable or add to Phase 2B scope. (BREAKOUT-SCORING.md)
11. **RT-based validity for non-Double-Trouble timed tasks** — deferred from v1. Per-task RT floors specified but implementation deferred. Confirm acceptable. (BREAKOUT-SCORING.md)
12. **Odd One Out minimum cell size** — needs visual testing at max difficulty. Shapes must be legible at ~80px cells. (BREAKOUT-TASK-ENGINE.md Dev [51])

---

## Subagent Operating Protocol

Per AGENTS.md:

1. Every subagent prompt **must include**: relevant team members by name and role, relevant AGENTS.md directives, relevant breakout decisions.
2. Subagents **write code directly** into `cognitive-assessment.html` — they are not advisory.
3. On uncertainty: log to BLOCKERS.md and pause. Orchestrator prompts user before continuing.
4. Subagents reference breakout files for decisions already made. Do not re-litigate settled decisions.
5. Parallel swarms preferred when work is independent. Sequential only for true data dependencies.
6. Each subagent reports at completion: what was built, what was deferred, blockers logged.
7. **Single HTML file until unsustainable.** No premature splitting.
8. **Task fidelity is everything.** 100% or better vs Creyos.
9. **We solve problems by figuring them out, not cutting around them.**
