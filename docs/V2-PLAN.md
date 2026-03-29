# V2-PLAN.md — Post-v1 Roadmap for the Cognitive Assessment Platform

The v1 deliverable is a single self-contained HTML file: 12 cognitive tasks, 12 questionnaires, 5 protocols, a full scoring engine with synthetic norms and Bayesian adjustment, Canvas-rendered visualizations, and JSON file-based persistence. Everything runs client-side. No server, no build step, no dependencies.

This is a personal clinical tool — one practitioner, their patients, their laptop. The v2 roadmap stays true to that. Every increment makes the tool more capable, more reliable, or more useful *in that context*. There is no multi-tenancy. There is no SaaS. There is no research platform. If something from the design doc's enterprise vision becomes personally useful, it gets pulled in at the right time — but the tool never becomes something that requires a team to operate.

A server-based architecture (v3) is on the horizon only insofar as it enables long-term data capture and integration — a Home Assistant-style local service with plugin capabilities, not a cloud deployment. That boundary is noted here but detailed in a future V3-PLAN.

---

## Decision Points — Resolve Before V2 Work Begins

### 1. When to Break the Monolith
The single-file architecture is a feature, not a constraint. It means: copy one file to a USB stick, open it in a browser, administer a cognitive battery. No install, no login, no internet. That portability has real clinical value.

The question is whether the development experience degrades before the user experience does. Signals to watch:
- The file exceeds ~35,000 lines and making changes requires careful section-hunting.
- A bug fix in scoring accidentally breaks a task renderer due to namespace collision.
- Adding a new visualization requires scrolling past 20,000 lines of task code.

If those signals never arrive, the monolith stands. V2.0 is the fallback plan, not an inevitability.

### 2. Local-Only vs. Optional Sync
The tool stores data as JSON files — export manually, import manually. The question for v2 is whether data should live somewhere more durable:
- **IndexedDB** makes the browser remember patients and assessments across sessions without manual export. But it's tied to one browser on one machine, and clearing browser data destroys it.
- **A local file-based database** (SQLite via WASM) adds durability without adding a server.
- **Optional file sync** (encrypted exports to a cloud-synced folder like iCloud/Dropbox) adds cross-device access without adding infrastructure.

The right answer depends on how the tool gets used in practice. If the practitioner always uses the same laptop, IndexedDB + JSON backup is sufficient. If the tool travels between devices, file-level sync is the lightest solution. A local server (v3 territory) would solve this more elegantly but at higher cost.

### 3. Normative Data Quality Bar
V1 ships with synthetic norms — parametric curves based on Hampshire et al. (2012) aging trajectories, plausible but not empirical. For a personal tool, the question is: how good do the norms need to be?

- If the tool is used for *relative* tracking (is this patient getting better or worse?), synthetic norms are fine — the reference point is the patient's own baseline.
- If the tool is used for *absolute* classification (is this patient impaired?), norm quality matters a lot. A 75-year-old scoring at the 8th percentile against synthetic norms might actually be at the 15th percentile against real norms, or the 3rd.

The practitioner should decide how much weight to place on absolute classification vs. longitudinal change. That decision shapes how urgently real norms are needed.

### 4. PDF Reports — Client-Side vs. Manual
V1 generates reports as HTML within the application. The question is whether a proper PDF export (for emailing to patients, attaching to charts, printing) is worth the implementation cost.

- Client-side PDF generation (jsPDF, html2pdf.js) is possible but the output quality is mediocre — CSS rendering artifacts, font issues, inconsistent pagination.
- `window.print()` with a print stylesheet is simpler and often good enough.
- A small local tool (Puppeteer script, wkhtmltopdf) could generate high-quality PDFs from the HTML report on demand.

### 5. Relationship to a Future Local Server (v3)
V2 is entirely client-side. V3 introduces a local server — something that runs on the practitioner's machine (or a local network device) and provides durable storage, scheduled data capture, integration hooks, and plugin extensibility in the style of Home Assistant.

The v2 architecture should not preclude v3 but should not prematurely optimize for it either. Specifically:
- Data formats established in v2 (JSON schemas, SQLite structures) become the data contract that v3's server layer wraps.
- The scoring engine, normative data, and task engine remain client-side in v3. The server handles persistence, scheduling, and integration — not computation.
- V2's module decomposition (v2.0) directly feeds v3's ability to import scoring/task modules on the server side.

---

## v2.0 — The Refactor

**Scope:** Medium
**Goal:** Decompose the monolith into maintainable modules with a proper development workflow. The distributed output remains a single file (or a small set of static files). No server.

### When to Trigger

Any of:
- A second person starts contributing code and merge conflicts become routine.
- The edit-refresh cycle slows noticeably as the browser reparses a 1MB+ file on every change.
- Adding a 13th task or a 13th questionnaire feels like surgery instead of extension.
- The practitioner wants the tool to work offline as a PWA (requires a service worker, which requires a build step to generate properly).

### Architecture

**Module decomposition.** Extract the v1 namespace objects into real ES modules:
```
src/
  tasks/
    spatial-span.js
    digit-span.js
    paired-associates.js
    feature-match.js
    double-trouble.js
    rotations.js
    polygons.js
    odd-one-out.js
    spatial-planning.js
    grammatical-reasoning.js
    token-search.js
    number-ladder.js
  scoring/
    normative-data.js
    scoring-engine.js
    composites.js
    validity.js
    meaningful-change.js
  questionnaires/
    phq9.js
    gad7.js
    ... (one per instrument)
  protocols/
    protocol-manager.js
    dementia-screener.js
    concussion.js
    adhd.js
    mental-health.js
    comprehensive.js
  reporting/
    report-engine.js
    visualizations/
      bell-curve.js
      bar-chart.js
      trend-chart.js
      radar-chart.js
      questionnaire-bars.js
      heatmap.js
  platform/
    patient-manager.js
    data-layer.js
    canvas-core.js
    adaptive-engine.js
    timer.js
    prng.js
  index.html
  styles/
    main.css
    tasks.css
    reports.css
```

**Build system.** Vite. `vite build` produces a single bundled HTML file — functionally identical to v1's monolith but assembled from modules. Development uses `vite dev` with hot module replacement. The deployment artifact is still "one file, open in browser, done."

**Client-side persistence upgrade.**
- **IndexedDB** as the primary local store. Patient records and assessment results persist across browser sessions without manual export. No more "forgot to save, lost the session."
- **JSON export/import** retained as the backup, migration, and portability mechanism. IndexedDB is the convenience layer; JSON is the durability layer.
- **Schema versioning** from day one. The IndexedDB schema and the JSON format both carry a version number. V2.0 reads v1 JSON files and migrates them forward.

**PWA capability.** Service worker + manifest.json. The tool works offline, installs to the home screen, launches without browser chrome. Useful when administering assessments in an exam room without reliable wifi.

**Test suite.** Vitest (matches Vite). Tests for:
- Every raw score formula, standard score conversion, and composite calculation (Sam's deterministic reproducibility requirement).
- Adaptive difficulty state machines — boundary conditions, ceiling/floor behavior.
- JSON round-tripping — export from IndexedDB, import, verify identical state.
- Normative table lookups at age/sex boundaries.

### Migration from v1
- Each v1 namespace object becomes an ES module with the same API. The refactor is mechanical extraction, not redesign.
- Scoring tests written against v1 output before the refactor. After refactoring, the same tests must pass.
- V1 JSON exports import cleanly into v2.0. A `schemaVersion` field is added; v2.0 reads both unversioned (v1) and versioned formats.

### Risks
- **Refactoring introduces scoring bugs.** Mitigation: write scoring tests *before* decomposing. Validate against v1.
- **Build tooling intimidates a solo practitioner.** Mitigation: the `vite build` output is a distributable file. The build system is for development, not operation.

---

## v2.1 — Better Norms and Smarter Scoring

**Scope:** Medium
**Goal:** Replace or supplement the synthetic normative dataset. Improve the scoring engine's statistical sophistication.

### When to Trigger

- The practitioner encounters a case where synthetic norms produce an implausible classification (e.g., a clearly sharp 70-year-old scoring "Below Average" because the synthetic age-decline curve is too aggressive).
- Published normative data for the Hampshire/CBS tasks becomes accessible (via literature, data sharing agreements, or the practitioner's own patient accumulation).
- The practitioner has administered enough assessments (~50-100 across diverse age groups) that their own data can serve as a calibration check against the synthetic norms.

### Architecture

**Normative data pipeline.**
- A separate offline script (Python notebook or Node script) that ingests normative data sources and produces the JSON lookup table embedded in the application.
- Sources, in order of priority:
  1. Published Hampshire et al. data and subsequent large-sample CBS studies.
  2. The practitioner's own accumulated assessment data (bootstrapped norms — small sample but real).
  3. Refined synthetic parameters based on calibration against sources 1 and 2.
- The lookup table format stays identical — age x sex cells with mean and SD. Only the values change.
- Normative dataset is versioned. Old assessments display which norm version they were scored against. Re-scoring against updated norms is an explicit action.

**Education-adjusted norms (optional).**
- Education is a strong predictor of cognitive test performance. A practitioner working with a diverse patient population may want education-adjusted norms to avoid systematically biasing scores for high- or low-education individuals.
- Implementation: add an education dimension to the lookup table (e.g., <12 years, 12-15 years, 16+ years). This triples the cell count but the practitioner can choose whether to use education-adjusted or standard norms per patient.

**Practice effect correction.**
- For patients assessed multiple times, expected practice effects (estimated from test-retest literature) are subtracted before computing meaningful change.
- Without this, improvement due to familiarity with the tasks masquerades as cognitive recovery. This is especially problematic for the memory tasks (Paired Associates, Spatial Span) where practice effects are large.

**Expanded meaningful change models.**
- Beyond v1's Reliable Change Index: regression-based change prediction (accounts for regression to the mean in change scores), Jacobson-Truax clinically significant change classification.
- Longitudinal trajectory modeling for patients with 3+ assessments: fit a linear trend per task, detect inflection points, flag accelerating decline.

### Migration from v2.0
- Normative data is a JSON blob replacement. No structural changes to the application.
- New scoring features (practice effect correction, trajectory modeling) are additive — existing scores remain unchanged unless the practitioner re-scores.

### Risks
- **Published normative data may not be freely accessible.** Mitigation: synthetic norms continue to function. This version is an improvement, not a hard requirement.
- **Education-adjusted norms add complexity.** Mitigation: make them optional. Default to age x sex norms; education adjustment is a setting.

---

## v2.2 — Richer Reporting and Clinical Utilities

**Scope:** Medium
**Goal:** Reports that are more useful for the practitioner's actual workflow — better export, better comparisons, better condition-specific analysis.

### When to Trigger

- The practitioner finds themselves doing manual work outside the tool: copying scores into a letter, comparing results across patients by memory, formatting reports for referral letters.
- A patient or referral source asks for a report format the tool doesn't support.
- The practitioner wants condition-specific interpretive logic that goes beyond the v1 protocol summaries.

### Architecture

**High-quality PDF export.**
- Client-side PDF generation using a capable library (pdf-lib for programmatic layout, or Puppeteer running locally as a CLI companion for pixel-perfect HTML-to-PDF).
- Report templates: clinical summary (1-page overview), full report (all tasks + questionnaires), referral letter (brief, addressed to another provider), patient-facing summary (plain language, no jargon).
- The practitioner selects a template and generates the PDF from within the application.

**Cross-patient comparison view.**
- "How does this patient compare to my other patients with the same condition?"
- If the practitioner has assessed 30 concussion patients, show the current patient's scores overlaid on the distribution of those 30. This is not a normative comparison — it's a within-practice reference group.
- Requires grouping patients by condition/protocol (data already captured in v1).

**Enhanced condition-specific interpretation.**
- The v1 dementia protocol produces a DSM-5 NCD classification. V2.2 adds:
  - Pattern analysis: "deficit pattern most consistent with amnestic MCI" (memory disproportionately affected) vs. "multi-domain" (widespread deficits).
  - Comparison to known condition profiles from the literature (e.g., Alzheimer's profile vs. vascular cognitive impairment profile vs. Lewy body profile). These are pre-configured reference profiles, not ML — just pattern matching against published cognitive signatures.
- Similarly for ADHD: attention/executive profile analysis, comparison to ADHD-typical patterns.

**Customizable report sections.**
- The practitioner can add free-text clinical notes to any report section.
- Pre-populated interpretive templates that the practitioner can edit before finalizing. E.g., "Results suggest [Below Average / Average / Above Average] functioning in the [domain] domain, which may impact [auto-populated everyday examples]. [Clinician notes here.]"

### Migration from v2.1
- All additive. No existing data or workflows change.

### Risks
- **PDF generation quality.** Client-side PDF rendering is notoriously inconsistent. Mitigation: invest in a clean print stylesheet first (`window.print()` produces surprisingly good output with proper CSS). Only build programmatic PDF if the print stylesheet falls short.
- **Cross-patient comparison is small-sample statistics.** A within-practice reference group of 30 patients is barely meaningful. Mitigation: show it as a descriptive comparison, not a statistical one. "Your patient scored higher than 22 of 30 patients in your practice with this protocol." No percentiles, no p-values.

---

## v2.3 — Data Durability and Portability

**Scope:** Small-Medium
**Goal:** Ensure assessment data is safe, portable, and queryable — without introducing a server. This version also lays the groundwork for the v3 local server architecture.

### When to Trigger

- The practitioner has accumulated enough patient data that losing it to a browser cache clear or laptop failure would be a serious problem.
- The practitioner wants to query their data ("show me all patients over 65 who scored Below Average on Spatial Span").
- The practitioner migrates to a new machine and needs to transfer everything.

### Architecture

**Local database.**
- SQLite compiled to WASM (sql.js or wa-sqlite) running entirely in the browser.
- Replaces or supplements IndexedDB with a proper relational store. Queryable with SQL.
- The database file lives in the browser's Origin Private File System (OPFS) for persistence, or is periodically exported to a user-visible directory.
- The SQLite schema becomes the canonical data contract. When v3 introduces a local server, it reads the same SQLite file (or a compatible PostgreSQL/SQLite schema) directly. No format translation needed.

**Automated backup.**
- Periodic export of the full database to a user-specified location (Downloads folder, a cloud-synced folder like iCloud/Dropbox).
- Backup triggered on session end, daily, or on-demand.
- Backup is a single file — the SQLite database or a compressed JSON archive. Restorable by dragging back into the application.

**Data query interface.**
- A simple query builder within the application: filter patients by demographics, protocol, date range, score thresholds.
- Results displayed as a table with export to CSV.
- Not a full SQL console — a guided interface with dropdowns and sliders. "Show me patients where [Spatial Span standard score] is [below] [85] and [age] is [above] [65]."

**Cross-device portability.**
- Export the full database as a single file. Import on another machine/browser. Everything transfers: patients, assessments, questionnaire responses, settings.
- Optional: encrypted export for data-at-rest protection during transport. AES-256 with a user-provided passphrase. Decrypt on import.

### Migration from v2.2
- IndexedDB data and JSON files migrate into the SQLite database via an import wizard.
- The JSON export format remains supported for backward compatibility — the application reads both SQLite backups and legacy JSON.

### Risks
- **SQLite WASM adds bundle size** (~1MB compressed). Mitigation: lazy-load the SQLite module only when the data layer initializes. Does not affect task rendering performance.
- **OPFS browser support is still maturing.** Mitigation: fall back to IndexedDB if OPFS is unavailable. The SQLite database can be stored as a blob in IndexedDB.

---

## v2.4 — Smarter Clinical Decision Support

**Scope:** Medium-Large
**Goal:** Move beyond score-and-classify toward pattern recognition and predictive screening — all running locally.

### When to Trigger

- The practitioner wants the tool to flag patients who might benefit from further evaluation, beyond what standard score thresholds catch.
- The accumulated patient database is large enough to train or validate local models.
- Published ML classifiers for cognitive screening become available as pre-trained models that can be embedded.

### Architecture

**Embedded ML classifier for cognitive screening.**
- A pre-trained model (gradient-boosted trees or a small neural network) that takes the 12 task scores + demographics as input and outputs a probability of clinically significant cognitive impairment.
- Runs entirely client-side using ONNX Runtime Web or TensorFlow.js. No server, no data leaves the browser.
- Model trained offline on published datasets (Hampshire et al. large-sample data, published clinical comparison studies) or on a collaborative dataset if available. The trained model artifact (a few KB for a tree model, a few hundred KB for a small neural net) is bundled with the application.
- Output framing: "Screening probability: 73% — consider further evaluation." Never a diagnosis. Always a prompt for clinical judgment.
- Feature importance displayed alongside the prediction: "Primary contributors: Paired Associates (low), Spatial Span (low), age."

**Cognitive profile templates.**
- Pre-configured score patterns for common conditions, derived from the clinical literature:
  - Alzheimer's-type: disproportionate memory deficit, relatively preserved reasoning early, declining processing speed.
  - Vascular: executive and processing speed deficits, relatively preserved memory.
  - ADHD: concentration and executive deficits, preserved memory and reasoning.
  - Depression: processing speed and concentration deficits, variable memory, preserved reasoning.
  - Concussion (acute): broad deficits weighted toward processing speed and attention, improving over assessments.
- The tool computes a similarity score between the patient's profile and each template. "This profile has 82% similarity to the ADHD template and 45% similarity to the depression template."
- Templates are editable — the practitioner can modify them based on their own clinical experience.

**Automated flagging.**
- The tool proactively flags when a patient's results cross a clinically relevant threshold:
  - "Significant decline detected on 3 of 4 memory tasks vs. baseline."
  - "Screening classifier probability increased from 34% to 68% over the last two assessments."
  - "Pattern shift: profile previously resembled normal aging, now resembles early MCI template."
- Flags appear on the patient list view and in the assessment report. All advisory — the practitioner decides what to act on.

### Migration from v2.3
- Additive. The ML model is a bundled artifact loaded on demand. Profile templates are JSON configuration.

### Risks
- **ML classifier trained on a different population than the practitioner's patients.** Mitigation: display a calibration warning. The practitioner can adjust the screening threshold based on their clinical population's base rate.
- **False confidence in automated screening.** Mitigation: prominent disclaimer. The classifier supplements, never replaces, clinical judgment. No automated referrals.
- **Client-side ML inference performance.** Mitigation: tree-based models infer in <10ms. Neural nets may need a few hundred ms on older hardware. Neither blocks the UI.

---

## v2.5 — Polish, Extensibility, and Long-Term Maintenance

**Scope:** Small-Medium
**Goal:** The tool reaches maturity — stable, extensible, and maintainable for years of solo clinical use. Sets the stage for v3.

### When to Trigger

- The practitioner has been using the tool long enough that long-term data integrity matters (years of patient records).
- New cognitive tasks or questionnaires emerge in the literature and need to be added without disrupting existing functionality.
- The practitioner wants to customize the tool in ways not anticipated by the original design.
- The practitioner is ready to evaluate whether a local server (v3) is worth the added complexity.

### Architecture

**Plugin architecture for tasks and questionnaires.**
- A well-defined interface for adding new cognitive tasks without modifying the core application.
- Each task is a module that exports: metadata (name, domain, description), a render function, a scoring contract (raw score formula, data requirements), and adaptive difficulty parameters.
- Similarly for questionnaires: item definitions, scoring rules, cutoffs, interpretive text.
- New tasks/questionnaires are dropped into the appropriate directory and picked up by the build system. The application dynamically registers them.
- This plugin interface is designed to be reusable by the v3 local server — the same module format works whether loaded by the browser or imported by a Node.js/Python process.

**Multi-language support.**
- Questionnaire text, instructions, everyday activity examples, and interpretive text extracted into language files.
- The practitioner selects a language; all non-task-engine text switches. Task engines are mostly visual/spatial and don't need translation, but text-based tasks (Grammatical Reasoning, Number Ladder instructions) do.
- Start with English. Add languages as needed. The architecture supports it; the content authoring is the bottleneck.

**Long-term data integrity.**
- Database compaction and optimization for SQLite stores with years of assessment data.
- Schema migration framework that handles upgrades gracefully — the practitioner opens the tool after a year-long gap and it migrates their data forward without data loss.
- Archival: old assessments can be archived (moved to a separate database file) to keep the active database lean.

**Accessibility hardening.**
- Full WCAG 2.1 AA compliance across the platform shell (report views, patient management, questionnaires).
- Canvas-rendered tasks are inherently limited in accessibility. Add screen reader announcements for task instructions, score feedback, and navigation. Investigate alternative non-Canvas rendering for users who need it.

**Documentation for self-maintenance.**
- Inline code documentation sufficient for the practitioner (or a future developer) to understand, modify, and extend the tool.
- A technical guide covering: how to add a task, how to add a questionnaire, how to update normative data, how to modify scoring formulas, how the build system works.

### Migration from v2.4
- All additive or structural improvements. No data migration required.

### Risks
- **Plugin architecture is over-engineering for a solo user.** Mitigation: only build it if the practitioner actually wants to add tasks. A simpler approach — well-organized modules with copy-paste-and-modify patterns — may suffice.
- **Multi-language is a content problem, not a code problem.** Mitigation: build the extraction framework in v2.5; populate translations on demand.

---

## V3 Horizon — Local Server and Integration Platform

Not detailed here (future V3-PLAN.md), but the shape is visible:

**What v3 is.** A lightweight local server — Home Assistant-style — that runs on the practitioner's machine or a dedicated device on their local network. It wraps the v2 client-side tool with:
- **Durable storage.** PostgreSQL or SQLite on the filesystem, replacing browser-bound persistence. Proper backups, proper migrations.
- **Scheduled data capture.** Automated reminders to patients (email/SMS), scheduled assessment links, longitudinal study protocols that run unattended.
- **Integration hooks.** Plugin-based integrations with external systems:
  - EHR systems (HL7 FHIR, athenahealth API) for pulling patient demographics and pushing results.
  - Survey platforms (Qualtrics, REDCap) for bi-directional data sync.
  - Health data APIs (Apple Health, Fitbit, Garmin) for contextual data alongside cognitive assessments.
  - Notification services (email, SMS, push) for patient communication.
- **Plugin ecosystem.** A well-defined plugin interface (built on v2.5's task/questionnaire plugin architecture) extended to include integration plugins, data transformation plugins, and custom reporting plugins.
- **Local-first, server-optional.** The v2 client-side tool continues to work without the server. The server adds capabilities but is not a dependency. If the server is down, assessments still run in the browser; data syncs when the server is back.

**What v3 is not.** A cloud service. A multi-user SaaS platform. Something that requires DevOps to operate. The practitioner installs it like any other application, configures integrations through a web UI, and it runs in the background.

**What v2 does to prepare for v3:**
- Module decomposition (v2.0) produces importable ES modules that v3's server can consume.
- SQLite schema (v2.3) becomes the data contract between client and server.
- Plugin interfaces (v2.5) define the extension model that v3's integration plugins build on.
- JSON export format (all versions) remains the universal interchange format.

---

## Version Relationship Summary

```
v1    Single HTML file. Client-side. JSON export/import. Personal tool.
       │
       │  Signal: development friction, need for tests, want for offline PWA
       ▼
v2.0  Module decomposition. Vite build. IndexedDB. PWA. Test suite.
       │  Still ships as static files. No server.
       │
       │  Signal: synthetic norms feel wrong, practice effects uncorrected
       ▼
v2.1  Better norms. Practice effect correction. Trajectory modeling.
       │  Scoring gets smarter. Data model unchanged.
       │
       │  Signal: reports need to go places, cross-patient insight wanted
       ▼
v2.2  PDF export. Cross-patient comparison. Enhanced condition-specific logic.
       │  Reports become a clinical communication tool.
       │
       │  Signal: data too valuable to lose, want to query accumulated results
       ▼
v2.3  SQLite/WASM local database. Automated backup. Query interface.
       │  Data is durable, portable, and queryable. Still no server.
       │
       │  Signal: want automated screening, pattern recognition across patients
       ▼
v2.4  Client-side ML screening. Cognitive profile templates. Automated flags.
       │  The tool starts thinking alongside the practitioner.
       │
       │  Signal: maturity — need extensibility, languages, long-term stability
       ▼
v2.5  Plugin architecture. Multi-language. Accessibility. Self-maintenance docs.
       │  The tool is done as a standalone client. Ready for v3 if wanted.
       │
       ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌ ╌  (v3 boundary)
       │
       │  Signal: want EHR integration, scheduled assessments, always-on service
       ▼
v3    Local server. Home Assistant-style. Integrations. Plugins. Automation.
       Personal infrastructure, not cloud infrastructure.
```

Every v2 version runs client-side. No v2 version requires a server, an account, a subscription, or an internet connection during use. The tool remains portable, private, and under the practitioner's complete control. V3 adds a server as an *enhancement*, not a *requirement*.

---

## What This Plan Does Not Cover

- **V3 architecture details.** The local server, plugin ecosystem, and integration platform are sketched here for continuity but will be specified in V3-PLAN.md when the time comes.
- **Regulatory compliance (HIPAA, SOC 2).** A personal tool on a personal laptop does not require HIPAA infrastructure. The practitioner is responsible for the physical and logical security of their own device. If the tool ever operates in a covered-entity context, compliance is an organizational concern, not a software feature.
- **Clinical validation studies.** The ML classifier (v2.4) should ideally be validated in a clinical study. That is a research protocol, not a software deliverable.
- **Content authoring.** Everyday activity examples, questionnaire interpretive text, condition-specific summaries, and cognitive profile templates require clinical expertise to write and maintain. This is a content dependency across all versions.
- **Pricing and distribution.** Whether this tool is ever distributed beyond the practitioner's own use, and under what terms, is a business decision that affects none of the technical architecture described here.
