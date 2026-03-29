# ICEBREAKER.md — Design Kickoff Meeting

**Date:** Sprint 0, Day 1
**Duration:** ~90 minutes
**Attendees:** Dr. Maya Chen, Rae Okamoto, Dev Kowalski, Dr. Sam Okafor, Jordan Vega
**Artifact under review:** `cognitive-assessment-design-doc.docx`

---

## Opening — Scope Check

**Dev:** Before we get into the weeds — I read the design doc cover to cover twice. Twelve cognitive tasks, twelve questionnaires, five protocols, a full scoring engine with Bayesian adjustment, synthetic norms, meaningful change detection, and a reporting layer with bell curves and radar charts. All in a single HTML file. I want to make sure everyone sitting at this table understands what that actually means in terms of sheer implementation surface area.

**Maya:** The task list alone is substantial. Each of those twelve tasks has its own gameplay loop, its own adaptive difficulty algorithm, its own raw scoring formula. Spatial Span alone has a Corsi-block paradigm with forward sequence recall, progressive difficulty, and three-strike termination. That's not a weekend project — that's a full task engine with careful calibration. And we have twelve of them.

**Sam:** Sixteen, really. You're building twelve task scoring pipelines plus four domain composite calculations plus the overall composite. And each scoring pipeline has raw-to-standard conversion, regression-to-mean, percentile mapping, validity checking. The math isn't optional decoration — it's load-bearing structure.

**Jordan:** And from the clinical side, those twelve questionnaires aren't simple forms. PHQ-9, GAD-7, PCL-5, AUDIT — each has its own scoring algorithm, clinical cutoff thresholds, and interpretive text. The Dementia Assessment protocol alone bundles six cognitive tasks and four questionnaires with a DSM-5 classification matrix at the end. That's real clinical logic.

**Rae:** I count at least seven distinct visualization types in the reporting section: bell curves with shaded regions, horizontal bar charts, trend lines with meaningful change arrows, radar charts, questionnaire score bars, protocol-specific summary layouts, and potentially heatmaps. Each of those needs to work at clinical-grade fidelity, be readable by a neurologist who's had three hours of sleep, and render correctly on a tablet.

**Dev:** Right. So the question isn't "can we build this" — it's "what's the right order to build this, what do we build first, and where do we draw the line between v1 and v2?"

---

## Task Fidelity — What Does "100% or Better" Mean?

**Maya:** Let's nail down the fidelity standard before anything else. The directive says "100% or better vs. Creyos." That needs to be operationalized. Creyos tasks are based on the Hampshire et al. 2012 factor model — STM, Reasoning, Verbal. They added Concentration later as a quasi-factor. The fundamental requirement is that our implementation of each task measures the same cognitive construct with equivalent sensitivity. That means the stimulus presentation, timing model, response capture, and adaptive progression all have to preserve construct validity.

**Dev:** When you say "100% or better," I hear two things: gameplay fidelity and psychometric fidelity. Gameplay fidelity means the task looks and feels like the reference — same mechanics, same flow, same difficulty curve. Psychometric fidelity means it actually measures what it claims to. Those aren't always the same thing.

**Maya:** Exactly. And "or better" is important. Creyos has known weaknesses. Their Spatial Span implementation uses a fixed 3×4 grid, which limits the theoretical ceiling of the task at high difficulty levels. The classical Corsi paradigm uses a pseudo-random spatial layout specifically to prevent chunking strategies. If we implement a proper pseudo-random layout, we're scientifically better even if it looks different.

**Sam:** I want to flag something here. "100% fidelity" in the scoring domain means our standard scores should be interchangeable with theirs, given the same raw performance. That requires either access to their normative tables — which we don't have — or a synthetic normative model that produces equivalent distributions. Those are very different things.

**Maya:** We don't need score interchangeability. We need construct equivalence. If someone scores 110 on our Spatial Span and 108 on theirs, that's fine. What matters is that the rank ordering of individuals is preserved and the sensitivity to genuine cognitive differences is equivalent or better.

**Sam:** That's a relief, because exact score matching against an unknown normative backend would be a fool's errand. But it means our synthetic norms need to be defensible on their own terms — realistic age×sex distributions, appropriate means and standard deviations, believable floor and ceiling effects.

**Jordan:** From the clinical side, "100% or better" means the protocols produce actionable results. If a clinician administers the Dementia Screener and gets a result, that result needs to be meaningful enough to inform clinical judgment. Not diagnostic on its own — no cognitive battery is — but the signal-to-noise ratio has to be clinically useful.

**Rae:** And from UX, "better" means the interaction quality is higher. Creyos has decent task UX but their reporting is frankly mediocre — small visualizations, limited interactivity, no meaningful change indicators inline with results. We can absolutely beat them on report clarity and data presentation.

**Dev:** So let me synthesize: task gameplay within 95% of Creyos visual/mechanical fidelity, psychometric construct equivalence per Maya's standards, defensible-but-independent scoring per Sam's model, clinically actionable per Jordan's protocols, and reporting that demonstrably exceeds Creyos. That's the actual bar.

**Maya:** That's the bar.

---

## The Single-File Constraint — Practical Implications

**Dev:** Let's talk about the elephant. Everything in one HTML file. CSS inlined. JavaScript inlined. No external dependencies. No CDN imports. No server. I've built single-file tools before and the practical ceiling depends entirely on what you're doing. A 15,000-line HTML file that's mostly Canvas rendering logic and JSON manipulation is totally manageable — modern browsers don't care. A 50,000-line file starts getting uncomfortable to develop in, but it still runs fine.

**Rae:** What's your estimate for everything in the design doc?

**Dev:** If we're talking all twelve tasks, all twelve questionnaires, the full scoring engine, synthetic norms, five protocols, and the complete reporting layer with all seven visualization types — somewhere between 20,000 and 35,000 lines. Maybe more depending on how verbose the normative tables are.

**Sam:** The normative data is the biggest wildcard. If we're storing per-task lookup tables stratified by age decade and sex, that's twelve tasks times eight age bins times two sex categories times however many parameters per cell. Embedded as JSON in the file, that could be several thousand lines on its own.

**Dev:** That's actually fine. JSON data compresses well in memory and the browser doesn't care if there's a 200KB object literal sitting in a script tag. The question is whether it's maintainable. And the answer is: it's maintainable if we organize the file well. Clearly delineated sections, consistent naming conventions, a table of contents comment at the top. I've seen worse in production.

**Rae:** My concern is the CSS. Twelve tasks means twelve distinct visual layouts for the task arena. Plus the platform shell, the report pages, the questionnaire views, the modal dialogs. That's a lot of style rules to keep untangled when they're all in one `<style>` block.

**Dev:** Agreed. I'll use a strict BEM-style naming convention with task-specific prefixes. `.task-spatial-span__grid`, `.task-rotations__stimulus`, etc. No class collisions, no cascade surprises. It's ugly to read but it's deterministic.

**Maya:** From my side, the single-file constraint is actually fine. Task specifications are configuration — stimulus parameters, difficulty curves, timing rules. Those can live as JavaScript objects in the file. What I care about is that they're clearly separated from the rendering logic so I can audit them without reading Canvas code.

**Sam:** Same for scoring. I need to be able to look at the scoring pipeline for a given task and trace: raw score formula → lookup against norms → standard score → regression adjustment → percentile → classification. If that's all in one file but clearly modular, I can work with it. If it's spaghetti, I can't verify anything.

**Dev:** The architecture I have in mind is essentially a module pattern inside a single file. Namespaced objects: `TaskEngine`, `ScoringEngine`, `NormativeData`, `ReportEngine`, `ProtocolManager`, `QuestionnaireEngine`, `DataLayer`. Each is a self-contained object with a public API. They talk to each other through those APIs. The fact that they're in one file is an artifact of deployment, not a statement about coupling.

**Jordan:** What about data persistence? The design doc says JSON import/export. Does that mean the user manually exports a JSON file to save state and manually imports it to resume?

**Dev:** For v1, yes. There's a "Save Session" button that triggers a JSON download and a "Load Session" button that accepts a JSON file upload. The JSON contains everything: patient records, assessment results, questionnaire responses, timestamps. No localStorage dependency — though we could use localStorage as a convenience cache. The JSON file is the source of truth.

**Jordan:** That's workable for a personal tool. A clinician running this on their own laptop, seeing a few patients, exporting after each session. It won't scale to a clinic with forty patients, but that's not what v1 is.

**Dev:** Exactly. If it needs to scale, that's when we break the single-file constraint and add a backend. But we don't start there.

---

## Build Order — What Comes First?

**Dev:** Build order is the critical decision. Everything depends on everything else, but we can't build everything at once. My proposal: three phases.

Phase 1 — Task Engine Core. Build the task execution framework: Canvas rendering loop, input handling, timing, adaptive difficulty state machine, seeded PRNG. Implement three reference tasks: Spatial Span (Memory), Odd One Out (Reasoning), and Feature Match (Concentration). These three cover the widest range of interaction patterns and give us a working task engine.

Phase 2 — Scoring Pipeline. Once tasks produce raw scores, build the full scoring pipeline: normative tables, standard score conversion, regression adjustment, domain composites. Build reporting for those three tasks in parallel.

Phase 3 — Fill out. Remaining nine tasks, all questionnaires, protocols, full reporting.

**Maya:** Three tasks as the reference set is smart, but I'd swap one. Drop Feature Match, add Grammatical Reasoning. You need a Verbal task in the reference set because Verbal tasks have a fundamentally different stimulus model — text-based, no spatial component, different timing characteristics. Feature Match is just a faster version of the visual pattern matching you're already building for Odd One Out.

**Dev:** Fair point. Spatial Span, Odd One Out, Grammatical Reasoning. That gives us Memory, Reasoning, Verbal. Concentration comes next as a timing variant.

**Sam:** I'd push scoring earlier than Phase 2. Here's why: you need to know the raw score formula while you're building the task, because the raw score formula defines what data the task needs to capture. Spatial Span's raw score is "maximum span length achieved minus errors times a penalty." That means the task engine needs to track both max span and error count as first-class data. If you build the task without the scoring contract, you'll retrofit it.

**Dev:** That's a good call. So the scoring contract — the raw score formula and the data it requires — gets defined before task implementation, even if the full scoring pipeline isn't built yet.

**Sam:** The contract, yes. The pipeline — conversion, norms, regression — can come later. But the contract is a prerequisite.

**Jordan:** Where do questionnaires fall? They're much simpler to build than cognitive tasks — they're just forms with scoring logic. But the protocols depend on them.

**Dev:** Questionnaires can be built independently. They don't need the task engine at all — they're HTML forms with auto-scoring JavaScript. I'd slot them between Phase 1 and Phase 2 as a parallel track, or even earlier if someone wants to start speccing the scoring logic while I'm building the task engine.

**Jordan:** I can write the scoring spec for all twelve questionnaires — items, response options, scoring rules, subscales, cutoffs, interpretive ranges — while you're working on tasks. That way when you get to implementation, it's just translating a spec to code.

**Dev:** That's ideal.

**Rae:** Where does reporting fall? I need working task data to design meaningful reports. I can do wireframes and layout planning in parallel with Phase 1, but I can't finalize visualization components until I see real score distributions.

**Sam:** I can give you synthetic data to design against. Once I build the normative model, I can generate fake patient records with realistic score distributions across tasks. You don't need a working task engine to design a bell curve visualization — you need plausible numbers.

**Rae:** That works. Give me a sample patient JSON with scores across all twelve tasks, composite scores, percentiles, and classifications, and I'll design against that while Dev builds the real thing.

**Sam:** I'll have that within the first sprint.

---

## Deep Dive: Task Engine Architecture

**Maya:** Let's go deeper on the task engine. The design doc specifies twelve tasks, and they cluster into distinct interaction patterns. Let me map them:

Pattern A — Sequential recall. Player observes a sequence, then reproduces it. Spatial Span (spatial), Digit Span (auditory/visual), Paired Associates (associative). These share a "study → recall" loop with progressive difficulty.

Pattern B — Rapid categorization. Player sees a stimulus, makes a binary or multi-choice classification as fast as possible. Feature Match (same/different), Double Trouble (Stroop-like), Grammatical Reasoning (true/false). These share a "present → respond → next" loop with speed-accuracy tradeoff.

Pattern C — Spatial manipulation. Player mentally transforms a stimulus and selects a match. Rotations (mental rotation), Polygons (spatial assembly), Odd One Out (rule induction). These share a "stimulus array → select answer" loop with spatial reasoning.

Pattern D — Search and planning. Token Search (working memory search), Number Ladder (arithmetic planning), Spatial Planning (Tower of London variant). These are more complex, each with unique interaction models.

**Dev:** That clustering is exactly how I'd architect the task engine. Each pattern gets a base class — or in our single-file world, a base object constructor — that handles the shared mechanics. Individual tasks extend it with their specific stimulus generation and scoring. Spatial Span and Digit Span, for instance, share 70% of their logic. The difference is the stimulus type (spatial positions vs. digits) and the response capture (click sequence vs. digit entry).

**Maya:** Careful with Digit Span. The classical paradigm is auditory presentation — digits spoken aloud at one per second. Creyos uses visual presentation with sequential highlighting. Those are different cognitive loads. Auditory Digit Span engages the phonological loop; visual sequential presentation can be chunked spatially. We need to decide which we're implementing.

**Dev:** The design doc says visual sequential presentation, matching Creyos. But you're saying that's a compromise?

**Maya:** It's a defensible choice as long as we're explicit about it. Visual Digit Span correlates at about 0.7 with auditory Digit Span. It's the same construct, slightly different access pathway. For a computerized battery, visual is more practical — you don't need audio output, you don't have ambient noise confounds. But if anyone asks, we should document that this is visual sequential, not classical auditory.

**Dev:** Noted. I'll add a metadata field to each task spec: `paradigmVariant` with a note on divergences from the classical version.

**Maya:** Good. There's a bigger issue with the adaptive difficulty models. The design doc specifies different adaptation rules per task, which is correct — you can't use the same staircase for Spatial Span (where difficulty is span length, a discrete integer) and Feature Match (where difficulty is distractor similarity, a continuous parameter). But the overall framework needs to be consistent. Every task should use a common adaptive state machine that supports: initial difficulty, success criterion, failure criterion, step-up rule, step-down rule, ceiling rule, and termination rule.

**Dev:** That's the plan. The adaptive engine is parameterized per task. Each task provides its difficulty parameters and rules; the engine manages the state transitions. The task doesn't know about the staircase — it just asks "what difficulty level should I present?" and reports back "success" or "failure."

**Maya:** Perfect. We should write this up in detail. I want to go through every task's adaptive parameters and make sure the design doc's rules are internally consistent. Some of them worry me — Number Ladder's difficulty progression in the doc feels too steep, and Spatial Planning's might be too flat.

**Dev:** Let's break that out. You and I should do a dedicated session on the task engine architecture — adaptive parameters, stimulus generation, scoring contracts for all twelve tasks.

**Maya:** Agreed. That's the content for **BREAKOUT-TASK-ENGINE.md**. Dev and I will go task by task through the adaptive logic, stimulus specs, and raw scoring formulas. We can bring Sam in for the scoring contracts.

---

## Deep Dive: Scoring Pipeline

**Sam:** Let me lay out the scoring pipeline as I understand it from the design doc, because there are some decisions embedded in there that I want to surface.

Step 1: Raw score. Each task produces a raw score. The formulas vary — Spatial Span is max span achieved, Feature Match is correct responses minus incorrect in 90 seconds, Spatial Planning is a completion-time-weighted accuracy metric. These are all on different scales, which is expected.

Step 2: Standard score conversion. Raw score maps to a standard score with mean 100 and SD 15, using the normative table for the patient's age×sex cell. This is a lookup against percentile ranks with interpolation.

Step 3: Regression to the mean. Bayesian adjustment that pulls extreme scores toward the population mean. The doc specifies the formula: `adjusted = grand_mean + reliability × (observed - grand_mean)`. This is standard Kelley regression. The question is: what reliability coefficient do we use per task?

**Maya:** Test-retest reliability for each task. Hampshire et al. reported these in their 2012 paper and follow-ups. Spatial Span is around 0.85, which is high. Feature Match is lower, maybe 0.72. Grammatical Reasoning is mid-range. The specific values matter because they control how much regression occurs — a task with 0.85 reliability barely regresses, a task with 0.65 reliability regresses substantially.

**Sam:** Exactly. And we need to decide: do we use Hampshire's published reliability values, or do we estimate our own from our synthetic normative data?

**Maya:** Hampshire's published values. Our synthetic norms don't have real test-retest data because they're synthetic. The reliability coefficient is a property of the task construct, not the normative sample. Hampshire's values are the best available estimates.

**Sam:** Agreed. I'll embed them as task-level constants.

Step 4: Percentile conversion. Standard score maps to a percentile using the standard normal CDF. This is straightforward math — `percentile = Φ((standard_score - 100) / 15) × 100`. The doc mentions percentile ranges rather than point estimates, which I assume means confidence intervals.

**Maya:** It should. A single-administration percentile is an estimate, not a measurement. Reporting "47th percentile" implies false precision. Reporting "42nd-52nd percentile" is more honest. The width of the interval should be based on the standard error of measurement: `SEM = SD × √(1 - reliability)`.

**Sam:** That's what I'd do. So the output per task is: raw score, standard score (adjusted), percentile range, and a classification label (Impaired, Below Average, Average, etc.). The classification boundaries — are those fixed or configurable?

**Jordan:** They need to be fixed for clinical protocols. The Dementia Screener uses specific cutoff thresholds: standard score below 70 flags potential impairment, below 55 flags severe impairment. If those are configurable, someone will misconfigure them and get a false negative on a dementia screen.

**Sam:** Fixed with documented rationale. Standard clinical convention: ≤69 = Impaired (2nd percentile), 70-84 = Below Average, 85-115 = Average, 116-130 = Above Average, ≥131 = Superior. Those map to standard deviation boundaries and they're not controversial.

**Dev:** How do domain composites work? The design doc mentions weighted z-scores from factor analysis.

**Sam:** Each task loads onto one of four domains. The factor loadings tell you how much each task contributes to its domain composite. To compute a domain composite: convert each task's standard score to a z-score (`z = (score - 100) / 15`), multiply by the factor loading weight, sum, then convert back to the standard score scale. The weights come from Hampshire's factor analysis.

**Maya:** The weights are the tricky part. Hampshire's original model had three factors: STM, Reasoning, Verbal. Concentration wasn't in the original factor solution — it emerged later as a practical grouping. So the factor loadings for Feature Match and Double Trouble don't come from the same analysis as the others.

**Sam:** How do we handle that?

**Maya:** For Memory, Reasoning, and Verbal, we use Hampshire's published factor loadings. For Concentration, we use equal weighting across the two tasks — it's the most defensible choice when you don't have a proper factor solution. And we document it.

**Sam:** Fine. The overall composite — all twelve tasks — gets computed the same way, with loadings that reflect each task's communality across factors. I'll work this out and write it up.

**Maya:** That's the content for **BREAKOUT-SCORING.md**. You and I need to go through every scoring formula, every normative table structure, every weighting coefficient. And the synthetic norm generation methodology — that needs its own section.

**Sam:** The synthetic norms are going to be a detailed conversation. I need to generate plausible distributions for 12 tasks × 8 age bins × 2 sex categories. Each cell needs a mean, SD, and ideally enough shape parameters to handle non-normal distributions. Some tasks have right-skewed raw score distributions — Spatial Planning, for instance, where most people cluster at moderate difficulty and a long tail solves higher levels.

**Maya:** We can model that. The key constraint is that the synthetic norms need to produce standard scores that behave sensibly. A 25-year-old who completes all Spatial Span trials should score well above 100. A 75-year-old who struggles at span length 4 should score around average for their age. If the norms don't produce those intuitive results, clinicians won't trust the tool.

**Sam:** Face validity in the outputs. Got it. I'll build the norms to pass a "does this make sense" test before we get into statistical rigor.

---

## Deep Dive: Validity Detection

**Sam:** The design doc mentions validity detection per task with empirical bounds and 99th percentile cutoffs. Let me push on this because it's subtler than it sounds.

Validity detection answers the question: "Is this a real attempt, or did the patient mash buttons, fall asleep, or game the system?" Each task needs different validity criteria. For speed-based tasks (Feature Match, Double Trouble), unusually fast responses suggest random clicking — if someone's responding in under 150ms consistently, they're not processing the stimulus. For accuracy-based tasks (Spatial Span, Paired Associates), chance-level performance might indicate disengagement.

**Maya:** The 99th percentile framing in the doc is about reaction times. If a response time is faster than the 99th percentile of the normative distribution for that task, it's flagged as potentially invalid. That's the right approach for speed-based tasks. But accuracy-based tasks need different logic.

For Spatial Span: if someone scores below span length 2, that's invalid. A neurologically intact adult cannot fail to recall a two-position sequence. If they do, either they didn't understand the instructions or they weren't trying.

**Jordan:** This matters a lot clinically. An invalid result is worse than no result. If the Dementia Screener includes an invalid Spatial Span score, it corrupts the domain composite and the protocol summary. We need clear invalid/valid flagging and a rule about how invalid scores propagate through composites.

**Sam:** My proposal: an invalid task score is excluded from domain composites entirely. The domain composite is computed from valid tasks only, with a minimum of two valid tasks required per domain. If a domain has fewer than two valid tasks, the domain composite is marked "insufficient data" rather than computed from a single observation.

**Maya:** That's conservative but defensible. One concern: if someone has one invalid task out of three in a domain, the domain composite is computed from two tasks instead of three. That changes the effective reliability of the composite. Should we adjust the confidence interval accordingly?

**Sam:** We should. Fewer tasks means wider confidence intervals. The SEM of the composite depends on the number of contributing tasks and their intercorrelations. I'll build that adjustment into the pipeline.

**Dev:** From an implementation standpoint, validity detection happens at the task level immediately after completion. Each task has a `validateResult()` function that returns a validity object: `{valid: boolean, flags: string[], confidence: number}`. The flags explain why it's invalid — "RT below floor," "accuracy at chance," "incomplete trial set." These propagate to the scoring engine, which handles composite exclusion.

**Jordan:** The flags need to appear in the report. A clinician seeing an invalid task should see why it was flagged and what impact it had on the composites. Don't just hide invalid results — explain them.

**Rae:** I'll design a visual indicator for invalid tasks in the report. Something clear but not alarming — clinicians are used to validity indicators. Maybe a subtle highlight with hover text explaining the flag.

---

## Deep Dive: Reporting and Visualization

**Rae:** Let me talk about the report layer. The design doc describes a comprehensive report with multiple page types. Let me map what I'm seeing:

Page 1 — Summary dashboard. All twelve task scores visualized as horizontal bars with bell curve context, domain composites, overall composite. This is the "one-page glance" for the clinician.

Page 2–13 — Individual task pages. Each task gets its own page with: the bell curve showing where this patient scored, historical trend line if multiple administrations exist, meaningful change indicators, and task-specific notes.

Page 14+ — Questionnaire results. Scores, subscale breakdowns, clinical cutoff indicators.

Final page — Protocol-specific summary. For Dementia Screener, that's the DSM-5 classification matrix. For ADHD, that's the 14-marker breakdown.

That's a lot of visual real estate. In a single HTML file. And it all needs to render as either screen-viewable or printable.

**Dev:** The rendering isn't the hard part — Canvas can draw all of this. The hard part is layout management. We need a report renderer that acts like a pagination engine: takes a patient record, figures out how many pages are needed, lays out the content per page, and handles overflow. Basically a print layout engine in JavaScript.

**Rae:** For screen viewing, we can paginate with scrolling. For print, we need explicit page breaks. CSS `@media print` with `page-break-before` rules. This actually works fine in modern browsers.

**Dev:** What about PDF export?

**Rae:** That's a v2 feature. For v1, "print to PDF" via the browser's native print dialog is sufficient. It's not elegant, but it works, it requires zero dependencies, and it respects our single-file constraint.

**Jordan:** Clinicians will want to share reports. "Print to PDF" is fine for v1 as long as the print layout is clean. No browser chrome, no URL bars in the header. Use `@media print` to hide the navigation and controls, show only the report content.

**Rae:** Standard practice. I'll design the report as a separate DOM subtree that gets shown for print and hidden during normal use. Or better: the report view itself is the print target. When you're looking at the report on screen, what you see is what prints.

**Maya:** The bell curve visualization is the most important single element. It's the primary communication tool between the clinician and the patient's data. It needs to clearly show: the normal distribution, the patient's score location, the percentile range shading, and the classification boundaries. Get this right and the rest of the report is supporting detail.

**Rae:** I've designed bell curves for clinical reports before. The key decisions are: how wide is the curve (how many SDs to show — I'd say ±3.5 to capture the full clinically relevant range), how is the patient's score marked (vertical line with label), how are classification regions shaded (distinct but colorblind-safe colors), and where does the percentile annotation go.

**Dev:** Canvas bell curves are straightforward. The Gaussian PDF is one line of math. The shading is filled regions between x-bounds. The patient marker is a line with a dot. I can build a reusable `BellCurveRenderer` that takes a score and a set of region boundaries and draws the whole thing.

**Rae:** Make it parameterizable. I'll want to iterate on colors, label positions, font sizes. Don't hardcode any of the visual parameters.

**Dev:** Everything will be configurable through a style object. Colors, fonts, dimensions, padding — all pulled from a single theme definition at the top of the file.

**Rae:** Good. The trend line visualization is the second most important. For patients with multiple administrations, showing how their scores change over time is core clinical value. This needs to show: data points per administration, a connecting line, meaningful change indicators (arrows showing whether a change exceeded the RCI threshold), and baseline markers.

**Sam:** The meaningful change arrows are tied to the RCI calculation. The Reliable Change Index compares two scores and determines whether the difference exceeds what you'd expect from measurement error alone. The formula is: `RCI = (score2 - score1) / (SEM × √2)`. If |RCI| > 1.645, the change is "meaningful" at the 90% confidence level. The direction of the arrow (improvement vs. decline) comes from the sign.

**Jordan:** This is the single most clinically useful feature for longitudinal monitoring. A patient comes in every six months for cognitive tracking. The clinician doesn't care about raw scores — they care about "is this person getting worse, staying stable, or getting better?" The meaningful change arrow answers that question directly.

**Rae:** I'll design the trend line with meaningful change built in. Each segment between data points gets colored: green for reliable improvement, red for reliable decline, gray for no meaningful change. The arrows annotate the direction. It should be instantly readable without any legend.

**Jordan:** That's perfect. And the protocol-specific summaries — we should map those out in detail. The Dementia Screener summary needs to show which DSM-5 neurocognitive criteria are met. The ADHD summary needs the 14-marker breakdown from the design doc. Each protocol has its own logic for summarizing results.

**Rae:** Let's break that out. You and I should work through the report layouts for each protocol, screen by screen. That's **BREAKOUT-REPORTING.md**. You bring the clinical logic, I bring the layout and visualization specs.

**Jordan:** Agreed. I'll also bring the questionnaire result displays — each instrument has its own presentation requirements. The PHQ-9, for instance, has both a total score and a severity classification, and clinicians expect to see both.

---

## The Hard Problems

**Dev:** Let me surface what I think are the three hardest implementation problems. I want everyone's input on whether I'm right and what I'm missing.

Hard Problem 1: **Timing precision.** Cognitive tasks live and die on millisecond-accurate timing. Stimulus presentation needs to be frame-accurate. Response capture needs to be ≤16ms resolution. If the Canvas rendering loop drops frames or the input event handler has latency, we're introducing noise into the cognitive measurement. Browser JavaScript is not a real-time environment — garbage collection pauses, compositor scheduling, event loop contention all add jitter.

**Maya:** This is real but manageable. Creyos runs in a browser too. The key is using `requestAnimationFrame` for stimulus timing (not `setTimeout`), capturing `event.timeStamp` from input events (not `Date.now()` in the handler), and using `performance.now()` for all internal timekeeping. These give you sub-millisecond resolution in practice.

**Dev:** That's the plan. I'll also implement a timing calibration routine that runs before the first task — it measures the actual frame interval and adjusts stimulus duration calculations accordingly. If someone's on a 30Hz display instead of 60Hz, we need to know that.

**Maya:** Smart. The timing jitter in browsers is typically ±4ms, which is well within the noise floor for cognitive tasks. You start having problems below 50ms stimulus durations, which we don't do — our shortest stimulus is Feature Match at ~250ms per item.

**Dev:** Hard Problem 2: **Seeded PRNG and reproducibility.** Every task uses randomization — stimulus positions, distractor generation, trial ordering. For reproducibility, we need a seeded PRNG so the same seed produces the same stimulus sequence every time. JavaScript's `Math.random()` isn't seedable.

**Sam:** Use a Mulberry32 or xoshiro128** implementation. Both are lightweight, fast, and well-tested. Embed the implementation directly in the file — it's maybe 15 lines of code. Each task instance gets its own PRNG seeded with a combination of patient ID, task ID, and administration timestamp. Deterministic but unique per administration.

**Dev:** Exactly what I had in mind. Fifteen lines, no dependency. And it gives us the ability to replay any administration for debugging — just re-seed with the same values.

**Maya:** The reproducibility requirement isn't just for debugging. It's for scientific defensibility. If someone questions a result, we can demonstrate that the stimulus sequence was generated deterministically and wasn't biased.

**Dev:** Hard Problem 3: **The task engine state machine.** Each task has multiple phases — instructions, practice trials, real trials, inter-trial intervals, difficulty transitions, termination checks, results. The state machine needs to be clean enough that adding a new task means defining its states and transitions, not rewriting engine logic. And it needs to handle edge cases: patient pauses mid-trial, browser tab loses focus, patient hits the back button.

**Rae:** Tab focus loss is a real concern for clinical use. If the patient's attention is pulled away mid-trial by a notification popup, that trial is contaminated. Do we void it and re-present it, or flag it and continue?

**Maya:** Void and re-present for accuracy-based tasks. Flag and continue for speed-based tasks where re-presentation would be a form of practice. This needs to be per-task configurable.

**Dev:** I'll add a visibility change handler that pauses the task engine when the tab loses focus. For accuracy-based tasks, the current trial is voided and re-queued. For speed-based tasks, the timer pauses and resumes. Either way, the interruption is logged in the result data.

**Jordan:** What about the patient who just walks away mid-task? Elderly patients in a clinic sometimes get confused, need a break, have to use the restroom. The task can't just keep running.

**Dev:** Timeout. If there's no input for a configurable period — say 30 seconds — the task pauses and presents a "Continue?" dialog. If no response for another 60 seconds, the task terminates and the partial result is saved with an "abandoned" flag.

**Jordan:** That's clinically reasonable. Thirty seconds is generous enough that a slow responder isn't penalized but short enough to catch genuine abandonment.

---

## Questionnaire Engine

**Jordan:** Let me talk about the questionnaire engine briefly. It's simpler than the cognitive tasks — these are standard self-report instruments — but there are non-trivial requirements.

First: exact item fidelity. The PHQ-9 has exactly nine items with exactly four response options each. The PCL-5 has exactly twenty items. We can't paraphrase, reorder, or modify these — they're validated instruments with specific psychometric properties. The item text, response options, and scoring rules are fixed by the instrument authors.

**Maya:** Copyright concern: several of these instruments have use restrictions. The PHQ-9 is freely available. The PCL-5 is freely available for clinical use. The AUDIT is WHO-published and free. But some instruments have licensing requirements. We should verify that all twelve questionnaires in the design doc are free for use in a non-commercial clinical tool.

**Jordan:** Good flag. I'll audit the licensing for all twelve instruments and document it. For v1, we stick to instruments that are freely available for clinical use.

**Dev:** From a build perspective, questionnaires are forms. Each questionnaire is defined by a data structure: instrument name, items array (text + response options + scoring values), subscale definitions, scoring rules, cutoff thresholds, and interpretive text per range. The rendering engine reads the structure and generates the form. Adding a new questionnaire means adding a new data structure, not new code.

**Sam:** The scoring for some instruments is non-trivial. The PCL-5 has both a total score and four cluster scores. The GAD-7 has a severity classification that changes the clinical recommendation. Make sure the scoring engine handles subscales, conditional logic (e.g., "if score ≥ 10, recommend X"), and multi-level interpretation.

**Jordan:** I'll spec all of this in the questionnaire scoring document. Every instrument, every scoring rule, every cutoff, every interpretive text string. Dev just implements the spec.

---

## Protocols and Clinical Workflow

**Jordan:** The protocol system is what makes this a clinical tool rather than a cognitive test battery. A protocol bundles specific tasks and questionnaires into a clinically meaningful assessment. The Dementia Screener, for example: Spatial Span, Paired Associates, Odd One Out, Feature Match, plus MoCA-equivalent screening items. The clinician selects the protocol, the platform presents the tasks and questionnaires in order, and the report is structured around the protocol's clinical question.

**Rae:** How rigid are the protocols? Does the clinician have to run everything in order, or can they skip/reorder?

**Jordan:** Semi-rigid. The protocol defines the required components. The clinician can reorder tasks within the protocol — some patients do better starting with an easy task to build confidence, others prefer to "get the hard ones over with." But they can't skip a required component without explicitly marking it as skipped, which shows up in the report.

**Maya:** The ordering matters for some tasks. There's a well-documented practice effect in cognitive testing — later tasks benefit from warm-up on earlier tasks. In a standardized battery, the task order is fixed to control for this. If we let clinicians reorder, we should at least flag in the report that a non-standard order was used.

**Jordan:** Fair. Default order is fixed per protocol, matching the standard administration sequence. If the clinician reorders, the report notes it. That's the right balance between clinical flexibility and scientific rigor.

**Dev:** Implementation-wise, a protocol is a JSON object: `{name, description, tasks: [{taskId, order, required}], questionnaires: [{questionnaireId, order, required}], reportTemplate}`. The protocol manager reads this object and drives the administration flow. Adding a new protocol is adding a new JSON object.

**Jordan:** The Custom protocol is special. It lets the clinician pick any combination of tasks and questionnaires. No predefined structure, no protocol-specific report summary. Just run what you want and get individual results. It's the escape hatch.

**Dev:** Easy. The Custom protocol is just the protocol manager without a predefined component list. The clinician builds the list through the UI. Same execution engine, same scoring, same individual results. Just no protocol summary page in the report.

---

## Risk Register

**Dev:** Let's catalog risks before we wrap.

**Maya:** Risk 1: Task construct drift. As we implement tasks, small decisions — stimulus sizing, timing values, response modality — can accumulate to the point where the task no longer measures what it's supposed to. Mitigation: I review every task implementation against the construct specification before it's considered done. Non-negotiable.

**Sam:** Risk 2: Synthetic norm implausibility. If the synthetic normative data has unrealistic distributions, every score produced by the system is meaningless. Mitigation: I validate the synthetic norms against published population statistics. Mean raw scores per age group, expected decline curves, known sex differences. The norms don't need to be real — they need to be realistic.

**Rae:** Risk 3: Clinical UX failure. A tool that works perfectly but is unusable by clinicians in practice is a failure. Mitigation: I design every interaction assuming the user is a clinician administering the test to a cognitively impaired patient. Minimum touch targets 44px. Maximum cognitive load per screen: one decision. Clear visual hierarchy. No ambiguous controls.

**Jordan:** Risk 4: Protocol logic errors. If the Dementia Screener misclassifies a patient because the scoring logic has a bug, that's a clinical safety issue. Mitigation: every protocol's scoring logic gets a test suite with known-outcome cases. Patient A with these scores should classify as "probable major NCD." Patient B should classify as "no concern." If the test suite doesn't pass, the protocol doesn't ship.

**Dev:** Risk 5: Single-file scalability. At some point, the file gets too large to work in comfortably. Mitigation: we accept this is a known eventuality, not a current crisis. The architecture is modular within the file, so splitting it later is a refactoring task, not a rewrite. We cross that bridge when the file exceeds 30K lines or when development velocity drops noticeably.

**Sam:** Risk 6: Deterministic reproducibility failures. The scoring pipeline must produce identical outputs from identical inputs, always. No floating-point drift, no dependency on system locale, no browser-specific rounding differences. Mitigation: the scoring engine uses integer arithmetic where possible and rounds explicitly at defined points. I'll write a determinism test suite that runs the same inputs through the pipeline on multiple browsers and verifies identical outputs.

**Maya:** Risk 7: The "better than Creyos" claim. We said our bar is 100% or better. If we ship tasks that are only 80% as good because we underestimated the difficulty, we've failed our own standard. Mitigation: before we declare any task "done," I compare it side-by-side with the Creyos version and score the fidelity on a rubric. Gameplay mechanics, difficulty curve, timing feel, visual clarity. If it doesn't pass, it goes back for revision.

---

## Open Questions for the Breakouts

**Dev:** Let me catalog the open questions that the breakout sessions need to resolve.

**For BREAKOUT-TASK-ENGINE.md (Dev + Maya):**
- Exact adaptive difficulty parameters per task — step sizes, ceilings, termination rules
- Stimulus generation specs — grid sizes, distractor algorithms, spatial layouts
- Raw scoring formula verification — confirm every formula with Maya against Hampshire's data
- Timing model per task — stimulus duration, ISI, response window, practice trial count
- Tab-loss handling rules per task type
- The `paradigmVariant` metadata for each task documenting any divergence from classical paradigms

**For BREAKOUT-SCORING.md (Sam + Maya):**
- Synthetic normative data generation methodology — distribution shapes, age×sex parameters
- Task reliability coefficients — confirmed values from Hampshire et al.
- Factor loading weights for domain composites — published vs. estimated for Concentration
- Validity detection thresholds per task — RT floors, accuracy floors, engagement metrics
- RCI calculation methodology — which SEM formula, which confidence level
- Deterministic arithmetic requirements — rounding rules, integer vs. float boundaries

**For BREAKOUT-REPORTING.md (Rae + Jordan):**
- Report page layout specs — dimensions, margins, content zones
- Bell curve visual parameters — color palette, label positions, annotation style
- Trend line design — data point style, change indicators, baseline markers
- Protocol-specific summary layouts — Dementia, ADHD, Full Battery
- Questionnaire result display — per-instrument layouts, cutoff visualizations
- Print layout requirements — page breaks, header/footer content, browser print compatibility

---

## Build Sequencing — Final Agreement

**Dev:** Let me propose the final build sequence, incorporating everything we discussed.

**Sprint 1 — Foundation:**
- Task engine core: Canvas loop, input handling, timing, adaptive state machine, seeded PRNG
- Scoring contracts: raw score formula and data requirements for all 12 tasks (Maya + Sam)
- Sample patient JSON with synthetic scores for report design (Sam)
- Questionnaire scoring specs for all 12 instruments (Jordan)
- Report wireframes and visualization prototypes (Rae)

**Sprint 2 — Reference Tasks:**
- Implement Spatial Span, Odd One Out, Grammatical Reasoning
- Basic scoring pipeline: raw → standard → percentile for those three tasks
- Platform shell: patient management, session start/stop, JSON export/import
- Initial normative tables for three reference tasks (Sam)

**Sprint 3 — Scoring + Reporting:**
- Full scoring pipeline: regression adjustment, domain composites, validity detection
- Report rendering engine: bell curves, bar charts, summary dashboard
- Questionnaire engine: form renderer + auto-scoring
- First three questionnaires implemented (PHQ-9, GAD-7, one more TBD)

**Sprint 4 — Fill Out:**
- Remaining nine cognitive tasks
- Remaining nine questionnaires
- Protocol system: Dementia Screener, Dementia Assessment, ADHD, Full Battery, Custom
- Protocol-specific report summaries
- Trend lines and meaningful change detection

**Maya:** Sprint 1 is correct. The scoring contracts have to come before task implementation. I'll prioritize the three reference tasks but spec all twelve.

**Sam:** I can have the sample patient JSON ready within days of starting. The full synthetic norms will take longer — Sprint 2 for the reference tasks, Sprint 3 for the full set.

**Rae:** Report wireframes in Sprint 1 make sense. I'll design against Sam's sample data and iterate as real task output becomes available.

**Jordan:** Questionnaire specs in Sprint 1, implementation in Sprint 3. That gives me time to audit licensing and verify every scoring rule against the source publications.

**Dev:** One more thing. The directive says "single HTML file until unsustainable." I interpret that as: we build in whatever environment is comfortable, but the deliverable is always a single file. I can develop in a modular structure — separate files for each module — and use a build step that concatenates them into one HTML file. That gives us the best of both worlds: development ergonomics and deployment simplicity.

**Maya:** As long as the output is one file and it works standalone when you open it in a browser, I don't care how you develop it.

**Dev:** That's the plan. The build step is a simple concatenation script. No webpack, no babel, no transpilation. Just cat the pieces together with the right HTML wrapper.

**Jordan:** Before we wrap — I want to put something on the record. This tool is for clinical use. Not production clinical use at scale, but real clinical use by a real person assessing real patients. The stakes aren't theoretical. If a scoring error causes a misclassification, that affects a clinical judgment about a real person's cognition. We build this with that weight in mind.

**Maya:** That framing is exactly right. Scientifically defensible. Clinically responsible. Technically excellent. Those are the three pillars.

**Sam:** And statistically rigorous. Four pillars.

**Dev:** Four pillars, one HTML file. Let's build it.

---

## Action Items

| Owner | Item | Due |
|-------|------|-----|
| Dev + Maya | Write **BREAKOUT-TASK-ENGINE.md** — full task-by-task spec review | Sprint 1 |
| Sam + Maya | Write **BREAKOUT-SCORING.md** — scoring pipeline, norms, validity | Sprint 1 |
| Rae + Jordan | Write **BREAKOUT-REPORTING.md** — report layouts, visualizations | Sprint 1 |
| Maya | Scoring contracts (raw score formulas + data requirements) for all 12 tasks | Sprint 1 |
| Sam | Sample patient JSON with synthetic scores across all 12 tasks | Sprint 1 |
| Jordan | Questionnaire scoring specs for all 12 instruments + licensing audit | Sprint 1 |
| Rae | Report wireframes for summary dashboard and individual task pages | Sprint 1 |
| Dev | Task engine prototype: Canvas loop + adaptive state machine + PRNG | Sprint 1 |
| Dev | Build concatenation script for single-file output | Sprint 1 |

---

*Meeting adjourned. Breakout sessions to follow.*
