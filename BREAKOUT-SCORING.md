# BREAKOUT SESSION: Scoring Pipeline Deep-Dive

**Breakout from:** Main Icebreaker / Kickoff
**Participants:** Dr. Sam Okafor (Psychometrician/Data Scientist), Dr. Maya Chen (Cognitive Neuroscientist)
**Scope:** Scoring pipeline architecture, synthetic normative data, statistical methodology, validity detection, RCI implementation
**Duration:** Extended working session

---

## Transcript

---

**Sam:** Let's start with the thing that scares me most — the synthetic normative data. Everything downstream depends on it. Bad norms mean every standard score, every percentile, every composite is garbage. We need to talk about what "plausible" means for each of these 12 tasks across 10 age groups and 2 sex strata. That's 240 cells of means and SDs before we even get to reliability coefficients.

**Maya:** The aging curves are where I can anchor us. The literature is fairly clear on the trajectories, even if exact values vary across studies. The Hampshire et al. 2012 large-sample study — over 44,000 participants — gives us the best empirical curves for these exact tasks. The short version: fluid reasoning tasks peak in the early-to-mid 20s and decline roughly linearly from there. Short-term memory peaks later, maybe late 20s to early 30s, with a slower decline. Verbal abilities are the most preserved — they plateau and barely budge until the 60s or 70s.

**Sam:** Good. So we need three broad trajectory families. Let me formalize this. For a given task *t*, age group *a*, and sex *s*, we need:

- μ(t, a, s) — the normative mean raw score
- σ(t, a, s) — the normative standard deviation

And globally per task:
- r_tt(t) — test-retest reliability coefficient
- The factor loading weights for domain composites

**Maya:** Before you jump to the math — let me map the 12 tasks to their trajectory families so we're working from the science, not guessing.

**Family 1 — Early peak, steeper decline (fluid/executive):**
- Spatial Planning (Tower of London analog) — heavily executive, peaks ~22-25
- Grammatical Reasoning — logical reasoning, peaks ~22-25
- Odd One Out — deductive reasoning, peaks ~22-25
- Rotations — mental rotation, peaks ~20-24, quite steep decline
- Polygons — visual processing / feature integration, peaks ~20-24

**Family 2 — Slightly later peak, moderate decline (working memory/STM):**
- Digit Span — classic WM, peaks ~25-30, moderate decline
- Spatial Span (Corsi) — visuospatial WM, peaks ~25-28
- Token Search — spatial WM/strategy, peaks ~25-30

**Family 3 — Speed-dependent, early peak, very steep decline:**
- Feature Match — processing speed, peaks ~18-22, steepest decline of all
- Double Trouble (Stroop variant) — inhibition + speed, peaks ~20-24

**Special cases:**
- Number Ladder — arithmetic/reasoning hybrid, relatively preserved, mild decline
- Paired Associates — episodic memory encoding, peaks ~25-30 but declines notably after 55

**Sam:** That's helpful. Now let me propose a parametric approach for generating the curves. Rather than hand-specifying 240 cells, I'll define each task with a peak age, a peak mean, a peak SD, and decline rate parameters. The formula for the mean at a given age midpoint:

```
μ(t, a) = μ_peak(t) × f(age_midpoint(a), peak_age(t), decline_rate(t))
```

Where `f` is a piecewise function:
- For age < peak_age: linear ramp from ~70-85% of peak (childhood/adolescence)
- For age ≥ peak_age: exponential-ish decline

Something like:

```
f(age, peak, rate) =
  if age < peak:
    0.70 + 0.30 × ((age - 6) / (peak - 6))
  else:
    exp(-rate × (age - peak))
```

That gives us a developmental ramp and a decline curve controlled by a single rate parameter.

**Maya:** The developmental ramp needs work. A 6-year-old scoring 70% of adult peak is generous for tasks like Grammatical Reasoning or Spatial Planning. Executive function develops dramatically between 6 and 12 — the prefrontal cortex is still maturing. I'd argue the ramp should be more like 40-50% at age 6 for executive tasks, but maybe 60-70% for simpler memory span tasks where the paradigm is less demanding.

**Sam:** Fair. Let me add a `dev_floor` parameter per task family:

```
f(age, peak, rate, dev_floor) =
  if age < peak:
    dev_floor + (1.0 - dev_floor) × ((age - 6) / (peak - 6))^dev_exp
  else:
    exp(-rate × (age - peak))
```

With `dev_exp` controlling the shape of the developmental curve. For executive tasks, `dev_floor = 0.40`, `dev_exp = 1.3` (slightly convex — accelerating gains in adolescence). For memory tasks, `dev_floor = 0.55`, `dev_exp = 1.0` (linear ramp).

**Maya:** That's better. And the exponential decline — the rate should vary quite a bit across tasks. Feature Match should decline fastest. Hampshire et al. showed processing speed tasks losing about 0.5-0.7 SD per decade after 25. Reasoning tasks lose maybe 0.3-0.4 SD per decade. Verbal tasks lose maybe 0.1-0.15 SD per decade.

**Sam:** Let me translate those into rate parameters. If we want a 0.5 SD loss per decade and our peak SD is, say, 3.0 with a peak mean of 12.0:

0.5 SD = 1.5 raw score points per decade → that's a 12.5% decline per decade from peak.

So `rate ≈ 0.013` per year for fast-declining tasks, `rate ≈ 0.008` for moderate, and `rate ≈ 0.003` for preserved tasks.

Let me actually just spec the full parameter table. Here's what I propose:

```
Task Parameters for Normative Curve Generation:

Task                  | peak_mean | peak_sd | peak_age | rate   | dev_floor | dev_exp | r_tt
----------------------|-----------|---------|----------|--------|-----------|---------|------
Feature Match         | 14.0      | 3.2     | 20       | 0.014  | 0.45      | 1.2     | 0.78
Double Trouble        | 13.0      | 3.5     | 22       | 0.012  | 0.42      | 1.3     | 0.74
Rotations             | 10.5      | 2.8     | 22       | 0.011  | 0.40      | 1.3     | 0.80
Polygons              | 11.0      | 2.6     | 22       | 0.010  | 0.42      | 1.2     | 0.76
Odd One Out           | 12.0      | 3.0     | 24       | 0.009  | 0.40      | 1.3     | 0.82
Spatial Planning      | 9.5       | 2.4     | 24       | 0.009  | 0.38      | 1.4     | 0.77
Grammatical Reasoning | 11.5      | 3.1     | 24       | 0.008  | 0.35      | 1.4     | 0.81
Spatial Span          | 6.8       | 1.4     | 27       | 0.007  | 0.55      | 1.0     | 0.71
Digit Span            | 7.2       | 1.5     | 28       | 0.006  | 0.58      | 1.0     | 0.73
Token Search          | 8.0       | 1.8     | 27       | 0.007  | 0.52      | 1.1     | 0.69
Paired Associates     | 8.5       | 2.0     | 28       | 0.009  | 0.50      | 1.1     | 0.65
Number Ladder         | 10.0      | 2.5     | 30       | 0.004  | 0.45      | 1.2     | 0.75
```

**Maya:** Let me react to those reliability coefficients. The test-retest values you've listed are in a reasonable range, but there are some issues. Paired Associates at 0.65 — that's actually about right. Episodic memory tasks famously have lower reliability because of massive practice effects on re-testing. But Token Search at 0.69 seems slightly low. The Creyos literature cites it around 0.72-0.75. And Odd One Out at 0.82 might be a bit generous — I'd say 0.78-0.80 is more realistic.

**Sam:** These feed directly into the Bayesian adjustment, so they matter enormously. A lower reliability means more regression to the mean. Let me revise:

```
Token Search:  r_tt = 0.73
Odd One Out:   r_tt = 0.79
```

Everything else I'll keep. The range of 0.65-0.82 is consistent with cognitive test batteries in the literature — lower than personality inventories but typical for timed performance tasks.

**Maya:** One more thing on the normative data — sex differences. They're real but task-specific. The literature consistently shows:
- Males score ~0.3-0.5 SD higher on mental rotation (Rotations, and to a lesser extent Polygons)
- Females score ~0.2-0.3 SD higher on verbal tasks (Grammatical Reasoning) and episodic memory (Paired Associates)
- Processing speed (Feature Match) shows a very slight female advantage, maybe 0.1 SD
- Most other tasks show negligible sex differences (<0.1 SD)

We can't ignore this or we'll systematically misclassify.

**Sam:** I'll add a sex offset parameter per task. Males get `+offset/2`, females get `-offset/2` on the mean (relative to the combined mean I listed). In SD units:

```
Sex Offsets (in SD units, positive = male advantage):

Feature Match:          -0.10  (slight female advantage)
Double Trouble:         -0.05  (negligible)
Rotations:              +0.45  (strong male advantage)
Polygons:               +0.30  (moderate male advantage)
Odd One Out:            +0.10  (slight male advantage)
Spatial Planning:       +0.15  (slight male advantage)
Grammatical Reasoning:  -0.25  (moderate female advantage)
Spatial Span:           +0.15  (slight male advantage)
Digit Span:             +0.05  (negligible)
Token Search:           +0.10  (slight male advantage)
Paired Associates:      -0.20  (moderate female advantage)
Number Ladder:          +0.05  (negligible)
```

So for Rotations, with peak_sd = 2.8: male mean = peak_mean + (0.45 × 2.8 / 2) = 10.5 + 0.63 = 11.13, female mean = 10.5 - 0.63 = 9.87.

**Maya:** Those offsets align with the meta-analytic literature. Voyer et al. 1995 for mental rotation, Hyde & Linn 1988 for verbal. Good.

Now, the JSON structure. How do you want to embed this?

**Sam:** Two approaches. Option A: embed the generative parameters and compute the norms at runtime. Option B: pre-compute all 240 cells and embed the lookup table. I'm strongly in favor of Option B.

**Maya:** Why not generate at runtime? Less data to store.

**Sam:** Deterministic reproducibility. The AGENTS.md directive says "same inputs, same outputs, always." If I embed the generative function, I need to guarantee the math doesn't have floating-point edge cases across browsers. If I embed the lookup table, the norms are literals. No ambiguity. Also, the lookup table is small — 240 cells × 2 values (mean, SD) = 480 numbers. That's maybe 5KB of JSON.

**Maya:** Sold. Pre-compute and embed.

**Sam:** Here's the JSON structure I'm proposing:

```json
{
  "normative_data": {
    "version": "1.0-synthetic",
    "generated": "2026-03-22",
    "methodology": "Parametric curves based on Hampshire et al. (2012) aging trajectories",
    "age_groups": [
      {"id": "6-11",  "midpoint": 8.5},
      {"id": "12-17", "midpoint": 14.5},
      {"id": "18-24", "midpoint": 21},
      {"id": "25-34", "midpoint": 29.5},
      {"id": "35-44", "midpoint": 39.5},
      {"id": "45-54", "midpoint": 49.5},
      {"id": "55-64", "midpoint": 59.5},
      {"id": "65-74", "midpoint": 69.5},
      {"id": "75-84", "midpoint": 79.5},
      {"id": "85+",   "midpoint": 89}
    ],
    "tasks": {
      "feature_match": {
        "display_name": "Feature Match",
        "timed": true,
        "reliability": 0.78,
        "validity_bounds": { "min": 0, "max": 28 },
        "norms": {
          "male":   { "6-11": [6.4, 2.9], "12-17": [9.8, 3.1], ... },
          "female": { "6-11": [6.7, 2.9], "12-17": [10.1, 3.1], ... }
        }
      },
      ...
    }
  }
}
```

Each `[mean, SD]` pair is the normative distribution for that cell. Compact, fast to look up.

**Maya:** I like the structure. The validity bounds — are those the 99th percentile empirical ceilings you mentioned?

**Sam:** Right. For each task, I need a plausible maximum score that a real human could achieve. Anything above that flags as "Potentially Invalid." For timed tasks, the bound is the theoretical maximum number of correct responses in the time window minus the fastest possible RT per trial. For untimed tasks, it's the ceiling of the adaptive staircase.

Let me spec the bounds:

```
Validity Bounds (empirical 99th percentile estimates):

Feature Match:          max = 28 (90s window, ~3s per item at peak speed)
Double Trouble:         max = 26 (max correct Stroop responses in window)
Rotations:              max = 22 (mental rotation, ~4s per item minimum)
Polygons:               max = 20
Odd One Out:            max = 24
Spatial Planning:       max = 18 (planning tasks have hard ceiling)
Grammatical Reasoning:  max = 22
Spatial Span:           max = 9 (Corsi ceiling is typically 9 ± 1)
Digit Span:             max = 9
Token Search:           max = 12
Paired Associates:      max = 12 (ceiling of pairs remembered)
Number Ladder:          max = 16
```

**Maya:** Spatial Span max of 9 is right — the Corsi literature puts the absolute ceiling at about 9 for exceptionally high-performing young adults. Digit Span similar. For the timed tasks, those bounds look reasonable but I want to flag Double Trouble specifically. The Stroop effect means even very fast responders have a floor RT on incongruent trials of about 700ms. So the max isn't just "how many can you click" — it's constrained by the interference effect. If someone scores 26 in the time window, they're either superhuman or gaming the system.

**Sam:** Good point. Double Trouble should also have an RT-based validity check. If median RT on incongruent trials < 400ms, flag as invalid regardless of score. That's below the physiological floor for a genuine Stroop response.

**Maya:** Make it 450ms. The research shows even the fastest young adults rarely go below 500ms on incongruent Stroop trials with high accuracy. 400ms would only catch the most egregious cheating. 450ms is still conservative.

**Sam:** Agreed. 450ms floor on incongruent trial median RT for Double Trouble. I'll also add a congruent-incongruent RT difference check — if the Stroop effect is < 50ms, that's suspicious. Real Stroop interference is typically 100-200ms.

---

**Sam:** Now let's nail down the scoring formulas. Starting with raw score calculation. The design doc specifies two families:

**Untimed tasks:** Raw = sum of items correct in correct problems / number of correct problems.

Actually, let me re-read that. That's an average score across correctly-completed problems. So if someone gets problems 1-5 right (with item counts 3, 4, 5, 5, 6) and misses problem 6, the raw score is (3+4+5+5+6)/5 = 4.6.

**Maya:** That's a span-style scoring approach. It captures the average difficulty level achieved, which makes sense for adaptive staircase tasks like Spatial Span and Digit Span. The "correct problems" part acts as a natural weighting — harder problems that were failed don't drag down the score.

But wait — for some untimed tasks this needs clarification. Paired Associates isn't a staircase task. It presents a set of pairs and tests recall. The raw score should just be number of pairs correctly recalled. And Token Search is spatial working memory with a specific search strategy component — its scoring is about unique tokens found without revisiting.

**Sam:** You're right. Let me differentiate:

```
RAW SCORE FORMULAS:

Staircase Tasks (highest level achieved):
  Spatial Span:  raw = max span length achieved (e.g., 3-9)
  Digit Span:    raw = max span length achieved (e.g., 3-9)

Average-Difficulty Tasks:
  Number Ladder: raw = mean(items_per_correct_problem)
  Token Search:  raw = mean(unique_tokens_found_per_round)

Recall Task:
  Paired Associates: raw = total pairs correctly recalled / total pairs presented

Timed Tasks (net score with difficulty weighting):
  raw = Σ(correct_weight × difficulty_multiplier) - Σ(incorrect_penalty × difficulty_multiplier)

  Within a fixed time window per task.

  Difficulty multipliers: Level 1 = 1.0, Level 2 = 1.5, Level 3 = 2.0
  Incorrect penalty: 0.5 × correct_weight (asymmetric to discourage guessing)
```

**Maya:** The difficulty multipliers for timed tasks — where do those come from? Hampshire et al. didn't use explicit difficulty weighting in the original CBS scoring. The raw score was just correct minus a fraction of incorrect.

**Sam:** You're right, and this is a design decision point. The original CBS scoring for timed tasks is simply: `raw = correct - (incorrect / penalty_divisor)`, with the penalty divisor varying by task (usually 2 or 3 depending on the number of response options). No difficulty weighting.

If we add difficulty weighting, we're departing from the original methodology. The upside is better discrimination at the high end — someone breezing through hard items should score higher than someone grinding easy items. The downside is we can't directly compare to published CBS norms.

**Maya:** Since our norms are synthetic anyway, we have no published norms to compare to. But I'd argue against difficulty weighting for v1 for a different reason: it adds a free parameter (the multiplier schedule) that we'd need to validate empirically. We have no data to validate it against. Keep it simple — correct minus penalty. We can always add weighting later when we have data.

**Sam:** That's a strong argument. For v1:

```
Timed Task Raw Score:
  raw = n_correct - (n_incorrect / k)

  Where k = number of response options for the task:
    Feature Match:          k = 2 (same/different)
    Double Trouble:         k = 2 (word matches color / doesn't)
    Rotations:              k = 2 (same/mirrored)
    Polygons:               k = 2 (same/different)
    Odd One Out:            k = 9 (grid of 9, one is odd)
    Spatial Planning:       k = Inf (move-based, no guessing penalty)
    Grammatical Reasoning:  k = 2 (true/false)
```

Wait — Spatial Planning is different. It's a minimum-moves problem. The score should be based on whether the problem was solved in the minimum number of moves, not speed-accuracy tradeoff.

**Maya:** Correct. Spatial Planning (Tower of London) in the CBS battery uses: problems solved in minimum moves within the time limit. So `raw = count of problems solved optimally`. No penalty for suboptimal solutions — they just don't earn the point.

**Sam:** Got it. Revised:

```
Spatial Planning:
  raw = number of problems solved in minimum moves within time limit
```

**Maya:** And for Odd One Out — the k=9 is wrong for the penalty formula. While there are 9 items in the grid, the paradigm typically presents 8 items sharing a rule and 1 odd one. It's not a 1-in-9 guess because participants can use process of elimination. The effective guessing rate is higher. In practice, the CBS scoring just uses correct minus 0 penalty for Odd One Out, because the reasoning load is so high that random guessing is ineffective anyway.

**Sam:** Fine. Let me be precise:

```
Scoring Parameters per Timed Task:

Feature Match:          raw = correct - (incorrect / 2)
Double Trouble:         raw = correct - (incorrect / 2)
Rotations:              raw = correct - (incorrect / 2)
Polygons:               raw = correct - (incorrect / 2)
Odd One Out:            raw = correct (no penalty)
Spatial Planning:       raw = problems_solved_optimally
Grammatical Reasoning:  raw = correct - (incorrect / 2)
```

**Maya:** That's clean and defensible. Matches the CBS methodology closely.

---

**Sam:** Now, standard score conversion. The formula is straightforward:

```
standard_score = 100 + 15 × ((raw - μ(t, a, s)) / σ(t, a, s))
```

Where μ and σ come from the normative lookup table for the participant's task, age group, and sex. This maps to a scale with mean=100 and SD=15, which is the Wechsler convention.

**Maya:** One nuance — age group assignment. If someone is exactly 18, they go in 18-24. If they're 17 years and 364 days, they go in 12-17. That's a massive cliff. A person who tests one day before their 18th birthday gets compared against 12-17 norms (where 14.5 is the midpoint), and a day later gets compared against 18-24 norms (midpoint 21). Their standard score could jump or drop significantly.

**Sam:** This is a real problem in neuropsych testing and there's no clean solution with binned norms. Continuous norming (fitting a smooth surface over age) would fix it, but that's substantially more complex to implement. For v1, I think we live with the bins and add a flag in the UI when someone is within 6 months of a boundary.

**Maya:** The alternative is interpolation between adjacent bins. If someone is 17.5 — midway between bin midpoints 14.5 and 21 — we linearly interpolate the normative mean and SD between the two bins. That's straightforward mathematically and eliminates the cliff.

**Sam:** I like that. Let me formalize:

```
Age-Interpolated Norms:

Given participant age A, find the two bracketing age group midpoints M_low and M_high.

weight = (A - M_low) / (M_high - M_low)

μ_interp = μ_low × (1 - weight) + μ_high × weight
σ_interp = σ_low × (1 - weight) + σ_high × weight
```

Edge cases: if A < 8.5 (below the lowest midpoint), use the 6-11 norms directly. If A > 89 (above the 85+ midpoint), use the 85+ norms directly.

**Maya:** That's elegant and costs almost nothing computationally. It also makes the system behave more like a continuous-norming approach without the complexity of fitting regression models to synthetic data.

**Sam:** Agreed. This goes in v1.

---

**Sam:** Next — the Bayesian regression-to-mean adjustment. This is the McManus (2012) methodology. The core insight: a single test observation is a noisy estimate of true ability. The more noise (lower reliability), the more the best estimate of true ability should be pulled toward the population mean. The formula:

```
adjusted_score = normative_mean + r_tt × (observed_score - normative_mean)
```

Where `r_tt` is the test-retest reliability and `normative_mean` is the age/sex-appropriate mean.

This operates on raw scores. So:

```
adjusted_raw = μ(t, a, s) + r_tt(t) × (raw - μ(t, a, s))
```

Then convert the adjusted raw to a standard score:

```
standard_score = 100 + 15 × ((adjusted_raw - μ(t, a, s)) / σ(t, a, s))
```

Which simplifies to:

```
standard_score = 100 + 15 × r_tt × ((raw - μ(t, a, s)) / σ(t, a, s))
```

So the Bayesian adjustment effectively multiplies the z-score by the reliability coefficient.

**Maya:** Let me make sure I understand the clinical implication. If someone scores 2 SD above the mean on a task with reliability 0.70, their adjusted z-score is 2 × 0.70 = 1.40. So instead of a standard score of 130, they get 121. That's a meaningful correction.

**Sam:** Right. And it's asymmetric in its clinical impact — it hurts extreme scores more than average scores. A score of 100 stays at 100 regardless of reliability. A score of 70 (−2 SD) becomes 100 + 15 × 0.70 × (−2) = 79. Pulled up by 9 points.

**Maya:** This is conservative, which is good clinically. It means we're less likely to flag someone as impaired based on a noisy measurement. But it also means genuine impairment gets partially masked. Is that the right tradeoff for a screening tool?

**Sam:** It depends on the use case. For clinical decision-making, you want to minimize false positives — telling someone they're impaired when they're not is harmful. The Bayesian adjustment does that. For research or sensitive screening where you want to catch everything, you'd use the unadjusted score. I'd propose we compute both and store both, but display the adjusted score as the primary metric and the unadjusted as supplementary.

**Maya:** That's the right call. Store both, display adjusted. And in the trend/change detection module, we should use unadjusted raw scores for the RCI — because the McManus adjustment would shrink real changes toward zero.

**Sam:** Critical point. The RCI must operate on raw scores, not adjusted scores. I'll make that explicit in the pipeline spec.

---

**Sam:** Let's specify the RCI implementation now. Reliable Change Index tells us whether a change between two test sessions is statistically meaningful or just noise. The classic Jacobson-Truax formula:

```
RCI = (X2 - X1) / SE_diff

SE_diff = SD_1 × sqrt(2) × sqrt(1 - r_tt)
```

Where SD_1 is the normative SD and r_tt is test-retest reliability. If |RCI| > z_crit, the change is meaningful.

But we have two complications: (1) practice effects make things asymmetric, and (2) we need different thresholds for baseline vs. consecutive comparisons.

**Maya:** The practice effect issue is substantial. On most cognitive tasks, people improve simply from taking the test again — they learn the interface, the timing, the strategies. The practice effect is largest between attempt 1 and attempt 2, then diminishes with subsequent attempts.

Hampshire et al. showed practice effects of 0.3-0.8 SD on the CBS tasks, depending on the task. Reasoning tasks had larger practice effects than memory span tasks. This means a "no change" participant will appear to improve, and a genuinely declining participant might appear stable.

**Sam:** Right. The asymmetric thresholds handle this. For baseline comparison (attempt N vs. attempt 1):

```
decline_threshold  = -z_crit × SE_diff + practice_effect(attempt_N)
improve_threshold  = +z_crit × SE_diff + practice_effect(attempt_N)
```

Wait, that's not quite right. Let me think about this more carefully.

The expected score at attempt N, given no real change, is:

```
E[X_N | no change] = X_1 + practice_effect(1 → N)
```

So the observed change relative to the expected change is:

```
observed_change = (X_N - X_1)
expected_change = practice_effect(1 → N)
adjusted_change = observed_change - expected_change
```

And the RCI on the adjusted change:

```
RCI = adjusted_change / SE_diff
```

For p < 0.2 two-tailed, z_crit = 1.28.

So the thresholds on the raw change score (X_N - X_1) are:

```
decline_threshold  = practice_effect(1 → N) - 1.28 × SE_diff
improve_threshold  = practice_effect(1 → N) + 1.28 × SE_diff
```

If the observed change is below the decline threshold, that's meaningful decline. Above the improvement threshold, that's meaningful improvement beyond practice effects.

**Maya:** Let me check this against the example from the design doc. Number Ladder, 2nd attempt baseline comparison: decline threshold −0.77, improvement +0.77. That's symmetric around zero, which means the practice effect for attempt 2 is approximately zero for Number Ladder — or the thresholds are pre-adjusted to be centered. Hmm, actually symmetric thresholds imply the practice effect is folded into the center point.

**Sam:** Let me re-derive from the example. If decline = −0.77 and improve = +0.77, and these are symmetric:

```
midpoint = (−0.77 + 0.77) / 2 = 0
half_width = 0.77

half_width = z_crit × SE_diff = 1.28 × SE_diff
SE_diff = 0.77 / 1.28 = 0.602

SE_diff = SD × sqrt(2) × sqrt(1 - r_tt)
0.602 = SD × sqrt(2) × sqrt(1 - 0.75)   [Number Ladder r_tt = 0.75]
0.602 = SD × 1.414 × 0.500
0.602 = SD × 0.707
SD = 0.851
```

Hmm, that gives an implausibly low SD for Number Ladder. Let me check — Number Ladder peak SD is 2.5 in our table. That would give:

```
SE_diff = 2.5 × 1.414 × 0.500 = 1.768
half_width = 1.28 × 1.768 = 2.26
```

So thresholds would be ±2.26, not ±0.77. The design doc thresholds are much tighter. This implies the scoring units are different — maybe the raw score for Number Ladder is normalized or uses a different scale.

**Maya:** The discrepancy is probably about what "raw score" means in practice. The CBS platform likely operates on a finer-grained internal score than the display score. Or the SE_diff is computed from empirical test-retest data, not from the normative SD directly.

**Sam:** Good point. The correct SE_diff should come from the empirical standard deviation of test-retest difference scores, not derived from the normative SD and reliability. Let me re-specify:

```
SE_diff = SD_diff / sqrt(2)

Where SD_diff is the empirical standard deviation of (X_retest - X_test)
in a test-retest sample.

Alternatively, from reliability:
SE_diff = SD_normative × sqrt(2 × (1 - r_tt))
```

These should give the same answer if r_tt is computed correctly. But if the raw score scale varies (e.g., Number Ladder raw scores range from 2-16 with SD ~2.5), the thresholds should be in those same units.

Given our synthetic data situation, we'll compute SE_diff from the normative SD and reliability, then derive thresholds. The design doc thresholds were from empirical data we don't have, so ours will differ. That's acceptable — what matters is the methodology is correct.

**Maya:** Agreed. And the practice effects — we need to model those per task and per attempt number. The literature suggests a logarithmic practice curve:

```
practice_effect(attempt_N) = PE_max × log(N) / log(N_asymptote)
```

Where PE_max is the maximum practice effect (in raw score units) and N_asymptote is the attempt number where practice effects plateau (typically 4-6 for cognitive tasks).

**Sam:** Let me specify practice effect parameters per task:

```
Practice Effect Parameters (in raw score units):

Task                  | PE_max | N_asymptote
----------------------|--------|------------
Feature Match         | 2.0    | 5
Double Trouble        | 1.5    | 4
Rotations             | 1.8    | 5
Polygons              | 1.5    | 4
Odd One Out           | 2.2    | 5
Spatial Planning      | 2.5    | 6
Grammatical Reasoning | 1.8    | 5
Spatial Span          | 0.5    | 3
Digit Span            | 0.4    | 3
Token Search          | 1.0    | 4
Paired Associates     | 0.8    | 3
Number Ladder         | 1.2    | 4
```

Memory span tasks have small practice effects — there's not much strategy to learn on Digit Span. Reasoning and planning tasks have larger effects — people genuinely learn better approaches.

**Maya:** Those magnitudes are consistent with the literature. Spatial Planning having the largest practice effect makes sense — the Tower of London is notoriously learnable. First-time test-takers often don't understand the look-ahead strategy, and by the 3rd attempt they've internalized it.

The one I'd push back on is Feature Match at 2.0. Feature Match is a speed task — it's largely about perceptual processing speed, which doesn't "learn" much. I'd drop it to 1.2-1.5. The improvement people show on Feature Match retests is mostly reduced test anxiety and interface familiarity, not genuine skill acquisition.

**Sam:** Revised: Feature Match PE_max = 1.3. Good catch.

---

**Sam:** Now the consecutive comparison thresholds. For comparing attempt N to attempt N-1, the practice effect between adjacent attempts is:

```
PE_consecutive(N) = practice_effect(N) - practice_effect(N-1)
              = PE_max × (log(N) - log(N-1)) / log(N_asymptote)
              = PE_max × log(N / (N-1)) / log(N_asymptote)
```

For large N, this approaches zero — consecutive practice effects wash out. That's why the design doc says consecutive thresholds are "approximately symmetric."

For attempt 2 vs. 1: PE = PE_max × log(2) / log(N_asymptote), which for most tasks is about 40-50% of PE_max. Significant.

For attempt 5 vs. 4: PE = PE_max × log(5/4) / log(N_asymptote), which is about 12-15% of PE_max. Small.

For attempt 10 vs. 9: PE = PE_max × log(10/9) / log(N_asymptote), which is about 6-7% of PE_max. Negligible.

**Maya:** This matches clinical intuition. The first couple of retests show real practice gains, then it stabilizes. By attempt 5 or 6, any change is either real or noise.

**Sam:** Let me verify with the design doc's 10th attempt baseline comparison for Number Ladder: decline −0.44, improvement +1.07. The midpoint is (+1.07 − 0.44) / 2 = 0.315, and the half-width is (1.07 + 0.44) / 2 = 0.755.

The midpoint of 0.315 represents the expected practice effect from attempt 1 to attempt 10. Using our formula:

```
PE(10) = 1.2 × log(10) / log(4) = 1.2 × 2.303 / 1.386 = 1.2 × 1.661 = 1.99
```

That gives a midpoint of about 2.0, not 0.315. The scale mismatch again — the design doc is operating on a different raw score scale than our parameters.

Here's what I think is happening: the CBS platform normalizes raw scores internally before computing RCI. Their "raw score" for RCI purposes is probably already a z-score or similar transform. For our implementation, we'll use our own raw scores consistently and the math will work out. The absolute threshold values will differ from the CBS reference, but the methodology will be sound.

**Maya:** That's the right approach. We can't reverse-engineer their internal scaling from two data points. As long as our pipeline is internally consistent — same raw score units flowing through norms, RCI, and composites — it'll produce valid results.

**Sam:** Agreed. Let me write the complete RCI spec:

```
RELIABLE CHANGE INDEX SPECIFICATION:

Inputs:
  X_current:  current raw score
  X_reference: reference raw score (baseline or previous)
  attempt_current: attempt number of current test
  attempt_reference: attempt number of reference test
  task: task identifier

Computed:
  σ = σ(task, age, sex)           [normative SD, interpolated for age]
  r = r_tt(task)                   [test-retest reliability]
  SE_diff = σ × sqrt(2 × (1 - r)) [standard error of difference]

  For baseline comparison (reference = attempt 1):
    PE = PE_max(task) × min(log(attempt_current) / log(N_asymptote(task)), 1.0)

  For consecutive comparison:
    PE = PE_max(task) × min(
      (log(attempt_current) - log(attempt_reference)) / log(N_asymptote(task)),
      1.0
    ) ... actually, let me clamp this differently.

    PE = practice_effect(attempt_current) - practice_effect(attempt_reference)
    where practice_effect(n) = PE_max × min(log(n) / log(N_asymptote), 1.0)

  Thresholds (p < 0.2 two-tailed, z_crit = 1.28):
    decline_threshold  = PE - 1.28 × SE_diff
    improve_threshold  = PE + 1.28 × SE_diff

  Classification:
    change = X_current - X_reference
    if change < decline_threshold:  "Meaningful Decline"
    if change > improve_threshold:  "Meaningful Improvement"
    else:                           "No Meaningful Change"
```

**Maya:** The `min(..., 1.0)` clamp on the log ratio — that ensures PE never exceeds PE_max, correct?

**Sam:** Right. Once the attempt number exceeds N_asymptote, the practice effect is capped at PE_max. So for Number Ladder with N_asymptote=4, attempts 4+ all have the same PE_max = 1.2.

**Maya:** One more consideration. The p < 0.2 threshold — that's quite liberal. In traditional neuropsych, the standard is p < 0.05 (z_crit = 1.96). Why the relaxed threshold?

**Sam:** It's a deliberate design choice for a screening tool. At p < 0.05, you need a change of nearly 2 SE_diff to flag as meaningful. For tasks with low reliability, that SE_diff is large, meaning only massive changes get flagged. You'd miss clinically relevant decline. At p < 0.2, you cast a wider net — more false positives but fewer missed declines. For a screening context where the cost of missing decline (missed concussion recovery issue, missed early dementia) outweighs the cost of a false alarm (patient gets a retest), the liberal threshold is appropriate.

**Maya:** The argument holds for decline detection. But for improvement — do we want the same liberal threshold? Flagging marginal improvement as "meaningful" could give false hope.

**Sam:** Valid concern. We could use asymmetric z_crit: 1.28 for decline, 1.645 for improvement (p < 0.10 one-tailed). That makes us more sensitive to decline and more conservative about improvement.

**Maya:** I like that asymmetry. It aligns with clinical priorities — catching decline is more important than confirming improvement.

**Sam:** Updated:

```
z_crit_decline  = 1.28   (p < 0.10 one-tailed)
z_crit_improve  = 1.645  (p < 0.05 one-tailed)

decline_threshold = PE - 1.28 × SE_diff
improve_threshold = PE + 1.645 × SE_diff
```

---

**Sam:** Domain composites. The Hampshire et al. (2012) three-factor model identified:

1. **Short-Term Memory (STM):** Spatial Span, Digit Span, (and some cross-loading from Token Search, Paired Associates)
2. **Reasoning:** Odd One Out, Spatial Planning, Grammatical Reasoning, (cross-loading from Rotations)
3. **Verbal:** Grammatical Reasoning, Double Trouble, (with some unique variance)

Wait — I'm conflating the Hampshire factors with the typical neuropsych domain breakdown. Maya, what are the actual factor loadings from Hampshire et al.?

**Maya:** The Hampshire et al. 2012 factor analysis identified three factors from the CBS battery, but the labeling is important. Their three factors were:

1. **Short-Term Memory (STM):** Highest loadings from Digit Span, Spatial Span. Moderate loadings from Paired Associates and Token Search. These tasks all require maintaining and manipulating information over brief delays.

2. **Reasoning:** Highest loadings from Odd One Out (deductive reasoning), Spatial Planning (planning/executive), Grammatical Reasoning (logical reasoning). Moderate loading from Rotations (spatial reasoning). These tasks involve rule discovery, logical operations, and multi-step planning.

3. **Verbal:** This factor was more specific to language-loaded tasks. Grammatical Reasoning cross-loaded here (it's both reasoning AND verbal). Double Trouble loaded primarily here due to the verbal interference component. Color-Word Remapping (which we don't have) also loaded here.

The problem is that our 12-task battery doesn't perfectly map to their factor structure because the task set has evolved. Let me give you the best approximation from published loadings:

```
Factor Loadings (approximate, from Hampshire et al. 2012):

                        STM    Reasoning   Verbal
Spatial Span           0.72    0.15        0.08
Digit Span             0.68    0.12        0.18
Token Search           0.58    0.22        0.05
Paired Associates      0.55    0.10        0.12
Odd One Out            0.10    0.75        0.10
Spatial Planning       0.18    0.68        0.05
Grammatical Reasoning  0.12    0.52        0.48
Rotations              0.15    0.55        0.03
Polygons               0.20    0.45        0.08
Feature Match          0.25    0.30        0.15
Double Trouble         0.08    0.18        0.65
Number Ladder          0.22    0.48        0.20
```

These are approximate — the actual published loadings vary by the extraction method (PCA vs. PAF) and rotation (varimax vs. promax). I've aimed for values consistent with the promax rotation which allows correlated factors, which is more realistic for cognitive abilities.

**Sam:** Thanks. So the composite calculation for each domain is a weighted z-score:

```
For domain D with tasks T1, T2, ..., Tn:

Z_Ti = (raw_Ti - μ(Ti, age, sex)) / σ(Ti, age, sex)

Domain_D = Σ(loading_Di × Z_Ti) / Σ(loading_Di)

where loading_Di is the factor loading of task Ti on domain D.
```

The normalization by the sum of loadings makes it a weighted average, keeping it on the z-score scale.

**Maya:** Two refinements. First, tasks flagged as invalid should be excluded from the composite. Second, should we use ALL tasks in each composite or only tasks above some loading threshold? Including Feature Match (loading 0.30) in the Reasoning composite adds more noise than signal.

**Sam:** Good question. Standard practice in factor-score estimation is to either use all variables (regression method) or threshold at a loading of ~0.30-0.40 (simplified method). For v1, I'd threshold at 0.40 to keep it clean:

```
Effective Domain Compositions (loading ≥ 0.40):

STM Domain:
  Spatial Span (0.72), Digit Span (0.68), Token Search (0.58), Paired Associates (0.55)

Reasoning Domain:
  Odd One Out (0.75), Spatial Planning (0.68), Rotations (0.55),
  Grammatical Reasoning (0.52), Number Ladder (0.48), Polygons (0.45)

Verbal Domain:
  Double Trouble (0.65), Grammatical Reasoning (0.48)
```

**Maya:** The Verbal domain is thin — only two tasks, and one of them (Grammatical Reasoning) is shared with Reasoning. That makes the Verbal composite unreliable and highly correlated with Reasoning. We should either:

(a) Accept it's a weak domain and flag its confidence interval as wider, or
(b) Drop the Verbal domain and go with a two-factor model (STM + Reasoning) for v1.

**Sam:** I'd advocate for (a) — keep it but mark it as provisional. Two reasons: clinically, the STM vs. Reasoning vs. Verbal distinction maps to common clinical questions ("Is this a memory problem or a reasoning problem or a language problem?"). Dropping Verbal loses that. And we can explicitly compute and display the composite reliability, which for Verbal will be low, making it clear the estimate is noisy.

**Maya:** Fair. Let's keep three domains. But the reporting should clearly indicate the relative confidence in each composite. The STM composite with 4 tasks and high loadings will be much more reliable than the Verbal composite with 2 tasks and a cross-loading.

**Sam:** I'll compute composite reliability using the Mosier formula for weighted composites:

```
ρ_composite = (Σ w_i² × r_i + 2 × Σ Σ w_i × w_j × r_ij) / (Σ w_i)²
```

Where w_i are the loading weights, r_i are task reliabilities, and r_ij are inter-task correlations. We'll need to estimate inter-task correlations from the factor model — tasks sharing a factor are correlated.

For the rough estimate:

```
STM composite reliability: ~0.82 (4 tasks, moderate-high loadings)
Reasoning composite reliability: ~0.88 (6 tasks, high loadings)
Verbal composite reliability: ~0.62 (2 tasks, one cross-loading)
```

**Maya:** Those estimates are reasonable. The Verbal composite at 0.62 is below the usual 0.70 threshold for clinical use. We should display that alongside the composite score.

---

**Sam:** Percentile conversion. The pipeline spec says percentiles should be displayed as a range, with width equal to the SEM, rendered as a shaded band under a bell curve.

The percentile for an adjusted standard score S:

```
percentile = Φ((S - 100) / 15) × 100
```

Where Φ is the standard normal CDF. For S = 115, that's Φ(1.0) = 84.1st percentile.

The SEM-based range:

```
SEM = 15 × sqrt(1 - r_tt)

percentile_low  = Φ((S - SEM - 100) / 15) × 100
percentile_high = Φ((S + SEM - 100) / 15) × 100
```

This gives a confidence band around the percentile. For a score of 115 with reliability 0.75:

```
SEM = 15 × sqrt(0.25) = 7.5
percentile_low  = Φ((115 - 7.5 - 100) / 15) = Φ(0.5) = 69.1
percentile_high = Φ((115 + 7.5 - 100) / 15) = Φ(1.5) = 93.3
```

So displayed as "84th percentile (69th - 93rd)."

**Maya:** That's a wide band — 69th to 93rd. Is that typical?

**Sam:** It is. Single cognitive test scores are noisy. A 24-percentile-point confidence band is realistic for a task with reliability 0.75. This is why neuropsychologists don't interpret single scores in isolation — they look at patterns across tasks. It's also why the Bayesian adjustment exists: to partially account for this noise.

**Maya:** This is actually valuable for patient communication. Showing the band makes it viscerally clear that "your score is 115" doesn't mean you're exactly at the 84th percentile. It means you're somewhere in a range. The visualization of the shaded band under the bell curve will communicate this better than a number.

**Sam:** The SEM-based confidence band is at the 68% confidence level (±1 SEM). Should we use ±1.96 SEM for 95% confidence? That would be the more standard clinical convention.

**Maya:** For a screening tool where non-specialists will see the results, the 68% band is actually better. The 95% band would be enormous and alarming — it would span from like 20th to 98th percentile for low-reliability tasks. That communicates "we know nothing" rather than "there's some uncertainty." The 68% band communicates "here's the most likely range" and is more actionable.

**Sam:** Agreed. ±1 SEM, 68% confidence band. We'll note the confidence level in the report.

---

**Sam:** Score classification. The design doc specifies:
- Above Average: ≥113
- Average: 88-112
- Below Average: ≤87

That's ±0.87 SD from the mean. Unusual cutoff — the Wechsler system uses ±1 SD (85/115). Why 88/113?

**Maya:** The 88/113 boundaries correspond to approximately the 20th and 80th percentiles. The middle 60% is "Average." This is more conservative than the ±1 SD convention — it means you need to be more extreme before being classified as non-average. For a screening tool, this is actually sensible: it reduces the rate of alarming classifications from noise.

But I want to flag a limitation — having only three categories is coarse. Clinical neuropsych typically uses 7 categories:

```
Exceptionally Low:  ≤ 69  (≤ 2nd percentile)
Below Average:      70-84 (3rd-14th)
Low Average:        85-99 (15th-49th)
Average:            100   (50th)
High Average:       101-115 (51st-85th)
Above Average:      116-130 (86th-97th)
Exceptionally High: ≥ 131 (≥ 98th)
```

For v1, three categories is fine. But the underlying data should support finer classification if we expand later.

**Sam:** The classification is just a display mapping — the standard score is stored regardless. We can add finer categories anytime. For v1, let me adjust the boundaries to be cleaner:

```
Classification System (v1):

Below Average:  ≤ 87  (≤ ~19th percentile, > -0.87 SD)
Average:        88-112 (~20th-79th percentile)
Above Average:  ≥ 113 (≥ ~80th percentile, > +0.87 SD)
```

Actually, I'll keep the design doc boundaries as-is. They work.

---

**Sam:** Let's talk about validity detection edge cases. The basic check is: if raw score > validity_bound, flag as "Potentially Invalid." But there are subtler cases.

**Maya:** Here are the edge cases I see:

1. **Suspiciously fast responses across all trials.** Someone mashing a button. Even if their score is within bounds, if their mean RT is below some physiological floor, the data is junk.

2. **Zero variance in response times.** Automation/scripting. A real human has RT variability; a bot doesn't.

3. **Patterned responses.** Alternating left-right on Feature Match, for instance. This would produce a score near chance, which might be within bounds, but the pattern is non-random.

4. **Score-RT dissociation.** Very high score with very low RT on tasks where accuracy and speed typically trade off. If someone is both faster and more accurate than the 99th percentile, that's suspicious.

**Sam:** For v1, I think we implement:

1. **Per-task max score check** — already specified.
2. **Global minimum RT check** — if median RT across all trials < 200ms for any task, flag. No human can perceive a stimulus and respond in < 200ms.
3. **Double Trouble specific checks** — incongruent median RT < 450ms or Stroop effect < 50ms.

Cases 2-4 from your list are real but harder to implement and less common in a personal-use tool. We can add them in v2.

**Maya:** The 200ms global floor — that should be per task. For Feature Match (simple same/different), the fastest legitimate RTs might be 300-400ms. For Spatial Planning (multi-step reasoning), even the fastest responders need 2-3 seconds per trial. A single task-level RT floor:

```
Minimum Median RT Thresholds (ms):

Feature Match:          300
Double Trouble:         400  (plus Stroop-specific checks)
Rotations:              500
Polygons:               500
Odd One Out:            800
Spatial Planning:       2000
Grammatical Reasoning:  600
```

Untimed tasks don't get RT checks because the pacing is different — participants can take as long as they want.

**Sam:** Good refinement. I'll add these to the validity detection spec. One more check — I want to flag scores of 0 or negative (from the penalty formula) as "Task Not Completed" rather than "Potentially Invalid." A score of 0 might just mean the participant didn't understand the task or gave up. That's different from cheating.

**Maya:** Agreed. Three validity states:

```
"Valid"                 — all checks pass
"Task Not Completed"    — score ≤ 0 or insufficient trials attempted
"Potentially Invalid"   — exceeds bounds or fails RT checks
```

Both "Not Completed" and "Potentially Invalid" exclude the task from domain composites.

---

**Sam:** Let me now pull this all together into the complete pipeline specification, end to end.

```
COMPLETE SCORING PIPELINE (v1):

Step 1: Raw Score Calculation
  - Staircase tasks: max span achieved
  - Average-difficulty tasks: mean score per correct problem
  - Recall tasks: proportion correct
  - Timed tasks: correct - (incorrect / k), where k varies by task
  - Spatial Planning: problems solved optimally

Step 2: Validity Detection
  - Check raw score against validity bounds
  - Check score > 0 and sufficient trials
  - Check median RT against task-specific minimums
  - Double Trouble: check Stroop RT and effect size
  - Output: "Valid", "Not Completed", or "Potentially Invalid"
  - Invalid/Not Completed tasks excluded from Steps 3-7

Step 3: Age-Interpolated Normative Lookup
  - Find bracketing age group midpoints
  - Linear interpolation of μ and σ between bins
  - Filter by sex

Step 4: Bayesian Regression-to-Mean Adjustment
  - adjusted_raw = μ + r_tt × (raw - μ)
  - Compute on raw score, store both raw and adjusted

Step 5: Standard Score Conversion
  - standard_score = 100 + 15 × ((adjusted_raw - μ) / σ)
  - Equivalently: 100 + 15 × r_tt × z_raw

Step 6: Percentile Conversion with Confidence Band
  - percentile = Φ(z_adjusted) × 100
  - SEM = 15 × sqrt(1 - r_tt)
  - Band: Φ((S ± SEM - 100) / 15) × 100

Step 7: Score Classification
  - Below Average: S ≤ 87
  - Average: 88 ≤ S ≤ 112
  - Above Average: S ≥ 113

Step 8: Domain Composite Calculation
  - For each valid task: Z = (raw - μ) / σ
  - For each domain: weighted mean of Z, using factor loadings ≥ 0.40
  - Convert composite Z to standard score: 100 + 15 × Z_composite
  - Compute composite reliability via Mosier formula

Step 9: Reliable Change Index (if prior data exists)
  - Compute SE_diff from normative σ and r_tt
  - Compute practice effect from attempt numbers
  - Apply asymmetric z_crit (1.28 decline, 1.645 improvement)
  - Classify as Decline / No Change / Improvement
  - Operate on RAW scores, not adjusted scores
```

**Maya:** One issue with Step 8 — you're computing Z from raw scores (not adjusted), but Steps 4-5 compute the standard score from adjusted scores. Is that intentional?

**Sam:** Yes. The domain composite uses unadjusted z-scores because the factor loadings were derived from unadjusted data. If we used Bayesian-adjusted scores for the composite, we'd be double-shrinking — once per task via the Bayesian adjustment, then again at the composite level via the weighted averaging. The composite itself provides a form of regression to the mean through aggregation.

**Maya:** That's a good argument. But it creates an inconsistency — the individual task standard score is Bayesian-adjusted, but the domain composite is built from unadjusted z-scores. A clinician might notice that a task's standard score doesn't match its contribution to the composite.

**Sam:** You're right, and this is a genuine design tension. Let me think about this...

The cleanest approach: compute domain composites from the same adjusted z-scores used for individual task scores. The "double-shrinking" concern is real but small in practice — the composite aggregation shrinks less than Bayesian adjustment because it's a weighted average of multiple scores, not a single-score adjustment. And consistency is worth more than a small statistical purity gain.

Revised Step 8:

```
Step 8: Domain Composite Calculation
  - For each valid task: Z_adj = r_tt × (raw - μ) / σ  [same as individual adjusted z]
  - For each domain: Z_composite = Σ(loading × Z_adj) / Σ(loading)
  - Standard score: 100 + 15 × Z_composite
```

**Maya:** That's cleaner. Now the composite is directly interpretable as the weighted average of the individual adjusted z-scores. No hidden inconsistencies.

---

**Sam:** One thing we haven't addressed — the standard normal CDF function (Φ) for percentile calculation. In a single HTML file, we can't import scipy. We need a JavaScript implementation.

The Abramowitz & Stegun approximation is accurate to ~10^-7:

```javascript
function normalCDF(x) {
  const a1 = 0.254829592;
  const a2 = -0.284496736;
  const a3 = 1.421413741;
  const a4 = -1.453152027;
  const a5 = 1.061405429;
  const p = 0.3275911;

  const sign = x < 0 ? -1 : 1;
  x = Math.abs(x) / Math.sqrt(2);
  const t = 1.0 / (1.0 + p * x);
  const y = 1.0 - (((((a5 * t + a4) * t) + a3) * t + a2) * t + a1) * t * Math.exp(-x * x);

  return 0.5 * (1.0 + sign * y);
}
```

This is a standard Horner-form polynomial approximation. Deterministic, no dependencies, fast.

**Maya:** How much error does that introduce?

**Sam:** Maximum absolute error of about 1.5 × 10^-7. For our purposes — converting z-scores to percentiles — the error is negligible. A z-score of 2.0 gives a percentile of 97.7250, and the approximation gives 97.7250. We'd need to be at z=5 or beyond before the error even shows up at the first decimal place, and no one scores z=5 on a cognitive test.

---

**Sam:** Let me now specify the full JSON data structure that will be embedded in the HTML file. This is the complete normative dataset plus all parameters.

```json
{
  "scoring_config": {
    "version": "1.0-synthetic",
    "methodology": "Parametric curves from Hampshire et al. (2012) aging trajectories",
    "standard_score": { "mean": 100, "sd": 15 },
    "classification": {
      "below_average": { "max": 87 },
      "average": { "min": 88, "max": 112 },
      "above_average": { "min": 113 }
    },
    "rci": {
      "z_crit_decline": 1.28,
      "z_crit_improve": 1.645
    },
    "confidence_band": {
      "level": 0.68,
      "description": "±1 SEM"
    }
  },

  "age_groups": [
    { "id": "6-11",  "min": 6,  "max": 11, "midpoint": 8.5 },
    { "id": "12-17", "min": 12, "max": 17, "midpoint": 14.5 },
    { "id": "18-24", "min": 18, "max": 24, "midpoint": 21 },
    { "id": "25-34", "min": 25, "max": 34, "midpoint": 29.5 },
    { "id": "35-44", "min": 35, "max": 44, "midpoint": 39.5 },
    { "id": "45-54", "min": 45, "max": 54, "midpoint": 49.5 },
    { "id": "55-64", "min": 55, "max": 64, "midpoint": 59.5 },
    { "id": "65-74", "min": 65, "max": 74, "midpoint": 69.5 },
    { "id": "75-84", "min": 75, "max": 84, "midpoint": 79.5 },
    { "id": "85+",   "min": 85, "max": 120, "midpoint": 89 }
  ],

  "domains": {
    "stm": {
      "display_name": "Short-Term Memory",
      "tasks": {
        "spatial_span": 0.72,
        "digit_span": 0.68,
        "token_search": 0.58,
        "paired_associates": 0.55
      },
      "estimated_reliability": 0.82
    },
    "reasoning": {
      "display_name": "Reasoning",
      "tasks": {
        "odd_one_out": 0.75,
        "spatial_planning": 0.68,
        "rotations": 0.55,
        "grammatical_reasoning": 0.52,
        "number_ladder": 0.48,
        "polygons": 0.45
      },
      "estimated_reliability": 0.88
    },
    "verbal": {
      "display_name": "Verbal",
      "tasks": {
        "double_trouble": 0.65,
        "grammatical_reasoning": 0.48
      },
      "estimated_reliability": 0.62
    }
  },

  "tasks": {
    "feature_match": {
      "display_name": "Feature Match",
      "timed": true,
      "scoring": "correct - incorrect/2",
      "reliability": 0.78,
      "validity": {
        "max_score": 28,
        "min_median_rt_ms": 300
      },
      "practice_effect": { "pe_max": 1.3, "n_asymptote": 5 },
      "norms": {
        "male": {
          "6-11":  [6.7, 2.9], "12-17": [10.3, 3.1], "18-24": [14.3, 3.2],
          "25-34": [13.8, 3.1], "35-44": [12.7, 3.1], "45-54": [11.4, 3.0],
          "55-64": [10.1, 2.9], "65-74": [8.8, 2.8], "75-84": [7.5, 2.7],
          "85+":   [6.3, 2.6]
        },
        "female": {
          "6-11":  [7.0, 2.9], "12-17": [10.6, 3.1], "18-24": [14.6, 3.2],
          "25-34": [14.1, 3.1], "35-44": [13.0, 3.1], "45-54": [11.7, 3.0],
          "55-64": [10.4, 2.9], "65-74": [9.1, 2.8], "75-84": [7.8, 2.7],
          "85+":   [6.6, 2.6]
        }
      }
    },
    "double_trouble": {
      "display_name": "Double Trouble",
      "timed": true,
      "scoring": "correct - incorrect/2",
      "reliability": 0.74,
      "validity": {
        "max_score": 26,
        "min_median_rt_ms": 400,
        "stroop_min_incongruent_rt_ms": 450,
        "stroop_min_effect_ms": 50
      },
      "practice_effect": { "pe_max": 1.5, "n_asymptote": 4 },
      "norms": {
        "male": {
          "6-11":  [5.4, 3.2], "12-17": [8.8, 3.4], "18-24": [13.1, 3.5],
          "25-34": [12.7, 3.4], "35-44": [11.8, 3.4], "45-54": [10.8, 3.3],
          "55-64": [9.7, 3.2], "65-74": [8.6, 3.1], "75-84": [7.5, 3.0],
          "85+":   [6.4, 2.9]
        },
        "female": {
          "6-11":  [5.6, 3.2], "12-17": [9.0, 3.4], "18-24": [13.3, 3.5],
          "25-34": [12.9, 3.4], "35-44": [12.0, 3.4], "45-54": [11.0, 3.3],
          "55-64": [9.9, 3.2], "65-74": [8.8, 3.1], "75-84": [7.7, 3.0],
          "85+":   [6.6, 2.9]
        }
      }
    },
    "rotations": {
      "display_name": "Rotations",
      "timed": true,
      "scoring": "correct - incorrect/2",
      "reliability": 0.80,
      "validity": {
        "max_score": 22,
        "min_median_rt_ms": 500
      },
      "practice_effect": { "pe_max": 1.8, "n_asymptote": 5 },
      "norms": {
        "male": {
          "6-11":  [4.8, 2.5], "12-17": [7.6, 2.7], "18-24": [11.1, 2.8],
          "25-34": [10.7, 2.7], "35-44": [10.0, 2.7], "45-54": [9.2, 2.6],
          "55-64": [8.3, 2.5], "65-74": [7.4, 2.5], "75-84": [6.5, 2.4],
          "85+":   [5.6, 2.3]
        },
        "female": {
          "6-11":  [3.5, 2.5], "12-17": [6.3, 2.7], "18-24": [9.8, 2.8],
          "25-34": [9.4, 2.7], "35-44": [8.7, 2.7], "45-54": [7.9, 2.6],
          "55-64": [7.0, 2.5], "65-74": [6.1, 2.5], "75-84": [5.2, 2.4],
          "85+":   [4.3, 2.3]
        }
      }
    },
    "polygons": {
      "display_name": "Polygons",
      "timed": true,
      "scoring": "correct - incorrect/2",
      "reliability": 0.76,
      "validity": {
        "max_score": 20,
        "min_median_rt_ms": 500
      },
      "practice_effect": { "pe_max": 1.5, "n_asymptote": 4 },
      "norms": {
        "male": {
          "6-11":  [5.1, 2.4], "12-17": [7.9, 2.5], "18-24": [11.8, 2.6],
          "25-34": [11.4, 2.6], "35-44": [10.7, 2.5], "45-54": [9.9, 2.5],
          "55-64": [9.0, 2.4], "65-74": [8.1, 2.4], "75-84": [7.2, 2.3],
          "85+":   [6.3, 2.2]
        },
        "female": {
          "6-11":  [4.3, 2.4], "12-17": [7.1, 2.5], "18-24": [11.0, 2.6],
          "25-34": [10.6, 2.6], "35-44": [9.9, 2.5], "45-54": [9.1, 2.5],
          "55-64": [8.2, 2.4], "65-74": [7.3, 2.4], "75-84": [6.4, 2.3],
          "85+":   [5.5, 2.2]
        }
      }
    },
    "odd_one_out": {
      "display_name": "Odd One Out",
      "timed": true,
      "scoring": "correct (no penalty)",
      "reliability": 0.79,
      "validity": {
        "max_score": 24,
        "min_median_rt_ms": 800
      },
      "practice_effect": { "pe_max": 2.2, "n_asymptote": 5 },
      "norms": {
        "male": {
          "6-11":  [5.0, 2.7], "12-17": [8.2, 2.9], "18-24": [12.3, 3.0],
          "25-34": [11.9, 3.0], "35-44": [11.2, 2.9], "45-54": [10.4, 2.9],
          "55-64": [9.5, 2.8], "65-74": [8.6, 2.8], "75-84": [7.6, 2.7],
          "85+":   [6.6, 2.6]
        },
        "female": {
          "6-11":  [4.7, 2.7], "12-17": [7.9, 2.9], "18-24": [12.0, 3.0],
          "25-34": [11.6, 3.0], "35-44": [10.9, 2.9], "45-54": [10.1, 2.9],
          "55-64": [9.2, 2.8], "65-74": [8.3, 2.8], "75-84": [7.3, 2.7],
          "85+":   [6.3, 2.6]
        }
      }
    },
    "spatial_planning": {
      "display_name": "Spatial Planning",
      "timed": true,
      "scoring": "problems_solved_optimally",
      "reliability": 0.77,
      "validity": {
        "max_score": 18,
        "min_median_rt_ms": 2000
      },
      "practice_effect": { "pe_max": 2.5, "n_asymptote": 6 },
      "norms": {
        "male": {
          "6-11":  [3.8, 2.2], "12-17": [6.3, 2.3], "18-24": [9.9, 2.4],
          "25-34": [9.6, 2.4], "35-44": [9.0, 2.3], "45-54": [8.4, 2.3],
          "55-64": [7.7, 2.2], "65-74": [6.9, 2.2], "75-84": [6.1, 2.1],
          "85+":   [5.3, 2.0]
        },
        "female": {
          "6-11":  [3.4, 2.2], "12-17": [5.9, 2.3], "18-24": [9.5, 2.4],
          "25-34": [9.2, 2.4], "35-44": [8.6, 2.3], "45-54": [8.0, 2.3],
          "55-64": [7.3, 2.2], "65-74": [6.5, 2.2], "75-84": [5.7, 2.1],
          "85+":   [4.9, 2.0]
        }
      }
    },
    "grammatical_reasoning": {
      "display_name": "Grammatical Reasoning",
      "timed": true,
      "scoring": "correct - incorrect/2",
      "reliability": 0.81,
      "validity": {
        "max_score": 22,
        "min_median_rt_ms": 600
      },
      "practice_effect": { "pe_max": 1.8, "n_asymptote": 5 },
      "norms": {
        "male": {
          "6-11":  [3.7, 2.8], "12-17": [6.8, 3.0], "18-24": [11.1, 3.1],
          "25-34": [10.9, 3.0], "35-44": [10.3, 3.0], "45-54": [9.7, 2.9],
          "55-64": [9.0, 2.9], "65-74": [8.2, 2.8], "75-84": [7.4, 2.7],
          "85+":   [6.5, 2.6]
        },
        "female": {
          "6-11":  [4.5, 2.8], "12-17": [7.6, 3.0], "18-24": [11.9, 3.1],
          "25-34": [11.7, 3.0], "35-44": [11.1, 3.0], "45-54": [10.5, 2.9],
          "55-64": [9.8, 2.9], "65-74": [9.0, 2.8], "75-84": [8.2, 2.7],
          "85+":   [7.3, 2.6]
        }
      }
    },
    "spatial_span": {
      "display_name": "Spatial Span",
      "timed": false,
      "scoring": "max_span_achieved",
      "reliability": 0.71,
      "validity": {
        "max_score": 9
      },
      "practice_effect": { "pe_max": 0.5, "n_asymptote": 3 },
      "norms": {
        "male": {
          "6-11":  [4.0, 1.2], "12-17": [5.3, 1.3], "18-24": [6.9, 1.4],
          "25-34": [7.0, 1.4], "35-44": [6.7, 1.4], "45-54": [6.3, 1.3],
          "55-64": [5.9, 1.3], "65-74": [5.5, 1.3], "75-84": [5.0, 1.2],
          "85+":   [4.5, 1.2]
        },
        "female": {
          "6-11":  [3.8, 1.2], "12-17": [5.1, 1.3], "18-24": [6.7, 1.4],
          "25-34": [6.8, 1.4], "35-44": [6.5, 1.4], "45-54": [6.1, 1.3],
          "55-64": [5.7, 1.3], "65-74": [5.3, 1.3], "75-84": [4.8, 1.2],
          "85+":   [4.3, 1.2]
        }
      }
    },
    "digit_span": {
      "display_name": "Digit Span",
      "timed": false,
      "scoring": "max_span_achieved",
      "reliability": 0.73,
      "validity": {
        "max_score": 9
      },
      "practice_effect": { "pe_max": 0.4, "n_asymptote": 3 },
      "norms": {
        "male": {
          "6-11":  [4.4, 1.3], "12-17": [5.6, 1.4], "18-24": [7.2, 1.5],
          "25-34": [7.3, 1.5], "35-44": [7.0, 1.5], "45-54": [6.7, 1.4],
          "55-64": [6.3, 1.4], "65-74": [5.9, 1.3], "75-84": [5.5, 1.3],
          "85+":   [5.0, 1.2]
        },
        "female": {
          "6-11":  [4.3, 1.3], "12-17": [5.5, 1.4], "18-24": [7.1, 1.5],
          "25-34": [7.2, 1.5], "35-44": [6.9, 1.5], "45-54": [6.6, 1.4],
          "55-64": [6.2, 1.4], "65-74": [5.8, 1.3], "75-84": [5.4, 1.3],
          "85+":   [4.9, 1.2]
        }
      }
    },
    "token_search": {
      "display_name": "Token Search",
      "timed": false,
      "scoring": "mean_unique_tokens_per_round",
      "reliability": 0.73,
      "validity": {
        "max_score": 12
      },
      "practice_effect": { "pe_max": 1.0, "n_asymptote": 4 },
      "norms": {
        "male": {
          "6-11":  [4.5, 1.6], "12-17": [5.9, 1.7], "18-24": [8.1, 1.8],
          "25-34": [8.2, 1.8], "35-44": [7.7, 1.7], "45-54": [7.2, 1.7],
          "55-64": [6.6, 1.6], "65-74": [6.0, 1.6], "75-84": [5.4, 1.5],
          "85+":   [4.7, 1.5]
        },
        "female": {
          "6-11":  [4.3, 1.6], "12-17": [5.7, 1.7], "18-24": [7.9, 1.8],
          "25-34": [8.0, 1.8], "35-44": [7.5, 1.7], "45-54": [7.0, 1.7],
          "55-64": [6.4, 1.6], "65-74": [5.8, 1.6], "75-84": [5.2, 1.5],
          "85+":   [4.5, 1.5]
        }
      }
    },
    "paired_associates": {
      "display_name": "Paired Associates",
      "timed": false,
      "scoring": "proportion_correct_recall",
      "reliability": 0.65,
      "validity": {
        "max_score": 12
      },
      "practice_effect": { "pe_max": 0.8, "n_asymptote": 3 },
      "norms": {
        "male": {
          "6-11":  [4.5, 1.8], "12-17": [6.0, 1.9], "18-24": [8.3, 2.0],
          "25-34": [8.5, 2.0], "35-44": [8.0, 1.9], "45-54": [7.4, 1.9],
          "55-64": [6.7, 1.8], "65-74": [5.9, 1.8], "75-84": [5.1, 1.7],
          "85+":   [4.2, 1.6]
        },
        "female": {
          "6-11":  [4.9, 1.8], "12-17": [6.4, 1.9], "18-24": [8.7, 2.0],
          "25-34": [8.9, 2.0], "35-44": [8.4, 1.9], "45-54": [7.8, 1.9],
          "55-64": [7.1, 1.8], "65-74": [6.3, 1.8], "75-84": [5.5, 1.7],
          "85+":   [4.6, 1.6]
        }
      }
    },
    "number_ladder": {
      "display_name": "Number Ladder",
      "timed": false,
      "scoring": "mean_items_per_correct_problem",
      "reliability": 0.75,
      "validity": {
        "max_score": 16
      },
      "practice_effect": { "pe_max": 1.2, "n_asymptote": 4 },
      "norms": {
        "male": {
          "6-11":  [4.6, 2.2], "12-17": [6.8, 2.4], "18-24": [9.8, 2.5],
          "25-34": [10.1, 2.5], "35-44": [9.7, 2.5], "45-54": [9.3, 2.4],
          "55-64": [8.8, 2.4], "65-74": [8.3, 2.3], "75-84": [7.7, 2.2],
          "85+":   [7.1, 2.1]
        },
        "female": {
          "6-11":  [4.5, 2.2], "12-17": [6.7, 2.4], "18-24": [9.7, 2.5],
          "25-34": [10.0, 2.5], "35-44": [9.6, 2.5], "45-54": [9.2, 2.4],
          "55-64": [8.7, 2.4], "65-74": [8.2, 2.3], "75-84": [7.6, 2.2],
          "85+":   [7.0, 2.1]
        }
      }
    }
  }
}
```

**Maya:** That's a complete embeddable dataset. Let me spot-check a few cells for plausibility.

Feature Match, male, 18-24: mean 14.3, SD 3.2. That's the peak. At 2 SD above the mean, someone scores 20.7 — well below the validity bound of 28. At 3 SD, 23.9. The 99th percentile would be around 21.7. The validity bound of 28 gives headroom. Good.

Spatial Span, female, 65-74: mean 5.3, SD 1.3. That means a 70-year-old woman would score an average span of about 5 items. That aligns with the literature — Corsi span in older adults is typically 4-6.

Rotations, male vs. female, 18-24: 11.1 vs. 9.8. Difference of 1.3, which on a SD of 2.8 is 0.46 SD. That matches the 0.45 SD sex offset we specified. Consistent.

Number Ladder, 85+: mean ~7.0. This is the most preserved task — at age 89, the mean is still 70% of peak. The decline rate of 0.004 per year means only a 21% decline over 60 years from peak. Plausible for an arithmetic/reasoning hybrid that benefits from crystallized knowledge.

**Sam:** Good validation. The curves are internally consistent and literature-aligned. One more sanity check — the SDs. They should generally decrease slightly with age (restriction of range in older adults) and be roughly consistent within task families. Looking across the table, SDs shrink by about 10-15% from peak to 85+. That's appropriate.

---

**Sam:** Let me address the "deterministic reproducibility" requirement explicitly. What does this mean for our pipeline?

The requirement is: given the same inputs (raw scores, age, sex, attempt numbers), the pipeline must produce exactly the same outputs every time, in every browser, on every platform.

Sources of non-determinism we need to prevent:
1. **Floating-point inconsistency.** IEEE 754 is standardized, but JavaScript engines can use extended precision (80-bit) intermediates. Fix: round to fixed decimal places at each step.
2. **CDF approximation.** Our Abramowitz & Stegun implementation is deterministic. No issue.
3. **Age interpolation.** Linear interpolation is deterministic. No issue.
4. **Normative lookup.** Literal values, no computation. No issue.

The only real risk is floating-point. My recommendation: round all intermediate results to 4 decimal places. That's more than enough precision for clinical purposes (we display to 0-1 decimal places) and eliminates cross-platform floating-point divergence.

```javascript
function roundTo(value, decimals) {
  return Number(Math.round(value + 'e' + decimals) + 'e-' + decimals);
}
```

Apply at: z-score computation, Bayesian adjustment, composite calculation, percentile calculation.

**Maya:** What about the scenario where a patient takes the test on Chrome on a Mac, and the clinician views the report on Firefox on Windows? Would the scores be different without rounding?

**Sam:** In theory, yes — different JavaScript engines could produce different results at the 15th-17th significant digit. In practice, the probability of this causing a clinical difference after rounding to display precision is near zero. But the principle of deterministic reproducibility says "don't leave it to chance." Round to 4 decimal places and the issue is eliminated with mathematical certainty.

**Maya:** Alright. The rounding adds negligible error (max 0.00005 per step, maybe 0.0002 accumulated) and buys us absolute reproducibility. Worth it.

---

**Sam:** Final topic — what can we simplify for v1 without compromising clinical interpretability?

My candidates for deferral:
1. **Composite reliability estimation (Mosier formula)** — requires inter-task correlation estimates we'd have to fabricate. For v1, we can hardcode the estimated reliabilities (0.82, 0.88, 0.62) and note they're approximate.
2. **RT-based validity checks beyond Double Trouble** — the per-task RT floors are good to have but the max-score bounds catch the most egregious cases. Defer the RT checks for Feature Match, Rotations, etc. to v2.
3. **Consecutive comparison RCI** — the baseline comparison (vs. attempt 1) is the most clinically important. Consecutive comparison adds complexity with diminishing returns for v1.

I would NOT simplify:
- The Bayesian adjustment (core to the methodology)
- The age interpolation (eliminates cliff effects, trivial to implement)
- The asymmetric RCI thresholds (practice effects are real and large)
- Validity detection max-score bounds (critical for data integrity)

**Maya:** I agree with all of those. The one deferral I'd push back on is RT-based validity for Double Trouble specifically — that should stay in v1. The Stroop task is the single most gameable task in the battery because participants can ignore the incongruent condition and just respond to the word. The RT check is the only way to catch that.

**Sam:** Fair. Double Trouble RT checks stay in v1. Everything else deferred.

**Maya:** One more simplification question — the practice effect model. The logarithmic curve with PE_max and N_asymptote adds two parameters per task. For v1, could we use a simpler model? Like a fixed practice effect for "early attempts" (2-3) and zero for "later attempts" (4+)?

**Sam:** Tempting, but it creates a discontinuity at the boundary. A patient's 3rd attempt would have a full practice effect applied, and their 4th attempt would have zero. That cliff would cause spurious RCI results. The log model is continuous and only adds one line of code. I'd keep it.

**Maya:** The implementation cost is genuinely trivial — `Math.log(n) / Math.log(n_asymptote)` is one expression. Fine, keep the continuous model.

---

**Sam:** Let me produce the final summary of decisions and action items.

## Decisions Made

### Data Structure
- Pre-computed normative lookup table embedded as JSON (not runtime-generated)
- 240 cells: 12 tasks × 10 age groups × 2 sex strata
- Each cell: `[mean, SD]` array
- All task metadata (reliability, validity bounds, practice effects, factor loadings) co-located

### Raw Score Formulas
- Staircase tasks: max span achieved
- Average-difficulty tasks: mean score per correct problem
- Recall tasks: proportion correct
- Timed tasks: `correct - incorrect/k` (k varies by task)
- Spatial Planning: problems solved optimally
- No difficulty weighting in v1

### Standard Score Conversion
- Age-interpolated norms (linear interpolation between bin midpoints)
- Bayesian regression-to-mean: `adjusted_z = r_tt × z_raw`
- Standard score: `100 + 15 × adjusted_z`

### Percentile Display
- ±1 SEM confidence band (68% level)
- Abramowitz & Stegun CDF approximation

### Classification
- Below Average ≤ 87, Average 88-112, Above Average ≥ 113
- Three-category system for v1; data supports finer classification later

### Domain Composites
- Three domains: STM, Reasoning, Verbal
- Factor loading threshold ≥ 0.40
- Weighted average of adjusted z-scores
- Verbal domain flagged as low-reliability (0.62)

### Validity Detection (v1)
- Max score bounds per task
- Score ≤ 0 → "Task Not Completed"
- Double Trouble: Stroop RT checks (incongruent median < 450ms, effect < 50ms)
- Three states: Valid, Not Completed, Potentially Invalid

### RCI
- Baseline comparison only in v1 (vs. attempt 1)
- Asymmetric z_crit: 1.28 (decline), 1.645 (improvement)
- Logarithmic practice effect model: `PE(n) = PE_max × min(log(n)/log(N_asymptote), 1)`
- Operates on raw scores, not adjusted

### Deterministic Reproducibility
- Round all intermediate calculations to 4 decimal places
- All normative data as literals (no runtime generation)
- Pure functions throughout (no state, no randomness in scoring)

---

**Maya:** One closing thought. Everything we've built here is synthetic. The curves are plausible, the parameters are literature-informed, but none of this has been validated against real data. The system should make this transparent — somewhere in the report output, it should note that normative data is synthetic and based on published aging trajectories, not a proprietary normative sample.

**Sam:** Agreed. The JSON version field says `"1.0-synthetic"` for exactly this reason. And the report should include a disclaimer: "Normative comparisons use synthetic data modeled on published cognitive aging research (Hampshire et al., 2012). Scores are approximate and should not be used as sole basis for clinical diagnosis."

**Maya:** That's the right language. With that caveat, I'm confident the scoring pipeline is scientifically sound, mathematically precise, and implementable as a single embedded module in the HTML file.

**Sam:** Agreed. The full normative dataset, scoring formulas, and pipeline spec are ready for Dev to implement. Let's rejoin the main session.

---

*[End of breakout session]*
