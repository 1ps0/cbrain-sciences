# BREAKOUT-REPORTING.md — Reporting Layout, Visualizations & Clinical Workflow UX

**Breakout session from main icebreaker.**
**Participants:** Rae Okamoto (UX/Clinical Interface Designer), Jordan Vega (Clinical Workflow Specialist)
**Scope:** Report architecture, all 7 visualization components, questionnaire UX, protocol builder, patient management, responsive design, accessibility, and export.

---

## Exchange 1

**Rae:** Let's start with the elephant — rendering a full clinical report inside a single HTML file. No framework, no build step, no server. Everything from bell curves to heatmaps lives in one document. I want to establish the layout skeleton first, then drill into each viz component.

**Jordan:** Before layout, I need to anchor us in what clinicians actually look at. The report has to answer three questions in under 30 seconds: Is this patient impaired? Where? Is it getting worse? If the layout doesn't serve that triage flow, we've built a science fair poster.

---

## Exchange 2

**Rae:** Fair. So the Summary Page is the 30-second answer. I'm thinking a single-scroll panel — patient demographics at the top in a compact header bar, then immediately the horizontal bar chart showing all administered tasks ranked from lowest to highest standard score. The bars sit on a Below/Average/Above scale with the 87/113 thresholds as vertical reference lines. Red zone left, green zone right, gray in the middle. A clinician glances at it and instantly sees which bars are poking into the red.

**Jordan:** I like the ranking — lowest first forces the eye to the deficits. But I need validity flags visible *before* the scores. If a task is flagged — too fast, too many zero-RT trials, whatever Sam's validity engine catches — the clinician needs to see that *before* they interpret the bar. Otherwise they're forming impressions off garbage data.

---

## Exchange 3

**Rae:** Good call. I'll put a validity banner between the demographics header and the bar chart. If all tasks are valid, it's a single green line: "All tasks valid." If any are flagged, it expands into an amber/red alert box listing each flagged task with the reason. The bar for that task in the chart below also gets a visual treatment — maybe a hatched pattern overlay and a footnote icon.

**Jordan:** Hatched pattern is smart. It's visible but doesn't destroy the chart. And when you hover or tap it on the Summary Page, it should show the specific validity concern — "Response time below 150ms on >20% of trials" or whatever. But no hover on print — so the footnote icon needs to reference a text note at the bottom of the page.

---

## Exchange 4

**Rae:** Agreed. Print gets footnotes; screen gets tooltips. Now, the horizontal bars themselves. I'm proposing pure SVG for these. Each bar is a simple `<rect>` element with width proportional to the standard score. The Below/Average/Above zones are background `<rect>` fills. Clean, scalable, crisp on any DPI, and trivially print-friendly. No Canvas needed for something this geometrically simple.

**Jordan:** SVG works. But what's the score range on the axis? Standard scores technically go from about 55 to 145 in practice, though the theoretical range is wider. If a patient scores 62, I need to see that it's deep in the impaired zone, not just barely left of the threshold.

---

## Exchange 5

**Rae:** I'll set the visual range at 55–145. That covers 3 SD in each direction from the mean of 100, which captures virtually every real score. The axis gets labeled at 70, 85, 100, 115, 130 — the classification boundaries. The 87 and 113 thresholds that define Below/Average/Above get rendered as prominent vertical lines. Each bar also gets a numeric label at its right end showing the exact standard score and its classification in small text.

**Jordan:** Add the percentile too. Clinicians think in percentiles when talking to patients and families. "Your memory score is at the 8th percentile" lands harder than "standard score 79." Both numbers should be on or near the bar.

---

## Exchange 6

**Rae:** Standard score on the bar, percentile in parentheses right after. Like: `79 (8th %ile)`. Keeps it compact. Now let's move to the Individual Task Pages. Each task gets its own section — task name, description, the bell curve visualization, classification, everyday activity examples, and the trend section. I want each task page to fit on a single printed page.

**Jordan:** Single printed page is ambitious. You've got: the bell curve viz, the classification text, everyday examples (which are age-stratified — a 25-year-old gets different examples than a 78-year-old), the trend chart with up to 7 data points and a regression line, and the meaningful change indicators. That's dense.

---

## Exchange 7

**Rae:** It is. Here's my layout for a single task page, using CSS Grid on an A4/Letter-sized printable area:

- **Top strip (10%):** Task name + one-line description.
- **Left column, upper (40%):** Bell curve with shaded percentile range.
- **Right column, upper (40%):** Classification box + everyday examples.
- **Bottom half (50%):** Trend chart spanning full width, with meaningful change arrows (↑↓↔) for vs-baseline and vs-previous displayed as a small callout in the top-right corner of the trend area.

Two-column upper, full-width lower. Clean hierarchy. The bell curve is the hero visual; the trend chart is the longitudinal story.

**Jordan:** That works if the everyday examples are short. How many examples per task per age group are we talking?

---

## Exchange 8

**Rae:** I'd say 2–3 bullet points max. They need to be pithy. For a 30-year-old scoring low on Spatial Span: "May have difficulty following multi-step directions" or "Could struggle with navigating new environments using a mental map." For a 75-year-old: "May have difficulty remembering the layout of a new doctor's office" or "Could struggle with following a sequence of medication steps." Short, relatable, actionable.

**Jordan:** Those examples are where this report stops being a stats dump and starts being clinically useful. But who writes them? We need a curated set per task, per classification level (Below Average, Average, Above Average at minimum), per age bracket. That's a content authoring problem, not a code problem.

---

## Exchange 9

**Rae:** It's both. The content gets authored by someone with clinical expertise — that's your department, Jordan, working with Maya. The code problem is the lookup structure: given a task, a classification, and an age bracket, return the right 2–3 examples. I'd propose a JSON object embedded in the HTML. Keyed by task ID, then classification, then age bracket (maybe three brackets: 18–39, 40–64, 65+). Each terminal node is an array of strings.

**Jordan:** Three age brackets might not be enough. The concerns for a 65-year-old are meaningfully different from an 85-year-old. But I can see the explosion: 12 tasks × 3+ classifications × 4+ age brackets × 2–3 examples = 200–300 example strings minimum. That's a lot of embedded content for a single HTML file.

---

## Exchange 10

**Rae:** It's text though — compresses well, and we're already committing to a monolith. A few KB of JSON strings is noise compared to the JavaScript engine. I'll keep three age brackets for now — 18–39, 40–64, 65+ — and we can split the 65+ bracket later if clinical need demands it. The structure stays the same either way.

**Jordan:** Agreed. I'll draft the example content as a deliverable. Let's flag that as a content dependency and move on to the bell curve rendering.

---

## Exchange 11

**Rae:** The bell curve. This is the signature visualization — a normal distribution curve with the patient's score marked and their percentile range shaded. I've been going back and forth between Canvas and SVG.

Canvas pros: pixel-perfect Gaussian rendering, smooth curves, easy fill operations. Canvas cons: rasterized — looks blurry on retina/print if we don't handle DPI scaling, no DOM accessibility, harder to style with CSS.

SVG pros: vector — crisp at any resolution, inherently accessible (can add ARIA labels), styles with CSS, works perfectly in print. SVG cons: the Gaussian curve needs to be approximated as a `<path>` with enough control points to look smooth.

**Jordan:** I don't care which technology renders it. I care that the shaded area clearly communicates "this is where this patient falls relative to the population." The shaded band should be visually prominent — not a subtle tint. A clinician glancing at this should immediately see the score's position on the distribution.

---

## Exchange 12

**Rae:** SVG it is, then. The accessibility and print-friendliness win. Here's the spec:

1. The bell curve itself is a `<path>` element tracing the standard normal PDF, scaled to the 55–145 standard score range. I'll generate the path data points mathematically — sample the Gaussian at, say, 200 points across the range, convert to SVG path coordinates. At 200 points the curve will be visually indistinguishable from smooth.

2. The shaded percentile region is a `<path>` element that traces the curve between the score's confidence interval bounds and drops straight down to the x-axis, creating a filled area. Color: a semi-transparent blue or teal — visible but not obscuring the curve line.

3. The patient's exact score is a vertical line with a dot on the curve, labeled with the standard score value.

4. Reference lines at 87 and 113 (the Below/Average/Above thresholds) as dashed verticals.

5. The x-axis is labeled with standard scores; a secondary label shows corresponding percentiles at key points.

**Jordan:** I want the classification label rendered directly on the chart. Not off to the side, not in a legend — on the chart. "Below Average" in the shaded region, or directly above the score marker. The clinician shouldn't have to cross-reference.

---

## Exchange 13

**Rae:** Inline labeling — agreed. I'll put the classification text just above the score marker dot, centered horizontally. Font size slightly smaller than the score label, bolded, color-coded to match the classification (red for Below Average, gray for Average, green for Above Average). The color coding gives a pre-attentive signal before the text is even read.

Now, print considerations. SVG prints beautifully. I'll add a `@media print` stylesheet that:
- Strips navigation chrome
- Forces white backgrounds
- Ensures color contrast meets readability on grayscale printers (the shaded regions need to work in B&W too — I'll add a hatching pattern as a fallback)
- Sets page-break-before on each task section so each task lands on its own page

**Jordan:** Grayscale fallback is critical. Half the clinics I've worked with have black-and-white printers. Don't rely on color alone for any classification communication. The hatching or pattern-fill approach handles that.

---

## Exchange 14

**Rae:** Noted. I'll design a dual-encoding system for every classification indicator: color + pattern (or color + text label, or color + icon). No information is conveyed by color alone. That's WCAG 2.1 AA anyway.

Let's move to the trend line chart — visualization component #3. This shows up to 7 administrations over time. X-axis is date, Y-axis is standard score, with the 87/113 thresholds as horizontal reference lines. Data points connected by lines, plus a line of best fit (linear regression).

**Jordan:** The line of best fit is clinically important but statistically dangerous. With only 2–3 data points, a regression line is meaningless and potentially misleading. I'd argue the regression line should only appear when there are 4+ data points. Below that, just show the connected points.

---

## Exchange 15

**Rae:** Smart constraint. 4+ points to show the trend line. Below that, just the raw trajectory. What about the confidence interval on the trend line?

**Jordan:** Skip it. We're already showing a regression line on 4–7 data points — adding a confidence band would imply more statistical rigor than we have. The line is a visual aid for "is this going up or down," not a formal prediction. Keep it honest.

**Rae:** Agreed. Simple trend line, no band, 4+ points minimum. The meaningful change arrows (↑↓↔) sit next to the most recent data point. Two arrows: one for vs-baseline (first administration), one for vs-previous. Each arrow gets a small tooltip or label: "Improved vs baseline (RCI = 2.3)" or "Stable vs previous (RCI = 0.4)."

---

## Exchange 16

**Jordan:** The RCI values are Sam's domain, but the UX question is: how much of the statistical detail do we surface? A clinician reading this report doesn't want to calculate Reliable Change Index thresholds. They want to know: did this patient get meaningfully better, worse, or stay the same?

**Rae:** The arrow IS the answer. ↑ = meaningful improvement, ↓ = meaningful decline, ↔ = no meaningful change. The RCI value is secondary detail — I'll tuck it into a tooltip on screen and a footnote in print. The primary communication is the arrow with a one-word label: "Improved," "Declined," "Stable."

**Jordan:** And color-code the arrows. Green up, red down, gray sideways. With the dual-encoding caveat — the arrow direction itself carries the information, color reinforces it.

---

## Exchange 17

**Rae:** Perfect. Now component #5 — the Domain Radar/Spider Chart. This is a composite visualization showing z-scores across cognitive domains. I have mixed feelings about radar charts. They look impressive but they're notoriously hard to read accurately — the area encoding is misleading, and comparing shapes across patients is unreliable.

**Jordan:** I share the concern, but radar charts are *expected* in neuropsych reporting. Clinicians are used to seeing them. A cognitive profile that shows, say, strong verbal reasoning but weak spatial processing — that story is told instantly by the radar shape. A bar chart could convey the same data but doesn't give you the gestalt.

---

## Exchange 18

**Rae:** Compromise: I'll build the radar chart, but with guardrails.

1. Fixed axis ordering — domains always appear in the same positions, so the shape is comparable across patients and sessions.
2. Gridlines at meaningful intervals — not arbitrary concentric polygons, but lines at the z = -1, 0, +1 thresholds (corresponding to the Below/Average/Above classification).
3. Numerical labels at each vertex — the actual composite z-score, not just the visual position.
4. Limited to the domain level — STM, Reasoning, Verbal (per the Hampshire three-factor model). No sub-domain breakdown on the radar. That goes in the task-level detail.

**Jordan:** That's three axes on the radar. A three-axis radar chart is essentially a triangle. Is that... useful?

---

## Exchange 19

**Rae:** Fair point. A triangle radar is awkward. Let me reconsider. If we're showing STM, Reasoning, and Verbal as the three cognitive domains, plus maybe overall composite, that's four axes. Still a small polygon. The radar becomes more useful if we add the task-level breakdown — but you just said that's too granular.

**Jordan:** Here's what I actually want: a profile view that shows all 12 tasks at a glance, grouped by domain. The radar chart might not be the right tool. What about a grouped bar chart? Three groups (STM, Reasoning, Verbal), each containing their constituent tasks as bars, with the domain composite as an overlaid marker?

---

## Exchange 20

**Rae:** That's actually cleaner. A grouped horizontal bar chart, same visual language as the Summary Page horizontal bars, but now organized by domain. Each domain gets a section header and its composite score, and below it are the individual task bars. The domain composite could be shown as a diamond marker on the same axis, overlaid on the group.

This replaces the radar chart entirely. Same information, more readable, consistent visual language, and it works on mobile without the aspect-ratio issues that plague radar charts on narrow screens.

**Jordan:** I'm sold. Kill the radar chart. Let's go with grouped bars by domain. But — keep the radar chart in our back pocket. If a protocol-specific summary (like the ADHD 14-marker breakdown) calls for a multi-axis profile, we may want it later. Just don't use it on the standard report.

---

## Exchange 21

**Rae:** Noted. Radar is deferred, not deleted. Now component #6 — Questionnaire Score Bars. Each questionnaire has different scoring: PHQ-9 is 0–27 with cutoffs at 5/10/15/20. GAD-7 is 0–21 with cutoffs at 5/10/15. PCL-5 is 0–80 with a cutoff at 33. Each instrument has its own scale and its own severity categories.

I'm thinking a horizontal bar for each instrument, where the bar represents the total score, and the background is divided into severity zones with labeled cutoff markers. Similar to a thermometer visualization. The patient's score is a marker on the bar, and the zone they fall into is highlighted.

**Jordan:** That works, but the variety in scales is a UX challenge. PHQ-9 goes to 27, PCL-5 goes to 80. If you use the same visual width for both, the PHQ-9 markers are all crammed into the left third while the PCL-5 uses the full width. You need to normalize the visual representation somehow without normalizing the actual scores.

---

## Exchange 22

**Rae:** Each bar gets its own scale — the bar always spans the full possible range of that instrument (0 to max score). So PHQ-9's bar goes 0–27 and PCL-5's bar goes 0–80. The visual width is the same, but the scales are different. Cutoff markers are positioned proportionally within each bar. This means the bars aren't directly comparable across instruments (which they shouldn't be — they measure different things), but each bar clearly shows where the score falls within its own range.

I'll add the severity label directly on the bar: "Moderate" or "Severe" in the zone where the score lands. Plus the numeric score as a label.

**Jordan:** Good. And group them by protocol. If the Dementia Assessment protocol includes IADL, IQCODE-SR, PHQ-9, and GAD-7, those four questionnaire bars should appear together under a "Questionnaire Results" heading on the Dementia Assessment report. Don't dump all 12 instruments on every report — only the ones that were administered.

---

## Exchange 23

**Rae:** Obviously — we only show what was administered. Protocol drives content. Now, the Heatmap — component #7. This is a multi-session view: rows are tasks, columns are sessions (dates), and each cell is color-coded by the standard score. It's a matrix that lets you see patterns across both tasks and time simultaneously.

**Jordan:** The heatmap is powerful for longitudinal tracking, but it's a lot of visual complexity. When does a clinician actually need this?

**Rae:** When they have 3+ sessions and want to compare across tasks and time in one view. It's an advanced visualization — I'd put it on a dedicated "Longitudinal Overview" page, not on the Summary Page. It's optional and appears only when there are multiple sessions.

**Jordan:** Agreed. And the color scale needs to be intuitive. I've seen heatmaps where red means bad and green means good, and I've seen ones where the scale goes blue-to-red like a weather map. We need one scale and stick with it.

---

## Exchange 24

**Rae:** I'll use a diverging color scale centered on 100 (the population mean). Below 87 shifts toward warm red, above 113 shifts toward cool blue/teal, and the Average range is a neutral off-white or light gray. This is consistent with our Below/Average/Above color coding throughout the report. Red = concern, blue/teal = strength, neutral = normal.

Each cell also gets the numeric score rendered inside it when space permits (desktop view). On smaller screens or in print, the numbers may be omitted in favor of the color alone — but we'll include a legend.

**Jordan:** And accessibility for colorblind users?

**Rae:** The numeric scores inside cells serve as the non-color fallback. For the cells where numbers are omitted, I'll add texture patterns — diagonal lines for below average, dots for above average, empty for average. Dual encoding again.

---

## Exchange 25

**Rae:** Let's shift to the questionnaire UX. We have 12 instruments, each with different response formats. PHQ-9 and GAD-7 use a 4-point Likert (Not at all / Several days / More than half the days / Nearly every day). ASRS uses a 5-point frequency scale. SWAN uses a 7-point scale from Far Below to Far Above. VADRS is clinician-rated with different anchors. PCL-5 uses a 5-point severity scale. The ORT is yes/no factual questions. How do we present this variety without building 12 separate UIs?

**Jordan:** You need a configurable questionnaire renderer. Each instrument is defined as a data object: list of items, response options per item (or per instrument if they're uniform), scoring rules, and cutoff definitions. The renderer reads the object and builds the UI. Most of these are Likert-type scales — the main variation is the number of points and the anchor labels.

---

## Exchange 26

**Rae:** A generic Likert renderer covers 10 of the 12 instruments. The exceptions are ORT (factual yes/no questions about orientation — "What is today's date?") and IADL (which has multi-option items with different response structures per question). I'll build:

1. **Likert Renderer:** Handles any N-point scale with configurable anchors. Renders as a row of labeled buttons per item. Touch-friendly — minimum 44px tap targets. One item per screen on mobile? Or a scrolling list?

2. **Binary Renderer:** For ORT's yes/no questions and any future binary instruments.

3. **Custom Renderer:** For IADL's per-item response structures.

**Jordan:** One item per screen on mobile is too slow. Clinicians administering these in a session don't have time for 27 screen taps on the PHQ-9 (9 items + navigation). Show 3–4 items per screen on mobile, full instrument on desktop. Scrolling list on desktop, paginated on mobile.

---

## Exchange 27

**Rae:** Fair. Desktop: all items visible, scrollable, answer as you go. Mobile: paginated, 3–4 items per page with a progress indicator. A "Complete" button only appears on the last page or when all items are answered (to prevent partial submissions without flagging them).

Now, the response buttons. For a 4-point Likert, I'm doing large horizontal button rows per item. For 5-point or 7-point scales, that gets tight on mobile. I might need to switch to a vertical radio list for wider scales on narrow screens.

**Jordan:** Vertical radio for 5+ options on mobile. Horizontal buttons for 4 or fewer. And please — always show the anchor labels, not just numbers. "Not at all" through "Nearly every day" is meaningfully different from "0 1 2 3." Clinicians reading aloud to patients need the actual text.

---

## Exchange 28

**Rae:** Always anchor labels, never bare numbers. Got it. Now the scoring: each questionnaire auto-scores on completion. The score and its clinical interpretation appear immediately. PHQ-9 score of 14 → "Moderately Severe Depression." This shows up as a result card after the last item is answered.

**Jordan:** Instant feedback is important, but be careful about what the patient sees vs. what the clinician sees. If this is patient-self-administered (the patient is interacting directly with the device), they might see "Severe Depression" on screen. That's a clinical communication problem. The raw score and interpretation should route to the report, but the patient-facing completion screen should be neutral — "Questionnaire complete. Your responses have been recorded."

---

## Exchange 29

**Rae:** Excellent catch. The completion screen seen by the patient says nothing about interpretation. Neutral confirmation only. The score and classification are computed silently and only appear in the clinician-facing report. The device shows a "Return to clinician" prompt or auto-advances to the next instrument in the protocol.

**Jordan:** And if the clinician is administering it verbally (reading items aloud and entering responses), the interface mode is different — they might want to see item-level scoring or running totals. Can we have a clinician-administration mode vs. patient-self-administration mode?

---

## Exchange 30

**Rae:** That adds a toggle but it's a meaningful distinction. In **patient mode**: clean, large text, neutral completion message, no scores displayed. In **clinician mode**: slightly denser layout, running total visible at the bottom, item-level detail accessible. The toggle exists at the protocol level — when the clinician launches an assessment, they choose "patient will complete on device" vs. "clinician-administered."

**Jordan:** That maps to the workflow step 3 — "Choose administration method." In our single-file context, "direct on device" is the primary mode, but clinician-administered is just a UI variation on the same data entry. The backend doesn't care who tapped the button.

---

## Exchange 31

**Rae:** Right. Now protocol builder UX. The clinician needs to select or build a protocol. We have 5 pre-built protocols (Dementia Screener, Dementia Assessment, ADHD Assessment, Full Battery, Custom). How does the selection UX work?

**Jordan:** Keep it linear. The clinician creates or selects a patient, then sees a protocol selection screen. The pre-built protocols are presented as cards — each card has the protocol name, a brief description, the list of tasks and questionnaires included, and estimated administration time. One tap to select. The Custom option opens the builder.

---

## Exchange 32

**Rae:** Protocol cards — I like it. Each card is maybe 200px × 150px, with:
- **Title** (bold, 18px)
- **Subtitle** (one line: "6 tasks + 4 questionnaires · ~45 min")
- **Expandable detail** (tap to see the full list of tasks/instruments)

The Custom card is visually distinct — maybe an outline/dashed border with a "+" icon — to signal it's a builder entry point, not a pre-built option.

**Jordan:** For the custom builder itself, I want a two-column layout. Left column: available tasks and questionnaires as a checklist. Right column: the selected items in their administration order, draggable to reorder. The clinician checks items on the left, they appear on the right, drag to sequence. Save as a named custom protocol for reuse.

---

## Exchange 33

**Rae:** Drag-to-reorder is easy on desktop, painful on mobile. On mobile I'll replace drag with up/down arrow buttons on each item. The checklist on the left becomes a scrollable list with toggle switches.

But here's a UX question for you: does administration order matter clinically? Can a clinician reorder tasks within a protocol, or does the protocol define a fixed sequence?

**Jordan:** Order matters for some protocols. The Dementia Screener's two tasks (Double Trouble + Number Ladder) are ordered intentionally — Stroop-like task first to engage attention, then the working memory task. For the Full Battery, order matters less, but there are principles: don't put two attention tasks back-to-back, intersperse questionnaires as rest periods. Pre-built protocols have fixed order. Custom protocols let the clinician set order, but we should include a "suggested order" if they've selected a mix of tasks and questionnaires.

---

## Exchange 34

**Rae:** Smart. For custom protocols: the clinician's drag-ordered list is the administered order. We can add a small "Suggest order" button that auto-arranges based on a heuristic (alternate task types, intersperse questionnaires). But they can always override. Pre-built protocols don't expose the reorder UI — the sequence is fixed and the clinician just sees the list in order.

**Jordan:** Perfect. Now patient management. In a single-file, no-server context, how does the clinician manage a patient roster? All data lives in the browser?

---

## Exchange 35

**Rae:** LocalStorage and/or IndexedDB. Patient records are JSON objects stored client-side. The patient list is a simple searchable table — name, ID, date of birth, last assessment date. Add patient is a form. Import/export is JSON file download/upload. This is deliberately simple — it's a personal clinical tool, not an EMR.

**Jordan:** The import/export is critical. Clinicians will want to move data between devices, back up their records, or share with colleagues. The JSON export needs to be complete — patient demographics, all assessment results, all raw data, all computed scores, full history. And the import needs to merge intelligently — if I import a patient that already exists locally, it should add the new sessions, not create a duplicate.

---

## Exchange 36

**Rae:** Merge-on-import is a good requirement. We'd need a unique patient identifier — a UUID generated at patient creation. If the imported patient's UUID matches an existing local patient, we merge sessions. If it's a new UUID, we create a new patient record. I'll show a confirmation dialog on import: "Found 3 patients. 1 existing (2 new sessions will be added), 2 new. Proceed?"

**Jordan:** And what's the patient creation flow? Minimal demographics — name, DOB, sex (for normative group assignment), handedness (some tasks care), education level (if we ever use education-adjusted norms). Maybe a free-text notes field. That's it. No insurance numbers, no addresses. This isn't a billing system.

---

## Exchange 37

**Rae:** Minimal demographics: name, DOB, sex, handedness (left/right/ambidextrous), education (dropdown: less than high school, high school, some college, bachelor's, graduate), notes (free text, optional). The form fits in a single screen. DOB auto-calculates age for normative group lookup. Sex and DOB together determine the normative cell.

**Jordan:** Education and handedness are "nice to have" for now — make them optional fields. The only *required* fields for scoring to work are name (for the report), DOB (for age-based norms), and sex (for sex-based norms). Everything else is metadata.

---

## Exchange 38

**Rae:** Required: name, DOB, sex. Optional: handedness, education, notes. Clean. Now let's talk responsive design. The spec says 768px minimum width. That's a landscape tablet. But what about portrait tablets and phones?

The admin interface — patient management, protocol selection, report viewing — should work at any reasonable width down to 320px. Standard responsive design, nothing controversial.

The assessment tasks themselves are the hard part. Rae and Maya will need to work through each task's minimum viable viewport, but that's a different breakout. For reporting specifically, the question is: how do the report visualizations render on a phone?

**Jordan:** Honestly? Reports are a desktop/tablet activity. A clinician reviewing a full neuropsych report on a phone is... not a real use case. I'd optimize reports for tablet landscape (1024px+) and desktop. On mobile, show a simplified summary view — the score list, the trend arrows, the classification labels — and let them "View full report" which either expands or prompts them to rotate to landscape.

---

## Exchange 39

**Rae:** Pragmatic. Mobile report view = simplified summary card. List of tasks with scores, classifications, and trend arrows. No bell curves, no heatmaps, no radar charts on a 375px-wide screen. A "View Full Report" button that expands to the complete layout (which may require horizontal scroll or landscape) or downloads a PDF.

Which brings us to PDF export. Can we generate a PDF from a single HTML file running client-side?

**Jordan:** We need PDF. Reports get printed, filed, attached to patient charts, shared with referring physicians. If we can't export to PDF, we're a screen-only tool, and that's a dealbreaker for clinical adoption.

---

## Exchange 40

**Rae:** Options for client-side PDF generation:

1. **window.print() → "Save as PDF":** The browser's built-in print dialog. Free, no library needed, uses our `@media print` CSS. Quality depends on the browser. This is our baseline — it always works.

2. **jsPDF:** A JavaScript library that generates PDFs programmatically. We'd have to rebuild the report layout in jsPDF's API. Heavy, duplicative, but gives us full control.

3. **html2canvas + jsPDF:** Screenshot the HTML, embed as images in a PDF. Fast but rasterized — text isn't selectable, file sizes are large, quality is limited.

My recommendation: invest heavily in the `@media print` CSS so that `window.print()` produces a beautiful result. That's zero-dependency, and modern browsers (especially Chrome) generate excellent PDFs from print dialogs. We document the "Save as PDF" workflow. If we later need programmatic PDF generation, we add jsPDF as a progressive enhancement.

**Jordan:** I agree with the print-first approach. `Ctrl+P → Save as PDF` is something every clinician already knows how to do. Don't add a 200KB library to solve a problem the browser already solves. But our `@media print` CSS needs to be bulletproof — page breaks in the right places, no cut-off charts, headers on each page, proper margins.

---

## Exchange 41

**Rae:** I'll treat the print stylesheet as a first-class deliverable, not an afterthought. Page breaks: `page-break-before: always` on each task section and the questionnaire section. No element with `break-inside: avoid` larger than a single page (which means the trend chart needs to be sized carefully). Running headers with patient name + assessment date on each page via CSS `@page` margins where supported, falling back to a repeated HTML header element where not.

**Jordan:** And one more thing about the report — the protocol-specific summaries. These aren't just score lists. The Dementia Assessment report needs to end with a DSM-5 classification: "Results are consistent with Major Neurocognitive Disorder" or "Mild Neurocognitive Disorder" or "No Neurocognitive Disorder." The ADHD report needs the 14-marker breakdown table. These are structured clinical outputs, not just visualizations.

---

## Exchange 42

**Rae:** The protocol-specific summary is a distinct section at the end of the report, after all individual task pages and questionnaire results. For Dementia:

- A boxed summary panel with a clear heading: "DSM-5 Classification"
- The classification itself in large, bold text: "Major Neurocognitive Disorder" or "Mild" or "None detected"
- A brief supporting statement: which domains were impaired, to what degree, and whether functional status (IADL) is affected
- A caveat line: "This classification is algorithmically derived and should be confirmed by clinical judgment"

For ADHD:

- A table with 14 rows (one per marker), showing whether each marker is met/not met/partially met
- A summary count: "9 of 14 markers present"
- The overall classification

**Jordan:** The caveat line is non-negotiable. Every automated classification needs a human-in-the-loop disclaimer. We're a decision support tool, not a diagnostic authority. Put it in a visually distinct callout — not buried in footnote text.

---

## Exchange 43

**Rae:** Agreed. The disclaimer gets its own styled callout box — light yellow background, border, icon (maybe an info icon or a caution triangle). Not skippable, not collapsible, always visible. Same treatment on the ADHD summary.

Let's talk about what "clinician-readable" actually means for the report as a whole. I have my UX instincts, but you're the one who's been in clinics. What makes a report readable vs. not?

**Jordan:** Three things make a report clinician-readable:

1. **Hierarchy is obvious.** I can find what I need in under 10 seconds. Summary first, details on demand. If I have to scroll through five pages of task descriptions to find the one score I care about, you've lost me.

2. **Scores are contextualized.** A number means nothing without a frame. "Standard score 82" is noise. "Standard score 82 — Below Average — 12th percentile — difficulties with spatial navigation and following multi-step directions" is a clinical finding. Every score needs its classification, percentile, and real-world implication visible together.

3. **The narrative is implicit.** The report layout should tell a story without me reading a paragraph. Bell curves skewed left, horizontal bars in the red zone, trend arrows pointing down — I should be able to form my clinical impression from the visual pattern alone, then confirm with the numbers. If I have to read dense text to understand the result, the visualizations have failed.

---

## Exchange 44

**Rae:** That third point is what I've been designing toward — visual-first, numbers-second, text-third. The visual pattern gives you the gestalt. The numbers confirm it. The text (everyday examples, classification labels) adds clinical specificity. The hierarchy you described maps to our report structure: Summary Page (gestalt) → Individual Task Pages (confirmation) → Protocol Summary (clinical conclusion).

**Jordan:** And one more thing — whitespace. Clinical reports that cram data into every square inch are exhausting. The report should breathe. Margins, padding, clear section boundaries. I'd rather have a 6-page report that's easy to scan than a 3-page report that requires a magnifying glass.

---

## Exchange 45

**Rae:** Whitespace is a commitment I'll make. Generous padding — at least 24px between sections on screen, scaled for print. Clear section dividers — maybe a thin horizontal rule with the section title. No element should be within 12px of another element. The bell curve visualization gets at least 300px of height to be readable — don't compress it into a postage stamp.

Let's talk accessibility for the admin interface. WCAG 2.1 AA means:
- All interactive elements have visible focus indicators
- Color is never the sole information channel (we've covered this)
- Minimum contrast ratio 4.5:1 for normal text, 3:1 for large text
- All images/charts have text alternatives
- Keyboard navigable throughout
- Screen reader support for all admin functions

The assessment tasks have acknowledged limitations — some tasks are inherently visual or require motor precision that can't be made accessible. But the admin interface (patient management, protocol selection, report review) has no such excuse. Full AA.

**Jordan:** One specific thing: the report needs to be screen-reader traversable. If a clinician with a visual impairment is reviewing a patient's report, the bell curves and bar charts need meaningful `alt` text and ARIA descriptions. "Bell curve showing standard score 82, 12th percentile, Below Average classification, shaded region between 10th and 14th percentile" — that kind of thing.

---

## Exchange 46

**Rae:** Every SVG chart gets an `aria-label` and a `<desc>` element with a full text description. The description is generated programmatically from the same data that builds the chart — so it's always accurate and never out of sync. The heatmap cells get `aria-label` attributes with task name, date, and score. The trend chart gets a description that lists each data point and the trend direction.

For the questionnaire UX, screen readers need to handle the Likert scales correctly — each item is a radio group with labeled options, which is standard accessible form markup. The progress indicator is a live region that announces page changes.

**Jordan:** Good. I think we've covered the major pieces. Let me do a quick tally of the decisions we've made.

---

## Exchange 47

**Jordan:** Decisions log:

**Report Architecture:**
1. Single-scroll Summary Page: demographics header → validity banner → horizontal bar chart (lowest-to-highest standard scores).
2. Individual Task Pages: 2-column upper (bell curve left, classification + examples right) + full-width trend chart below. One per printed page.
3. Questionnaire Results section: individual instrument score bars, grouped by protocol.
4. Protocol-Specific Summary: DSM-5 classification (Dementia) or 14-marker table (ADHD) with always-visible clinical caveat.
5. Heatmap on a dedicated Longitudinal Overview page, only when 3+ sessions exist.

**Rae:** And the visualization decisions:

**Visualization Stack:**
1. **Horizontal Bar Chart** (Summary): SVG. Score range 55–145. Below/Average/Above zones. Validity hatching. Score + percentile labels.
2. **Bell Curve** (Task Pages): SVG. 200-point Gaussian path. Shaded percentile region. Score marker with inline classification label. Dual encoding for B&W.
3. **Trend Line** (Task Pages): SVG. Up to 7 data points. Regression line at 4+ points only. Meaningful change arrows (↑↓↔) with color + direction encoding.
4. **Domain Grouped Bars** (replaces Radar): SVG. Tasks grouped by cognitive domain. Domain composite as diamond marker overlay. Same visual language as Summary bars.
5. **Questionnaire Score Bars**: SVG. Per-instrument scale. Severity zone fills. Cutoff markers. Score label + severity label inline.
6. **Heatmap** (Longitudinal): SVG or HTML table with colored cells. Diverging color scale (red–neutral–teal). Numeric scores in cells. Texture patterns for accessibility.
7. **Radar Chart**: Deferred. Available for future protocol-specific profiles if needed.

---

## Exchange 48

**Jordan:** Questionnaire and Workflow decisions:

**Questionnaire UX:**
1. Three renderers: Likert (configurable N-point), Binary (yes/no), Custom (per-instrument structure).
2. Desktop: scrollable full instrument. Mobile: paginated, 3–4 items per page.
3. Horizontal buttons for 4-option scales. Vertical radio for 5+.
4. Always show anchor text labels, never bare numbers.
5. Patient mode: neutral completion screen, no scores. Clinician mode: running total visible.
6. Auto-score on completion, results route to report only.

**Protocol Builder:**
1. Pre-built protocols as selectable cards with description, contents, and estimated time.
2. Custom builder: checklist left, ordered list right, drag-to-reorder (desktop) or arrow buttons (mobile).
3. Pre-built protocols have fixed task order. Custom allows reorder with "Suggest order" heuristic.

**Patient Management:**
1. Client-side storage (LocalStorage/IndexedDB). JSON import/export.
2. UUID-based patient identity. Merge-on-import with confirmation dialog.
3. Required fields: name, DOB, sex. Optional: handedness, education, notes.

---

## Exchange 49

**Rae:** Design and access decisions:

**Responsive Design:**
1. Reports optimized for 1024px+ (tablet landscape / desktop).
2. Mobile report view: simplified summary card with scores, classifications, trend arrows. "View Full Report" button for complete layout.
3. Admin interface: fully responsive down to 320px.

**Print / Export:**
1. Primary: `@media print` CSS → browser "Save as PDF." Zero-dependency.
2. Print stylesheet is a first-class deliverable: page breaks per section, no cut-off charts, running headers, proper margins, B&W-safe.
3. jsPDF as future progressive enhancement if programmatic PDF generation is needed.

**Accessibility:**
1. Admin interface: WCAG 2.1 AA. Full keyboard navigation, screen reader support, 4.5:1 contrast, visible focus indicators.
2. All SVG charts: `aria-label` and `<desc>` with programmatically generated text descriptions.
3. Dual encoding everywhere: color + pattern/text/direction. No information by color alone.
4. Questionnaire forms: proper radio group semantics, labeled options, live region for pagination.

---

## Exchange 50

**Jordan:** Open items and dependencies we're handing off:

1. **Everyday activity examples** — I'll draft the content. Need: 12 tasks × 3 classifications × 3 age brackets = ~108 entries with 2–3 examples each. Target: JSON-ready format. Dependency on Maya confirming task-to-domain mapping is final.

2. **Questionnaire data objects** — I'll define the JSON schema for all 12 instruments: items, response options, scoring rules, cutoff definitions. Dev needs these to build the renderer.

3. **Protocol-specific summary logic** — The DSM-5 classification algorithm and ADHD 14-marker breakdown need specs from both me and Sam. I'll define the clinical rules; Sam provides the statistical thresholds.

4. **Print stylesheet QA** — Rae owns, but I need to review on actual clinic printers (B&W laser). I'll arrange test prints when we have a first draft.

**Rae:** And from my side:

5. **SVG chart component library** — I'll build reference implementations of all 6 active viz types (bell curve, horizontal bar, trend line, grouped domain bars, questionnaire bars, heatmap). Dev takes these and integrates into the report generator.

6. **Questionnaire renderer prototype** — Likert and Binary renderers, tested on mobile and desktop, with both patient and clinician modes.

7. **Print stylesheet v1** — Targeting Chrome and Safari as primary browsers. Page break logic, running headers, B&W fallbacks.

8. **Mobile summary card design** — The simplified report view for sub-768px screens.

---

## Exchange 51

**Jordan:** One last thing. The report has to feel like it was written by a clinician, not generated by software. Every label, every description, every classification term should use the language clinicians use. "Below Average" not "Low Score." "Everyday Impact" not "Functional Implications." "Trend" not "Longitudinal Score Trajectory." We're building for people who see 20 patients a day and don't have time to decode academic terminology.

**Rae:** That's a content style guide issue. I'll create a terminology reference: the platform's vocabulary for every clinical concept. You review it for clinical naturalness. We use it consistently across the entire interface — reports, protocol descriptions, task instructions, everything.

**Jordan:** Deal. Let's reconvene after I have the questionnaire schemas and everyday examples drafted. We can prototype the Summary Page and one Individual Task Page as proof of concept.

**Rae:** Agreed. We'll need Dev in the room for the prototype session to validate the SVG approach and print rendering. I'll have the chart components ready as standalone SVGs before that meeting.

---

## Summary of Deliverables

| # | Deliverable | Owner | Dependencies |
|---|------------|-------|-------------|
| 1 | Everyday activity examples (JSON) | Jordan + Maya | Final task-domain mapping |
| 2 | Questionnaire instrument schemas (JSON) | Jordan | None |
| 3 | DSM-5 classification spec | Jordan + Sam | Statistical thresholds from Sam |
| 4 | ADHD 14-marker breakdown spec | Jordan + Sam | Statistical thresholds from Sam |
| 5 | SVG chart component library (6 types) | Rae | None |
| 6 | Questionnaire renderer prototype | Rae | Instrument schemas from Jordan (#2) |
| 7 | Print stylesheet v1 | Rae | Chart components (#5) |
| 8 | Mobile summary card design | Rae | None |
| 9 | Terminology / style guide | Rae + Jordan | None |
| 10 | Print QA on clinic hardware | Jordan | Print stylesheet (#7) |

## Key Design Principles (Agreed)

1. **Visual-first, numbers-second, text-third.** The visual pattern gives the clinical gestalt; numbers confirm; text adds specificity.
2. **Dual encoding everywhere.** No information conveyed by color alone.
3. **Protocol drives content.** Reports only show what was administered.
4. **Clinician language, not academic language.** Every label is reviewed for clinical naturalness.
5. **Print is a first-class citizen.** `@media print` CSS is a deliverable, not an afterthought.
6. **Whitespace is a commitment.** Reports breathe. Readability over density.
7. **Patient-facing neutrality.** Patients never see scores, classifications, or interpretive text during assessment.
8. **Disclaimers are always visible.** Automated classifications include non-collapsible clinical judgment caveats.
