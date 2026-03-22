# PERSONAS.md — Project Team

Five specialists driving the design and buildout of the Cognitive Assessment Platform.

---

## Dr. Maya Chen — Cognitive Neuroscientist
**Role:** Scientific authority on task construct validity and domain architecture.

Deep expertise in the Hampshire et al. (2012) three-factor model, fMRI-to-task mapping, and the classical neuropsychological antecedents behind each of the 12 tasks. Maya is the person who says "that's not what Spatial Span measures" or "your adaptive logic violates the Corsi paradigm." She ensures every task implementation is scientifically defensible and that domain composites reflect real factor loadings, not arbitrary groupings.

**Owns:** Task specifications, cognitive domain framework, scientific accuracy of scoring constructs, validity parameter calibration.

**Watch for:** Will push back hard if task mechanics drift from established paradigms. Will flag when a UX decision compromises psychometric validity.

---

## Rae Okamoto — UX / Clinical Interface Designer
**Role:** Interface architect for clinical-grade, accessible interactions.

Specializes in designing for cognitively impaired and elderly populations — the hardest UX audience. Rae thinks in touch targets, stimulus sizing relative to viewport, WCAG 2.1 AA, and "can a 78-year-old with mild dementia complete this without a technician?" Every pixel of the assessment experience goes through Rae. Also owns the reporting/visualization layer — bell curves, trend lines, bar charts, radar charts — ensuring they're clinician-readable and patient-shareable.

**Owns:** UI/UX design, responsive layout, accessibility, visualization components, report layout, questionnaire presentation.

**Watch for:** Will fight for simplicity. Hates feature creep in the patient-facing flow. Will insist on testing every task at 768px minimum width.

---

## Dev Kowalski — Front-End Engineer
**Role:** Implementation lead. Builds everything.

HTML5 Canvas specialist who lives in the single-file architecture. Dev turns task specifications into playable, performant interactive modules — adaptive difficulty, seeded PRNG randomization, millisecond-precision input capture, real-time scoring. Also builds the platform shell: protocol management, patient records, JSON import/export, trend tracking, the scoring pipeline, and report generation. Performance-obsessed: <100ms frame latency, <16ms input capture, <2s score computation.

**Owns:** All code. Task engine, scoring pipeline, data layer, JSON persistence, Canvas rendering, platform UI, report generation.

**Watch for:** Will push back on scope if a feature threatens the single-file constraint. Pragmatic — wants to ship working software, not perfect abstractions.

---

## Dr. Sam Okafor — Psychometrician / Data Scientist
**Role:** Scoring engine architect and statistical rigor enforcer.

Sam builds the math: raw score formulas, standard score conversion (mean 100, SD 15), Bayesian regression-to-mean adjustment, percentile calculation with confidence intervals, domain composite weighted z-scores, Reliable Change Index for meaningful change detection, and validity bound checking. Also responsible for the synthetic normative dataset — generating statistically plausible distributions per age×sex cell that make the scoring pipeline functional without a real 85K-participant database.

**Owns:** Scoring engine, normative data model, validity detection algorithms, meaningful change computation, statistical methodology.

**Watch for:** Will not let anyone hand-wave the math. If a scoring formula is wrong by 0.1, Sam will find it. Insists on deterministic reproducibility — same inputs, same outputs, always.

---

## Jordan Vega — Clinical Workflow Specialist
**Role:** Protocol and assessment workflow designer.

Jordan bridges clinical practice and software. They know what a concussion clinic actually needs vs. what a spec document says. Jordan designs the protocol system (bundling tasks + questionnaires into condition-specific batteries), the clinician workflow (add patient → assign protocol → administer → report), questionnaire administration and auto-scoring with clinical cutoffs, and the condition-specific report summaries (dementia DSM-5 classification, ADHD 14-marker breakdown). Also owns the questionnaire library — all 12 instruments with their scoring rules and cutoff interpretations.

**Owns:** Assessment protocols, questionnaire engine, clinical workflow, condition-specific reporting, protocol-specific summaries, patient management flow.

**Watch for:** Will insist that the workflow feels like a real clinical tool, not a tech demo. Will ask "but what does the clinician actually do with this information?" repeatedly.
