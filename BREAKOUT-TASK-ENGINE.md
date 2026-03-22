# BREAKOUT-TASK-ENGINE.md — Deep-Dive on 12 Cognitive Task Engines

**Participants:** Dev Kowalski (Front-End Engineer), Dr. Maya Chen (Cognitive Neuroscientist)
**Context:** Breakout from main team icebreaker. Focus: implementing all 12 cognitive task engines in a single HTML file.
**Duration:** ~2 hours
**Status:** Concluded — decisions captured inline and summarized at end.

---

## Transcript

---

**Dev [1]:**
Alright Maya, let's get into it. We've got 12 task engines to build inside one HTML file. Before we talk about any individual task, I want to nail down the shared architecture. Every one of these tasks needs: a Canvas rendering surface, an input handler, a timer (for timed tasks), an adaptive difficulty controller (for adaptive tasks), a stimulus generator, and a score accumulator. My instinct is to build a single shared Canvas context that each task engine borrows when it's active.

**Maya [2]:**
Before we get into rendering — I need to establish something. The timing architecture matters more than the rendering architecture from a scientific standpoint. These tasks are measuring cognitive constructs where reaction time fidelity is critical. Rotations, Feature Match, Double Trouble — the timed tasks give subjects 90 or 180 seconds, and we're scoring based on how many correct responses they produce in that window. If your timer drifts by even 500ms over 90 seconds, you're corrupting the score distribution. We need `performance.now()` as the timing backbone, not `Date.now()`.

**Dev [3]:**
Agreed — `performance.now()` is the only option. Microsecond resolution, monotonic, not subject to clock adjustments. Here's what I'm thinking for the timing layer:

```
const Timer = {
  start: null,
  duration: null,
  remaining: null,

  begin(durationMs) {
    this.start = performance.now();
    this.duration = durationMs;
  },

  elapsed() {
    return performance.now() - this.start;
  },

  isExpired() {
    return this.elapsed() >= this.duration;
  },

  remainingMs() {
    return Math.max(0, this.duration - this.elapsed());
  }
};
```

Every timed task gets its own Timer instance. The render loop checks `Timer.isExpired()` each frame and triggers task termination when it fires. No `setTimeout` for task duration — that's unreliable under tab backgrounding.

**Maya [4]:**
Good. And I need to flag something about tab backgrounding specifically. If a subject switches tabs during a timed task, `requestAnimationFrame` stops firing. The timer based on `performance.now()` keeps counting, but the subject isn't actually performing the task. We need a policy: do we pause the timer on visibility change, or do we let it burn? In the reference platform, timed tasks do NOT pause — if you leave, you lose time. That's intentional. It prevents gaming.

**Dev [5]:**
Understood. So we listen for `visibilitychange` events, log them for validity flagging, but don't pause timed tasks. For untimed tasks — Memory domain, Digit Span — we DO pause, since there's no time pressure and we don't want to penalize someone whose phone rang. I'll add a `visibilitychange` handler that checks whether the current task is timed or untimed and acts accordingly.

For untimed tasks, we freeze the state on hide and resume on return. For timed tasks, we log the interruption with timestamps but the clock keeps running. Sam can use those visibility logs for validity detection downstream.

**Maya [6]:**
Correct. Now, one more timing constraint before we move to architecture. Stimulus presentation timing matters enormously for Number Ladder and Spatial Span. In Number Ladder, the numbered squares are shown for a brief period — the subject has to memorize positions of, say, 5 numbered squares shown for approximately 2 seconds before they disappear. If your frame rate drops during that presentation window, the subject gets more or fewer visual processing milliseconds than intended. We need consistent stimulus display duration independent of frame rate.

**Dev [7]:**
The way I'll handle that: stimulus onset is recorded via `performance.now()` at the moment the stimulus first renders. Stimulus offset is determined by checking elapsed time from onset each frame, NOT by counting frames. So if the spec says "show numbers for 2000ms," I don't care if we drop to 30fps during that window — the stimulus disappears at `onset + 2000ms` regardless. The visual might be slightly janky on a bad frame, but the cognitive exposure duration is preserved.

**Maya [8]:**
That's the right approach. Now — Canvas architecture. Go.

**Dev [9]:**
Single Canvas element, full-viewport, created once. Each task engine gets a `render(ctx, state)` function that takes the 2D context and the task's current state object. Between tasks, we clear the Canvas and let the next engine take over. No DOM manipulation during task execution — everything is Canvas-drawn. This keeps the rendering path fast and predictable.

The alternative would be per-task Canvas elements that we swap in and out, but that's pointless complexity. One Canvas, one context, clear between tasks.

**Maya [10]:**
What about tasks that need clickable regions? Spatial Span has a grid of boxes. Paired Associates has boxes the subject clicks to reveal and then select. Feature Match has two side-by-side grids. You're not using DOM buttons for those — so how does hit detection work on Canvas?

**Dev [11]:**
Manual hit testing. Every interactive element gets registered in a hit region array for that frame:

```
const hitRegions = [];

function registerHitRegion(x, y, w, h, id, shape) {
  hitRegions.push({ x, y, w, h, id, shape });
}

function testHit(pointerX, pointerY) {
  for (let i = hitRegions.length - 1; i >= 0; i--) {
    const r = hitRegions[i];
    if (r.shape === 'circle') {
      const dx = pointerX - (r.x + r.w/2);
      const dy = pointerY - (r.y + r.h/2);
      if (dx*dx + dy*dy <= (r.w/2)*(r.w/2)) return r;
    } else {
      if (pointerX >= r.x && pointerX <= r.x + r.w &&
          pointerY >= r.y && pointerY <= r.y + r.h) return r;
    }
  }
  return null;
}
```

The hit region array gets rebuilt every render frame, so it always matches what's on screen. Touch and mouse events get unified through a pointer abstraction that normalizes coordinates to Canvas space.

**Maya [12]:**
How are you handling the coordinate normalization? The Canvas might be CSS-scaled differently from its internal resolution, and on high-DPI displays you've got the device pixel ratio issue.

**Dev [13]:**
Right. The Canvas will have its internal resolution set to match the CSS display size multiplied by `devicePixelRatio`, then scaled back down via CSS. This gives us crisp rendering on Retina displays. For pointer events, I convert the event's `clientX`/`clientY` through `canvas.getBoundingClientRect()` and then scale by the ratio of internal resolution to CSS size. Something like:

```
function canvasCoords(event) {
  const rect = canvas.getBoundingClientRect();
  const scaleX = canvas.width / rect.width;
  const scaleY = canvas.height / rect.height;
  return {
    x: (event.clientX - rect.left) * scaleX,
    y: (event.clientY - rect.top) * scaleY
  };
}
```

This means hit regions are always in Canvas-internal coordinates, and pointer events are converted to the same space. Consistent across screen sizes and DPR values.

**Maya [14]:**
Good. Now let's talk about the input abstraction layer more broadly. We have tasks that need very different input modalities. Spatial Span needs tap-on-box sequences. Digit Span needs a number pad. Double Trouble and Grammatical Reasoning need two-choice buttons. Rotations and Polygons need two-choice buttons. Feature Match needs two-choice buttons. Spatial Planning needs drag-to-reorder or tap-to-select-and-place. Number Ladder needs tap-on-position sequences. Odd One Out needs tap-on-one-of-nine. Paired Associates needs tap-to-reveal then tap-to-assign. Token Search needs tap-on-box.

That's at least four distinct input patterns: sequential position recall, number pad entry, binary choice, and multi-option selection. How do you avoid building four different input systems?

**Dev [15]:**
I don't avoid it — I build one pointer event system and four input mode interpreters on top. The base layer handles:

1. Pointer down (with coordinates and timestamp)
2. Pointer up (with coordinates and timestamp)
3. Pointer move (for drag, if needed)

Each task registers an input mode that determines how raw pointer events become task-meaningful actions. For sequential recall tasks (Spatial Span, Number Ladder), the input mode collects an ordered list of tapped positions. For binary choice (Rotations, Polygons, Feature Match, Double Trouble, Grammatical Reasoning), it maps left-region vs right-region taps to "same"/"different" or "true"/"false." For Digit Span, it maps taps on rendered number pad buttons to digit sequences. For Spatial Planning, it handles tap-to-select then tap-to-place.

The pointer event system is one piece of code. The interpretation layer is per-task but follows a clean interface: `handleInput(action)` where `action` is the semantic result of the input mode processing.

**Maya [16]:**
Input timestamp precision is critical for the timed tasks. When someone taps "same" on Feature Match, the RT from stimulus onset to response needs to be captured at pointer-down, not at the end of whatever processing pipeline follows. Are you capturing that at the event handler level?

**Dev [17]:**
The raw `performance.now()` timestamp gets captured in the pointer down handler before any other processing. The event object also carries `event.timeStamp` which is in the same timeline as `performance.now()`, but I've seen browser inconsistencies with that. Safest to grab `performance.now()` as the first line of the handler:

```
canvas.addEventListener('pointerdown', (e) => {
  const t = performance.now();
  const coords = canvasCoords(e);
  // t is the response timestamp, period.
  currentTask.handlePointerDown(coords.x, coords.y, t);
});
```

That timestamp propagates through the input mode interpreter and arrives at the task engine as part of the action. The task engine can then compute RT as `responseTimestamp - stimulusOnsetTimestamp`.

**Maya [18]:**
Good. Now — the big one. Adaptive difficulty. Eight of the twelve tasks are adaptive. The Memory domain tasks all use a staircase procedure: +1 on correct, -1 on error, with a floor. The Reasoning domain tasks scale internal difficulty parameters rather than sequence length. Feature Match is adaptive too. I need the adaptive logic to be scientifically correct — it's not just "make it harder." The staircase procedure has specific rules about when difficulty changes, what constitutes a "correct" trial, and how termination conditions work.

Let me lay out the exact rules for the Memory domain staircase, because this is where people screw it up:

1. Start at a defined initial difficulty (e.g., sequence length 4 for Spatial Span).
2. A trial is the complete presentation-and-recall cycle at a given difficulty level.
3. If the subject gets it correct, difficulty increases by 1 for the next trial.
4. If the subject gets it wrong, difficulty decreases by 1 for the next trial, with a floor (e.g., 2 for Spatial Span).
5. Termination: if the subject fails 3 consecutive trials at the floor difficulty, the task ends.
6. Score: the average of all difficulty levels at which the subject responded correctly.

The critical detail people miss: the score is NOT the maximum difficulty achieved. It's the AVERAGE of correct difficulty levels. A subject who gets level 7 once but fails everything else scores much lower than a subject who consistently gets levels 4-5.

**Dev [19]:**
That's clear. I'll model the adaptive state machine like this:

```
function createStaircase(config) {
  return {
    currentLevel: config.startLevel,
    floor: config.floor,
    ceiling: config.ceiling || Infinity,
    correctLevels: [],    // levels where subject was correct
    consecutiveFloorFails: 0,
    terminated: false,
    history: [],          // full trial history

    recordTrial(correct) {
      this.history.push({
        level: this.currentLevel,
        correct: correct,
        timestamp: performance.now()
      });

      if (correct) {
        this.correctLevels.push(this.currentLevel);
        this.consecutiveFloorFails = 0;
        this.currentLevel = Math.min(this.currentLevel + 1, this.ceiling);
      } else {
        if (this.currentLevel === this.floor) {
          this.consecutiveFloorFails++;
          if (this.consecutiveFloorFails >= 3) {
            this.terminated = true;
          }
        } else {
          this.consecutiveFloorFails = 0;
        }
        this.currentLevel = Math.max(this.currentLevel - 1, this.floor);
      }
    },

    getScore() {
      if (this.correctLevels.length === 0) return 0;
      return this.correctLevels.reduce((a, b) => a + b, 0) /
             this.correctLevels.length;
    }
  };
}
```

Each Memory-domain task instantiates this with its own config. Spatial Span: `{startLevel: 4, floor: 2}`. Number Ladder: `{startLevel: 4, floor: 3}`. Digit Span: `{startLevel: 4, floor: 3}`. Paired Associates: `{startLevel: 3, floor: 2}`.

**Maya [20]:**
Wait — I need to correct something on the consecutive floor failures logic. When the subject is at floor level and fails, the counter increments. But what happens when they fail, stay at the floor, and then SUCCEED? Does the consecutive failure counter reset?

**Dev [21]:**
In my implementation, yes. The `correct` branch sets `consecutiveFloorFails = 0`. So the sequence [fail at floor, fail at floor, succeed at floor, fail at floor, fail at floor, fail at floor] would terminate after the last three failures, not after the first two plus the last one. The counter tracks truly consecutive failures at the floor level.

**Maya [22]:**
That's correct behavior. Good. Now, Token Search is a special case in the Memory domain. It doesn't use the same staircase. Token Search works differently: the subject searches through a set of boxes to find hidden tokens. Each "problem" has N boxes with N-1 tokens (one box is always empty). The subject clicks boxes one at a time. If they click a box that has a token they haven't found yet, it's a success and that box is now "depleted." If they click a box they already depleted, that's an error — they forgot which boxes they already searched. Each problem continues until all tokens are found OR an error occurs. On completion of a problem, the next problem has more boxes. On error, the next problem has fewer boxes (floor of 2 or 3 — need to verify). And the score is the average number of items correctly found across all problems.

**Dev [23]:**
So Token Search is still a staircase — just the "trial" granularity is different. In Spatial Span, a trial is one sequence. In Token Search, a "trial" is one complete problem (finding all tokens or failing). I can still use the staircase framework if I define:

- Level = number of boxes in the problem
- Correct = all tokens found without revisiting a depleted box
- Error = revisited a depleted box
- Score = average number of items correctly found across all problems

But what exactly is "items correctly found" — is it the number of tokens found before the first error in each problem, or is it the level of correctly completed problems?

**Maya [24]:**
It's the number of unique tokens correctly found within each problem, summed across all problems, divided by the total number of problems. So if a subject does a 4-box problem and finds 3 tokens before making an error (revisiting a depleted box), that problem contributes 3 to the numerator. If they complete a 5-box problem perfectly (finding all 4 tokens), that contributes 4. The denominator is the number of problems attempted.

Actually — let me reconsider. The scoring here is specifically: for each problem, the number of correct searches (unique token finds). The final score is the average of these per-problem counts. A "correct" problem for staircase advancement purposes is one where ALL tokens are found without any revisit errors.

**Dev [25]:**
Got it. So Token Search uses the staircase for difficulty progression but has its own scoring formula. I'll need a Token Search-specific state tracker that sits alongside the staircase:

```
function createTokenSearchState(startBoxes) {
  const staircase = createStaircase({
    startLevel: startBoxes,
    floor: 2
  });

  return {
    staircase,
    problemScores: [],  // items found per problem

    startProblem() {
      const nBoxes = this.staircase.currentLevel;
      const nTokens = nBoxes - 1; // one box is always empty
      return {
        nBoxes, nTokens,
        searched: new Set(),
        tokensFound: 0,
        failed: false
      };
    },

    searchBox(problem, boxIndex, hasToken) {
      if (problem.searched.has(boxIndex)) {
        // Revisit error
        problem.failed = true;
        this.problemScores.push(problem.tokensFound);
        this.staircase.recordTrial(false);
        return { error: true, type: 'revisit' };
      }
      problem.searched.add(boxIndex);
      if (hasToken) {
        problem.tokensFound++;
        if (problem.tokensFound === problem.nTokens) {
          // Problem complete
          this.problemScores.push(problem.tokensFound);
          this.staircase.recordTrial(true);
          return { complete: true };
        }
      }
      return { continue: true };
    },

    getScore() {
      if (this.problemScores.length === 0) return 0;
      return this.problemScores.reduce((a, b) => a + b, 0) /
             this.problemScores.length;
    }
  };
}
```

**Maya [26]:**
That structure looks right. Now, the Reasoning domain tasks have a fundamentally different adaptive model. They're timed (90s or 180s), and difficulty scales within the time window rather than terminating on failure. Let me break down each one:

**Rotations (90s):** The subject sees two panels showing a grid of shapes. They determine if the right panel is a rotation of the left panel, or a mirror image. Difficulty scales by increasing the grid complexity — more cells, more shape variety. On correct answers, the next trial is harder. On wrong answers, the next trial is easier. But it never terminates early — the subject keeps going until 90 seconds expire. Score is correct responses multiplied by a difficulty weight, minus a penalty for incorrect responses.

**Polygons (90s):** Subject sees overlapping transparent shapes in one panel and a single shape in another. They decide if the single shape is one of the overlapping shapes or a different shape. Difficulty increases by using more overlapping shapes and more similar distractor shapes. Same time-bounded adaptive logic.

**Odd One Out (180s):** 3x3 grid. Eight items follow a rule (or rules). One item breaks a rule. Subject identifies the odd one out. At low difficulty, one rule (e.g., all red circles except one blue circle). At high difficulty, multiple simultaneous rules where the odd one breaks a non-obvious rule. This is the hardest task to generate procedurally and I want to talk about it in detail.

**Spatial Planning (180s):** Tower of London. Numbered balls on a tree structure with three branches of different lengths. Sort them in numerical order using minimum moves. This has known optimal solutions that we need to precompute or generate algorithmically.

**Dev [27]:**
Let's handle the adaptive model for timed tasks first, then get into stimulus generation. For timed tasks, I'm thinking a simpler difficulty tracker:

```
function createTimedAdaptive(config) {
  return {
    level: config.startLevel,
    floor: config.floor || 1,
    ceiling: config.ceiling || 20,
    trials: [],
    startTime: null,
    duration: config.duration,

    start() {
      this.startTime = performance.now();
    },

    isExpired() {
      return (performance.now() - this.startTime) >= this.duration;
    },

    recordTrial(correct, rt) {
      this.trials.push({
        level: this.level,
        correct,
        rt,
        timestamp: performance.now()
      });
      if (correct) {
        this.level = Math.min(this.level + 1, this.ceiling);
      } else {
        this.level = Math.max(this.level - 1, this.floor);
      }
    }
  };
}
```

The scoring formula is different per task though. Rotations and Polygons use a weighted correct-minus-penalty system. Feature Match similar. Odd One Out has a different formula. These scoring functions are per-task, not shared.

**Maya [28]:**
The scoring formulas need to be exact. Let me give you the specifications:

**Rotations:** Each correct answer earns points equal to the current difficulty level. Each incorrect answer costs 1 point. Score range is roughly -7 to 144 depending on the difficulty weighting.

**Polygons:** Same structure — correct answers score the difficulty level, incorrect answers penalize. Score range -7 to 144.

**Odd One Out:** Correct answers score the difficulty level. Incorrect answers penalize. But the difficulty levels here are discrete tiers (1, 2, 3 corresponding to number of simultaneous rules), not a continuous scale. Score range -3 to 37.

**Feature Match:** This one is special. Correct answers score 1 point per difficulty level. Incorrect answers subtract 1 per difficulty level. Score range 6 to 289.

**Double Trouble (Stroop):** NOT adaptive. Fixed difficulty. Every trial is the same Stroop paradigm. Score is simply correct minus incorrect. The trial type (CC, CI, IC, II — congruent/incongruent combinations) is randomized but the difficulty doesn't change.

**Grammatical Reasoning:** Also NOT adaptive. Fixed set of syntactic complexity levels, randomly ordered. Score is correct minus incorrect.

**Dev [29]:**
Wait, let me make sure I have the non-adaptive timed tasks right. Double Trouble and Grammatical Reasoning both run for 90 seconds, present trials one after another, and score is just `correct - incorrect`? No difficulty weighting at all?

**Maya [30]:**
For Double Trouble, the score formula is: `correct - incorrect`. Each trial presents a word in a color, plus two response options. The four trial types (CC/CI/IC/II) should appear in roughly equal proportions via randomization, not strict rotation. For Grammatical Reasoning, same formula: `correct - incorrect`. Each trial presents a statement like "circle is not bigger than square" alongside two shapes, and the subject judges true or false. The syntactic complexity varies (active/passive, affirmative/negative, ordered/reversed) but this is randomized across trials, not adapted.

The key scientific constraint: for both non-adaptive tasks, the trial sequence MUST be generated via seeded PRNG so that we can reproduce the exact sequence if needed for validation. Different subjects can get different sequences (different seeds), but the same seed must produce the same sequence.

**Dev [31]:**
Seeded PRNG — let's lock that down now since it affects every task. I'll use a simple mulberry32 implementation:

```
function mulberry32(seed) {
  return function() {
    seed |= 0;
    seed = seed + 0x6D2B79F5 | 0;
    let t = Math.imul(seed ^ seed >>> 15, 1 | seed);
    t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
    return ((t ^ t >>> 14) >>> 0) / 4294967296;
  };
}
```

Fast, deterministic, good distribution. We seed it per task execution with a value derived from the session ID plus task index. Every task engine uses this instead of `Math.random()`. The seed gets logged with the results so anyone can reproduce the exact stimulus sequence.

**Maya [32]:**
The seed must be stored in the result data. If someone questions why a subject scored unusually, we need to be able to regenerate their exact trial sequence. This is standard practice in computerized cognitive testing — full reproducibility of the assessment experience.

One important caveat: the PRNG must be used CONSISTENTLY within each task. If you have branching code paths that call the PRNG a different number of times depending on the subject's responses, the sequence diverges and you can't reproduce it from the seed alone. For stimulus generation, consume PRNG values in a fixed order per trial — generate the stimulus, generate the correct answer, generate the distractor placement, etc. — regardless of what the subject did on the previous trial.

**Dev [33]:**
Hmm, that's a real constraint. Let me think about this. For the staircase tasks, the difficulty level changes based on the subject's responses, which means the stimulus parameters change, which means I might need a different number of PRNG calls per trial depending on difficulty. For example, generating a Spatial Span sequence of length 7 requires 7 PRNG calls for positions, but length 4 only needs 4.

Two options: (1) Always consume the maximum possible PRNG calls per trial and discard the extras. This keeps the PRNG stream aligned but wastes entropy. (2) Use a separate PRNG fork per trial — derive a per-trial sub-seed from the main PRNG and use that sub-seed's stream for stimulus generation within the trial.

**Maya [34]:**
Option 2 is cleaner and is what I'd recommend. For each trial, you pull one value from the master PRNG to seed a trial-specific PRNG. The master sequence stays aligned regardless of what happens within each trial. And you can reproduce any individual trial by knowing its sub-seed.

**Dev [35]:**
Good. So the architecture is:

1. Master PRNG seeded from session + task index
2. Per trial: `trialSeed = masterPRNG()` → `trialPRNG = mulberry32(Math.floor(trialSeed * 2**32))`
3. All stimulus generation for that trial uses `trialPRNG`
4. Master sequence is deterministic regardless of adaptive branching
5. Each trial's sub-seed is logged

Now. Let's talk stimulus generation, because this is where the real complexity lives. The easy ones first: Spatial Span, Number Ladder, Digit Span, and Token Search all have straightforward procedural generation. You're placing items on a grid or generating digit sequences. The hard ones: Odd One Out (rule generation), Rotations (grid generation with guaranteed rotation/mirror properties), Polygons (overlapping shape generation), and Spatial Planning (puzzle generation with known optimal solutions).

Let's start with Spatial Planning since it's the most constrained.

**Maya [36]:**
Spatial Planning — Tower of London. This is a well-studied paradigm. The structure has three pegs of different heights: the left peg holds 3 balls, the middle peg holds 2, the right peg holds 1. There are typically 3 numbered balls. The start state has the balls in some configuration, and the goal state has them sorted (1-2-3 from top to bottom on the leftmost peg, or in numerical order across pegs — the exact goal depends on the implementation).

The critical constraint: each puzzle must have a KNOWN optimal solution length (minimum number of moves). The score depends on whether the subject solves it in the optimal number of moves. If they take more moves, they get reduced credit. If they can't solve it, they get zero for that puzzle.

We cannot randomly generate configurations and hope they have clean optimal solutions. We either need a BFS solver that computes the optimal move count for any configuration, or we need a curated puzzle bank.

**Dev [37]:**
BFS solver is totally feasible for this problem size. Three balls, three pegs — the state space is tiny. Let me think... each ball can be in one of 3 pegs, and order on the peg matters. With 3 balls and 3 pegs of heights 3, 2, 1, the number of valid states is... manageable. A few hundred at most. I can run BFS from the goal state to every reachable state at init time and build a lookup table of optimal move counts.

```
// State: array of 3 pegs, each peg is an array of ball numbers (top to bottom)
// Move: take top ball from one peg, place on another peg (if peg has room)
// BFS from goal state, recording depth = optimal moves from that state

function buildOptimalMoveTable() {
  const goalState = [[1, 2, 3], [], []]; // all sorted on peg 0
  // ... BFS with state serialization as key ...
  // Returns Map<serializedState, optimalMoves>
}
```

Then to generate a puzzle at difficulty N, I pick a random state from the lookup table where optimal moves = N. Easy, deterministic with PRNG, and guaranteed correct.

**Maya [38]:**
That's exactly right. The difficulty progression for Spatial Planning should go: 2-move problems first, then 3-move, then 4-move, up to 6 or 7-move problems at the highest difficulty. The subject gets 180 seconds total, and they work through progressively harder puzzles.

But I need to specify the scoring more precisely. For each puzzle, if the subject solves it in the optimal number of moves, they get full credit. The score for each puzzle is: `3 - (moves_taken - optimal_moves)`, with a floor of 0. So optimal solution = 3 points, one extra move = 2 points, two extra = 1 point, three or more extra = 0 points. The total score is the sum across all puzzles attempted within the time limit.

Actually — I need to double-check that formula against the reference. The point is: there IS a penalty for suboptimal solutions, it's not binary pass/fail. Make the scoring configurable so I can adjust the formula when I verify it against the reference implementation.

**Dev [39]:**
I'll parameterize the scoring as:

```
function spatialPlanningScore(optimalMoves, actualMoves) {
  const efficiency = Math.max(0, MAX_POINTS - (actualMoves - optimalMoves));
  return efficiency;
}
```

Where `MAX_POINTS` is a config constant you can tune. Default 3. The total task score sums these across puzzles.

Now, for the ball-on-peg rendering: I'm thinking the classic Tower of London visual. Three vertical pegs on a base. Balls rendered as colored circles stacked on the pegs. The subject can tap a ball (must be the top ball on a peg) to pick it up, then tap a destination peg to place it. We need a "picked up" visual state — the ball hovers above its peg or follows the pointer.

Do subjects need to see the goal state while solving?

**Maya [40]:**
Yes — the goal state must be visible at all times during the puzzle. Typically shown as a smaller reference image above or beside the working area. The subject manipulates the working pegs while constantly referencing the goal arrangement. Removing the goal state would change the task from a planning task to a planning-plus-memory task, which corrupts the construct validity.

Also — I need to emphasize: the subject must plan before acting. In the original Tower of London paradigm, better performance correlates with longer initial planning time (the pause before the first move). This is NOT a speed task despite having a global time limit. The time limit prevents infinite stalling on hard puzzles, but within a puzzle, taking 20 seconds to plan before executing a 4-move solution optimally is better than immediately starting to move balls around.

We should capture first-move latency as a separate metric for each puzzle. It's scientifically interesting even if it doesn't feed into the main score.

**Dev [41]:**
Noted — I'll record `firstMoveLatency` per puzzle alongside `movesUsed` and `optimal`. That's a free metric we get from the timestamps we're already capturing.

Let's move to Odd One Out — the procedural generation nightmare.

**Maya [42]:**
Odd One Out is the most complex stimulus generation problem by far. Here's the paradigm:

You have a 3x3 grid of 9 items. Each item has multiple features: shape, color, size, fill pattern, number of elements, orientation, etc. At the simplest difficulty, one rule governs the grid: for example, all items are red circles except one blue circle. Eight items share the same value on one feature dimension, and the odd one differs on that dimension.

At higher difficulties, multiple rules operate simultaneously. For example, all items might follow TWO rules: they're all red AND they're all circles. The odd one might break the color rule (being blue) while still being a circle. Or there might be items that break one rule each, but the TRUE odd one is the only item that breaks a specific target rule.

The challenge: at the highest difficulty, you might have items that vary on 2-3 feature dimensions, with 1-2 rules in play, and the odd one must break exactly one specific rule. Generating these stimuli requires ensuring that:
1. Exactly one item is the odd one out
2. The odd one is identifiable by a single unambiguous rule
3. There are no accidental alternative solutions (no other item could be the "odd one" under a different interpretation)

**Dev [43]:**
That constraint #3 is the killer. I can't just randomize features and hope. I need to construct the grid from the rule outward:

1. Define the target rule (e.g., "all items are triangles")
2. Generate 8 items that satisfy the rule
3. Generate 1 item (the odd one) that violates the rule
4. Ensure no OTHER feature dimension accidentally creates an alternative odd-one-out

Step 4 is what makes this hard. If I make 8 red triangles and 1 blue circle, then the odd one could be identified by EITHER color or shape. That's ambiguous at difficulty level 1 where there should only be one identifying rule.

So I need to generate the grid such that the features NOT involved in the target rule are either: (a) identical across all 9 items, or (b) varied across all 9 items including the odd one, so no single item stands out on that dimension.

**Maya [44]:**
Precisely. Option (b) is what higher difficulty levels use. At low difficulty, keep all non-rule features constant (all same size, all same color, etc.) so only one feature varies and the odd one is obvious. At mid difficulty, allow some non-rule features to vary randomly (different sizes, different colors) but ensure the variation doesn't create a secondary singleton. At high difficulty, the target rule is more subtle because multiple features vary, and the subject has to identify which feature dimension contains the true odd-one-out.

Here's a concrete generation algorithm I'd suggest:

**Level 1 (one rule, one varying feature):**
- Pick a target feature dimension (e.g., shape)
- Pick a "majority" value (e.g., circle)
- Pick a "deviant" value (e.g., square)
- All other features are identical across all 9 items
- Place 8 majority + 1 deviant randomly in the grid

**Level 2 (one rule, multiple varying features):**
- Pick a target feature dimension
- Pick majority and deviant values for it
- For 1-2 OTHER feature dimensions, assign random values to each cell — but ensure no other dimension has exactly 1 item differing from the other 8
- Validate: for each non-target dimension, count the value distribution. Reject if any value appears exactly once (potential alternative solution)

**Level 3 (two simultaneous rules, one target):**
- Pick two feature dimensions that each have a "rule"
- 7 items follow both rules
- 1 item breaks one rule but follows the other (a distractor)
- 1 item breaks the TARGET rule (the true odd one)
- Subject must identify which rule-breaker is the "real" odd one — but this gets into ambiguity...

Actually, let me reconsider Level 3. The standard implementation is: items follow multiple consistent rules, and the odd one out violates the most salient or primary rule. The difficulty comes from having more features to attend to, not from having ambiguous solutions. The odd one out should always be unambiguous — it's the only item that differs from all 8 others on a specific dimension.

**Dev [45]:**
OK so the validation check is the key. For any generated grid, I need to run a solver:

```
function validateGrid(grid, expectedOddIndex) {
  const features = Object.keys(grid[0]);  // e.g., ['shape', 'color', 'size', 'fill']

  for (const feature of features) {
    // Count value frequencies for this feature
    const counts = {};
    grid.forEach((item, i) => {
      counts[item[feature]] = counts[item[feature]] || [];
      counts[item[feature]].push(i);
    });

    // Check if exactly one item is unique on this feature
    for (const [value, indices] of Object.entries(counts)) {
      if (indices.length === 1) {
        // This item is a singleton on this feature
        if (indices[0] !== expectedOddIndex) {
          return false; // Alternative solution exists!
        }
      }
    }
  }
  return true;
}
```

If validation fails, I regenerate. With the trial-seeded PRNG, I consume values until a valid grid is produced. This is deterministic — same sub-seed always generates the same number of attempts and arrives at the same valid grid.

The concern is runtime. How many attempts might it take to generate a valid Level 2+ grid?

**Maya [46]:**
For Level 2, it's manageable. If you're varying 2-3 features across 9 items, the chance of accidentally creating a secondary singleton is moderate but the rejection rate shouldn't be more than 50-70%. So on average 2-3 attempts. For Level 3, it could be higher, but with careful construction (not purely random generation), you can bring it down.

My recommendation: use a constructive approach, not pure random-then-validate. Build the grid by:
1. Setting the majority values for all rule-governed features
2. Setting the deviant value for the odd item's target feature
3. For non-rule features, assign values using a distribution that guarantees no singletons (e.g., if you have 4 possible colors, ensure each color appears at least twice among the 9 items)

Then validate as a safety check. This should reduce rejection rates to under 10%.

**Dev [47]:**
Smart. For the non-rule features, I can use a fill algorithm: generate a list of values where each appears at least twice (for 9 items with 4 possible values, something like [A,A,A,B,B,B,C,C,D] won't work because D is a singleton — so [A,A,A,B,B,B,C,C,C] or [A,A,B,B,C,C,D,D,D], etc.). Then shuffle and assign. The constraint is just: no value appears exactly once.

```
function distributedValues(count, possibleValues, prng) {
  // Ensure no value appears exactly once in `count` items
  let values;
  do {
    // Start with each value appearing at least twice
    values = [];
    const usedValues = possibleValues.slice(0, Math.floor(count / 2));
    for (const v of usedValues) {
      values.push(v, v);
    }
    // Fill remainder
    while (values.length < count) {
      values.push(usedValues[Math.floor(prng() * usedValues.length)]);
    }
    shuffle(values, prng);
  } while (hasSingleton(values));
  return values;
}
```

**Maya [48]:**
That works for the feature distribution. Now, what feature dimensions are we supporting? In the reference implementation, Odd One Out uses: shape (circle, triangle, square, diamond, pentagon, hexagon), color (red, blue, green, yellow, purple, orange), size (small, medium, large), fill (solid, striped, hollow), and orientation (upright, rotated 90, rotated 180, rotated 270). That's five dimensions.

Not all dimensions need to be active at every difficulty level. At Level 1, you use 1 active dimension. At Level 2, you use 2-3 active dimensions. At Level 3, you use 3-4 active dimensions. The more dimensions active, the more the subject has to search through to find the relevant rule.

**Dev [49]:**
I'll define the feature space as a config:

```
const OOO_FEATURES = {
  shape:       ['circle', 'triangle', 'square', 'diamond', 'pentagon', 'hexagon'],
  color:       ['#e74c3c', '#3498db', '#2ecc71', '#f1c40f', '#9b59b6', '#e67e22'],
  size:        [0.6, 0.8, 1.0],        // scale factors
  fill:        ['solid', 'striped', 'hollow'],
  orientation: [0, 90, 180, 270]        // degrees
};
```

Each difficulty level specifies which features are active (varying), which is the target (the rule dimension), and the item count (always 9 for 3x3). The renderer needs to handle all five dimensions — drawing a small, striped, rotated pentagon in blue is the most complex case.

Rendering all these shapes on Canvas is its own project. I'll need parametric shape drawing functions: `drawShape(ctx, shape, x, y, size, color, fill, orientation)`. The shape itself is a polygon path. Fill patterns need Canvas pattern objects for stripes. Orientation is a `ctx.rotate()` call.

**Maya [50]:**
The shapes need to be clearly distinguishable at all sizes, including the small size on a 3x3 grid. Test that a "small striped rotated pentagon" is still identifiable when the grid cell is, say, 80x80 pixels on a tablet. If shapes become ambiguous at small sizes, we have a perceptual confound — subjects might get it wrong because they can't SEE the difference, not because they can't REASON about it. That would compromise construct validity.

**Dev [51]:**
Fair point. I'll set a minimum cell size and test all shape/fill/size combinations at that minimum. If something's illegible, we either increase the minimum cell size or reduce the feature range for that dimension. The "small" size multiplier might need to be 0.7 rather than 0.6, for instance.

Let's move to Rotations. Grid generation with guaranteed rotation/mirror properties.

**Maya [52]:**
Rotations works like this: you show two panels side by side. The left panel contains a grid (say, 3x3 at easy, up to 5x5 at hard) with some cells filled with shapes. The right panel shows either:
(a) The same grid rotated by 90, 180, or 270 degrees — in which case the answer is "same" (it's a rotation), or
(b) The same grid rotated AND mirrored — in which case the answer is "different" (it's a mirror, not a pure rotation).

The subject decides: rotation or mirror?

The generation algorithm needs to:
1. Create a random grid pattern (some cells filled, some empty)
2. For "same" trials: rotate the grid by a random multiple of 90 degrees
3. For "mirror" trials: rotate AND mirror (flip one axis)
4. Ensure the rotation/mirror is NOT degenerate — a symmetric grid might look identical under rotation, making the trial trivially easy or impossible

**Dev [53]:**
The degeneracy check is important. A grid with rotational symmetry (like a plus sign centered in the grid) looks the same under 90-degree rotation, so the subject can't distinguish rotation from non-rotation. I need to generate grids that are asymmetric.

```
function generateAsymmetricGrid(size, fillRatio, prng) {
  let grid;
  do {
    grid = Array(size).fill(null).map(() =>
      Array(size).fill(null).map(() =>
        prng() < fillRatio ? 1 : 0
      )
    );
  } while (hasRotationalSymmetry(grid));
  return grid;
}

function hasRotationalSymmetry(grid) {
  const n = grid.length;
  const rotated90 = rotateGrid(grid);
  const rotated180 = rotateGrid(rotated90);
  const rotated270 = rotateGrid(rotated180);
  return gridsEqual(grid, rotated90) ||
         gridsEqual(grid, rotated180) ||
         gridsEqual(grid, rotated270);
}
```

For "same" trials, I rotate the grid. For "mirror" trials, I rotate AND flip. But I also need to make sure that the mirrored version doesn't accidentally look like a different rotation of the original. For example, if I mirror a grid and it happens to match a 90-degree rotation, the trial is ambiguous.

**Maya [54]:**
Exactly. The mirrored grid must NOT be equivalent to any rotation of the original. Otherwise it's simultaneously a rotation and a mirror, and there's no correct answer. So your validation needs:

For mirror trials: `mirroredGrid !== rotate90(original) AND mirroredGrid !== rotate180(original) AND mirroredGrid !== rotate270(original)`.

For rotation trials, no additional validation needed beyond asymmetry — if the grid is asymmetric, each rotation is visually distinct.

The difficulty scaling in Rotations is primarily grid size (3x3 → 4x4 → 5x5) and secondarily fill complexity. At higher difficulty, cells might contain different shapes rather than just filled/empty, requiring the subject to track both position AND content through the rotation.

**Dev [55]:**
Let me clarify the difficulty curve. At easy levels:
- 3x3 grid, binary fill (cell is on or off)
- Rotation amounts: 90 or 180 only
- Relatively sparse (fewer filled cells = easier visual comparison)

At hard levels:
- 5x5 grid, possibly with multiple shape types in cells
- All rotation amounts including 270
- Denser fill

For multi-shape cells: instead of binary on/off, each cell can contain one of N shapes (circle, triangle, square) or be empty. Now the subject has to track which shape is in which position through the rotation. The rotation transform applies to the GRID POSITION, not to the shapes themselves — a triangle in the top-left stays a triangle, but its position moves to the top-right (for 90° clockwise rotation).

**Maya [56]:**
Correct — the shapes are tokens at grid positions, not oriented objects. The rotation operates on the grid coordinate system. A circle at (0,0) in the original grid appears at (0,2) in a 90° clockwise rotation of a 3x3 grid. The circle itself doesn't rotate.

This distinction matters for implementation: your rotation function operates on the grid indices, not on the rendering of individual shapes.

**Dev [57]:**
Got it. Grid rotation is a coordinate transform:

```
function rotateGrid90CW(grid) {
  const n = grid.length;
  const result = Array(n).fill(null).map(() => Array(n).fill(0));
  for (let r = 0; r < n; r++) {
    for (let c = 0; c < n; c++) {
      result[c][n - 1 - r] = grid[r][c];
    }
  }
  return result;
}

function mirrorGridHorizontal(grid) {
  return grid.map(row => [...row].reverse());
}
```

For mirror trials: mirror, then optionally rotate so the subject can't just check if it's flipped left-right.

OK, let's tackle Polygons.

**Maya [58]:**
Polygons is deceptively tricky. The reference panel shows several semi-transparent shapes overlapping. The target panel shows a single shape. The subject decides: is the target shape one of the shapes from the overlapping set, or is it a different shape?

At easy levels: 2 overlapping shapes, target shape is clearly either one of them or distinctly different. At hard levels: 4-5 overlapping shapes, target might be very similar to one of the overlapping shapes but slightly different (different number of sides, slightly different proportions).

The generation requirements:
1. Generate N polygons that overlap convincingly (positioned so overlapping regions exist)
2. For "same" trials: extract one of the N shapes as the target
3. For "different" trials: generate a distractor shape that is NOT any of the N shapes but might be visually similar
4. The shapes must be drawn with semi-transparency so the overlapping structure is visible
5. Shapes should be irregular polygons, not just regular shapes — this prevents subjects from using simple heuristics like "count the sides"

**Dev [59]:**
Irregular polygons that are "similar but different" is the hard part. I'm thinking: generate polygons as vertex lists. For a polygon with N sides, place N vertices at roughly equal angular intervals around a center but with random radial variation:

```
function generatePolygon(sides, centerX, centerY, avgRadius, irregularity, prng) {
  const vertices = [];
  const angleStep = (Math.PI * 2) / sides;
  for (let i = 0; i < sides; i++) {
    const angle = angleStep * i + (prng() - 0.5) * angleStep * irregularity;
    const radius = avgRadius * (1 + (prng() - 0.5) * irregularity);
    vertices.push({
      x: centerX + Math.cos(angle) * radius,
      y: centerY + Math.sin(angle) * radius
    });
  }
  return vertices;
}
```

For "different" distractors: take one of the existing shapes and modify it. Either change the number of sides (add or remove a vertex), or perturb the vertices beyond a threshold. At easy difficulty, the distractor has a different number of sides. At hard difficulty, the distractor has the same number of sides but different vertex positions — the subject has to perceive subtle shape differences.

**Maya [60]:**
The semi-transparency rendering is important for the overlapping panel. Each polygon should be rendered with alpha ≈ 0.4, and the overlap regions will naturally darken. Different shapes should have different colors so the subject can distinguish them even where they overlap.

For the "same" trial: you show one of the shapes from the composite, and it should appear identical — same vertex positions, same proportions. The subject is essentially doing a visual extraction task: can they mentally decompose the overlapping set and match one component to the isolated target?

One scientific constraint: the isolated target shape must be shown at the SAME size and orientation as it appears in the composite. If you resize or rotate it, you're adding a mental rotation component that contaminates the construct. This is a visual matching task, not a rotation task.

**Dev [61]:**
Understood. No transform on the target shape. It's literally the same polygon vertices, drawn in the same position relative to its own center, just displayed in the target panel without the surrounding shapes.

What about the overlapping layout? I need the shapes to actually overlap convincingly without completely obscuring each other. I'm thinking: place shape centers within a bounded region, ensuring each center is close enough to at least one other center to create overlap, but not so close that shapes are concentric.

```
function placeOverlappingShapes(n, bounds, minOverlap, maxOverlap, prng) {
  const centers = [];
  const avgRadius = bounds.size * 0.3;
  // First shape at center
  centers.push({ x: bounds.cx, y: bounds.cy });
  // Subsequent shapes placed with controlled offset from existing shapes
  for (let i = 1; i < n; i++) {
    const ref = centers[Math.floor(prng() * centers.length)];
    const angle = prng() * Math.PI * 2;
    const dist = avgRadius * (minOverlap + prng() * (maxOverlap - minOverlap));
    centers.push({
      x: ref.x + Math.cos(angle) * dist,
      y: ref.y + Math.sin(angle) * dist
    });
  }
  return centers;
}
```

**Maya [62]:**
That's a reasonable approach. Now let's move to the scoring formulas and make sure we have them pinned for every task. I want to go through all 12 and confirm the score computation, because if we get this wrong, the entire assessment is invalidated.

Let me list them:

1. **Spatial Span:** Average of difficulty levels (sequence lengths) on correct trials. Float value, typically 2.0 to 9.0+.
2. **Token Search:** Average number of tokens correctly found per problem. Float value.
3. **Number Ladder:** Average of difficulty levels on correct trials. Same structure as Spatial Span.
4. **Paired Associates:** Average of difficulty levels on correct trials. Same structure.
5. **Rotations:** Sum of (difficulty level × correct[1]/incorrect[-1]) per trial. Integer.
6. **Polygons:** Same formula as Rotations.
7. **Odd One Out:** Sum of (difficulty level × correct[1]/incorrect[-1]) per trial.
8. **Spatial Planning:** Sum of efficiency points per puzzle (MAX_POINTS - excess moves, floor 0).
9. **Feature Match:** Sum of (difficulty level × correct[1]/incorrect[-1]) per trial.
10. **Double Trouble:** Correct count minus incorrect count. Integer.
11. **Grammatical Reasoning:** Correct count minus incorrect count. Integer.
12. **Digit Span:** Average of difficulty levels on correct trials. Same as Spatial Span.

**Dev [63]:**
Let me map those to scoring function signatures:

```
// Type A: Staircase average (Memory domain + Digit Span)
function scoreStaircaseAvg(correctLevels) {
  if (correctLevels.length === 0) return 0;
  return correctLevels.reduce((a, b) => a + b, 0) / correctLevels.length;
}

// Type B: Weighted correct-minus-penalty (Reasoning domain + Feature Match)
function scoreWeightedCMP(trials) {
  return trials.reduce((sum, t) =>
    sum + (t.correct ? t.level : -t.level), 0);
}

// Type C: Simple correct-minus-incorrect (Double Trouble, Grammatical Reasoning)
function scoreCMI(trials) {
  return trials.reduce((sum, t) =>
    sum + (t.correct ? 1 : -1), 0);
}

// Type D: Spatial Planning (efficiency sum)
function scoreSpatialPlanning(puzzles, maxPoints) {
  return puzzles.reduce((sum, p) =>
    sum + Math.max(0, maxPoints - (p.moves - p.optimal)), 0);
}

// Type E: Token Search (average tokens found)
function scoreTokenSearch(problemScores) {
  if (problemScores.length === 0) return 0;
  return problemScores.reduce((a, b) => a + b, 0) / problemScores.length;
}
```

Five scoring functions covering all 12 tasks. Type A is the most common.

**Maya [64]:**
Wait — I need to reconsider the weighted scoring for Type B. Let me think about whether the penalty for incorrect answers is the difficulty level or a flat penalty. For Rotations and Polygons, I believe incorrect answers cost a flat amount (maybe 1 point), not the difficulty level. If incorrect answers cost the difficulty level, a hard trial that the subject guesses wrong on would be devastating, which creates a perverse incentive to skip hard trials. Let me correct:

**Rotations/Polygons:** Correct = +level points. Incorrect = -1 point (flat penalty, not level-scaled).

**Odd One Out:** Correct = +level points. Incorrect = -1 point.

**Feature Match:** Correct = +1 point. Incorrect = -1 point. But the difficulty level determines the speed at which the subject can accumulate points, not the point value per trial.

Actually — I need to be more careful here. Let me reconsider Feature Match. The score range is 6 to 289. If it's just +1/-1 per trial over 90 seconds, and subjects can realistically do maybe 50-80 trials, the range would be roughly -80 to +80. That doesn't match 6 to 289.

The score must be cumulative with difficulty weighting. Perhaps: correct = +level, incorrect = -1. At higher difficulty levels, you earn more per correct answer, so fast/accurate subjects at high difficulty accumulate much faster.

**Dev [65]:**
Let me recalculate. If Feature Match difficulty goes from 1 to, say, 20, and a subject does 40 trials at an average difficulty of ~10, all correct: 40 × 10 = 400. That's above 289. So maybe the difficulty scale is 1 to ~7, or the scoring formula is different. Without the exact reference, let me set up the Type B function to be parameterized:

```
function scoreWeightedCMP(trials, config) {
  return trials.reduce((sum, t) => {
    if (t.correct) {
      return sum + (config.correctWeight === 'level' ? t.level : config.correctWeight);
    } else {
      return sum + (config.incorrectWeight === 'level' ? -t.level : -config.incorrectWeight);
    }
  }, 0);
}
```

Where `config` might be:
- Rotations: `{ correctWeight: 'level', incorrectWeight: 1 }`
- Feature Match: `{ correctWeight: 'level', incorrectWeight: 1 }`
- Double Trouble: `{ correctWeight: 1, incorrectWeight: 1 }`

This way you can tune each task's scoring independently, and when we have the reference data to calibrate against, we adjust the config.

**Maya [66]:**
That's the right engineering approach — make scoring configurable per task rather than hardcoded. We WILL need to calibrate against reference data. The score ranges I gave you are approximate and come from published norms. We'll iterate on the exact formulas once we can compare outputs.

Let me move to the task-specific scientific constraints that CANNOT be simplified. These are the things that, if you cut corners on, invalidate the assessment:

**Double Trouble (Stroop):** The four trial types MUST appear in controlled proportions. CC (congruent word, congruent response), CI (congruent word, incongruent response), IC (incongruent word, congruent response), II (incongruent word, incongruent response). The Stroop effect manifests in the RT and accuracy difference between congruent and incongruent conditions. If you over-represent one condition, you bias the score.

The standard approach: generate a trial list with equal proportions of all four types, shuffled randomly. Over 90 seconds, a subject might complete 40-60 trials. Pre-generate enough trials (say, 100) so you never run out.

**Dev [67]:**
For Double Trouble stimulus generation, I need to understand the trial structure precisely. What's the word, what's the color, and what are the response options?

**Maya [68]:**
Here's the structure of a Double Trouble trial:

**Display:** A word is shown in a mismatched ink color. For example, the word "RED" printed in blue ink.

**Target:** The word that appears (e.g., "RED").

**Response options:** Two words are shown at the bottom. The subject must select the word whose INK COLOR matches the MEANING of the target word. So if the target is "RED" (in blue ink), the subject needs to find the response option printed in red ink.

The trial types are defined by the relationship between the target and the correct response:
- **CC (Congruent-Congruent):** The correct response word is written in its own color. E.g., correct response is the word "RED" in red ink.
- **CI (Congruent-Incongruent):** The correct response word is written in a different color. E.g., correct response is the word "GREEN" in red ink.
- **IC (Incongruent-Congruent):** The distractor is congruent (word matches its ink).
- **II (Incongruent-Incongruent):** Neither response option is congruent.

The cognitive interference comes from having to ignore the word's text and attend to its ink color, while simultaneously matching that to the MEANING of the target word. The CC and II conditions create different levels of interference.

**Dev [69]:**
Let me work through a concrete example. Colors available: red, blue, green, yellow. For a trial:

1. Pick a target word (e.g., "RED") and an ink color for it (must be different: e.g., blue). So the display shows RED in blue.
2. The "correct" meaning is RED. So the subject needs to find a response option with RED ink.
3. Generate two response options:
   - Correct: a word (any word) printed in RED ink. If it's CC, the word is "RED" (matching its own ink). If it's CI, the word is something else like "GREEN" (in red ink).
   - Distractor: a word printed in a different color. If the distractor is IC (congruent), it's a word matching its own ink, like "BLUE" in blue. If II (incongruent), it doesn't match, like "YELLOW" in blue.

Is that the right decomposition?

**Maya [70]:**
That's the correct decomposition. The generation algorithm for a single trial:

```
1. Pick targetWord from color set (e.g., "RED")
2. Pick targetInk from color set, where targetInk ≠ targetWord (e.g., blue)
3. correctInk = targetWord (because subject matches target's MEANING to response INK)
4. For CC correct response: correctWord = correctInk (word matches its own ink)
   For CI correct response: correctWord ≠ correctInk (word differs from its own ink)
5. Pick distractorInk ≠ correctInk
6. For IC distractor: distractorWord = distractorInk
   For II distractor: distractorWord ≠ distractorInk
7. Randomly place correct/distractor on left/right
```

Pre-generate 100+ trials with balanced type distribution, shuffled.

**Dev [71]:**
Clean. I'll implement that as a trial generator. Now — Grammatical Reasoning. What's the full specification for that?

**Maya [72]:**
Grammatical Reasoning presents a statement about the spatial relationship between two shapes, and the subject judges whether the statement is true or false given the visual display.

**Display:** Two shapes arranged vertically or horizontally. For example, a circle above a square.

**Statement:** A sentence like "Circle is not below square." The subject evaluates this as TRUE or FALSE.

The syntactic complexity varies across dimensions:
1. **Active vs. Passive:** "Circle is above square" vs. "Square is below circle"
2. **Affirmative vs. Negative:** "Circle is above square" vs. "Circle is not above square"
3. **Congruent vs. Reversed:** Does the physical arrangement match the sentence's reading order? "Circle above square" when circle is indeed on top (congruent) vs. when square is on top (reversed).

There are 2×2×2 = 8 syntactic combinations, and for each, the answer can be TRUE or FALSE. Pre-generate a balanced set of all combinations and shuffle.

**Dev [73]:**
The generation is straightforward:

```
function generateGrammaticalTrial(prng) {
  const shapes = ['circle', 'square'];
  const relations = ['above', 'below'];

  // Actual arrangement
  const topShape = prng() < 0.5 ? 'circle' : 'square';
  const bottomShape = topShape === 'circle' ? 'square' : 'circle';

  // Sentence components
  const isPassive = prng() < 0.5;
  const isNegated = prng() < 0.5;
  const sentenceSubject = prng() < 0.5 ? 'circle' : 'square';
  const sentenceObject = sentenceSubject === 'circle' ? 'square' : 'circle';
  const relation = prng() < 0.5 ? 'above' : 'below';

  // Build sentence
  let sentence;
  if (isPassive) {
    sentence = `${sentenceObject} is ${isNegated ? 'not ' : ''}${relation === 'above' ? 'below' : 'above'} ${sentenceSubject}`;
  } else {
    sentence = `${sentenceSubject} is ${isNegated ? 'not ' : ''}${relation} ${sentenceObject}`;
  }

  // Determine truth value
  const actualRelation = topShape === sentenceSubject ? 'above' : 'below';
  let isTrue = (actualRelation === relation);
  if (isNegated) isTrue = !isTrue;

  return { topShape, bottomShape, sentence, correctAnswer: isTrue };
}
```

Pre-generate 100 trials, balanced across the 8 syntactic conditions. Each condition appears ~12-13 times.

**Maya [74]:**
Check the passive voice logic carefully. "Circle is above square" in passive becomes "Square is above circle" — wait, no. The passive of "Circle is above square" would be... actually, spatial prepositions don't have a traditional passive voice. What we really mean is:

- **Standard order:** "Circle is above square" (subject first, then spatial relation, then object)
- **Reversed order:** "Square is below circle" (restating the same fact with swapped subject/object and inverted relation)

So it's not true grammatical passive — it's relational inversion. "A is above B" ≡ "B is below A." The cognitive load comes from the negation and the relational inversion interacting. "Square is not below circle" when circle IS above square — the subject has to unpack the negation AND the relational flip.

Make sure your truth-value computation handles the inversion correctly. The sentence "Square is below circle" is TRUE when circle is above square. This is the case most people get wrong in implementation.

**Dev [75]:**
Good catch. Let me redo the truth computation more carefully:

```
function computeTruth(topShape, sentence) {
  // Parse: "{subject} is [not] {relation} {object}"
  // Evaluate: is the stated relation between subject and object true?

  // The actual spatial fact:
  // topShape is above bottomShape (always)

  // If sentence says "X is above Y":
  //   True iff X === topShape (X is literally above Y)
  // If sentence says "X is below Y":
  //   True iff X !== topShape (X is literally below Y, i.e., X is bottomShape)

  // Then apply negation
}
```

The key insight: the truth of the base relation depends only on (1) which shape is the sentence subject, (2) the stated relation (above/below), and (3) which shape is physically on top. Negation flips the result. There's no separate "passive" transform — it's just whether you say "above" or "below."

**Maya [76]:**
Right. To fully enumerate:

| Top shape | Sentence | Base truth | Negated truth |
|-----------|----------|------------|---------------|
| Circle | "Circle is above square" | TRUE | FALSE |
| Circle | "Circle is below square" | FALSE | TRUE |
| Circle | "Square is above circle" | FALSE | TRUE |
| Circle | "Square is below circle" | TRUE | FALSE |

And the same table mirrored for when Square is on top. Ensure your implementation matches all 8 rows (4 × 2 negation states) correctly. Unit test this exhaustively.

**Dev [77]:**
I'll write a test that enumerates all 16 combinations (2 arrangements × 2 subjects × 2 relations × 2 negation states) and verifies each. That's a small enough truth table to hardcode the expected values.

Let's move on to architecture organization. We've got 12 task engines, 5 scoring functions, the staircase system, the timed adaptive system, the PRNG, the Canvas/input layer, the timer. How do we organize this in a single HTML file without it becoming unreadable?

**Maya [78]:**
Before we discuss file organization, I want to establish the build order. Which tasks should we implement first? From a scientific validation standpoint, we should build one task from each domain first, prove the architecture works, and then fill in the remaining tasks. My recommendation:

1. **Spatial Span** (Memory) — simplest adaptive staircase, establishes the Canvas grid interaction pattern
2. **Double Trouble** (Concentration) — simplest timed task, no adaptive difficulty, tests the Stroop rendering
3. **Rotations** (Reasoning) — tests timed + adaptive + procedural stimulus generation
4. **Digit Span** (Verbal) — tests number pad input, similar staircase to Spatial Span

These four give us one task per domain and exercise every major subsystem: staircase, timed execution, Canvas rendering, multiple input modes, stimulus generation, and all scoring types except Spatial Planning's efficiency score.

**Dev [79]:**
Agreed. That's a smart order. Spatial Span is the right starting point — it's the simplest task mechanically but it proves out the adaptive staircase, Canvas grid rendering, hit detection, sequence input handling, and the timing of stimulus presentation (sequence flashing). If the architecture is wrong, we'll find out fast.

For file organization within the single HTML, I'm thinking sections delineated by comments, roughly:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Cognitive Assessment Platform</title>
  <style>
    /* === STYLES === */
  </style>
</head>
<body>
  <canvas id="taskCanvas"></canvas>

  <script>
  // ============================================================
  // SECTION 1: UTILITIES
  // - PRNG (mulberry32)
  // - Timer
  // - Canvas coordinate helpers
  // - Hit region system
  // - Pointer input abstraction
  // - Shuffle, array helpers
  // ============================================================

  // ============================================================
  // SECTION 2: ADAPTIVE ENGINES
  // - Staircase (shared by Memory domain + Digit Span)
  // - Timed Adaptive (shared by Reasoning domain + Feature Match)
  // ============================================================

  // ============================================================
  // SECTION 3: SCORING FUNCTIONS
  // - scoreStaircaseAvg (Type A)
  // - scoreWeightedCMP (Type B)
  // - scoreCMI (Type C)
  // - scoreSpatialPlanning (Type D)
  // - scoreTokenSearch (Type E)
  // ============================================================

  // ============================================================
  // SECTION 4: SHARED RENDERING
  // - Shape drawing primitives
  // - Grid rendering
  // - Number pad rendering
  // - Timer bar rendering
  // - Transition screens
  // ============================================================

  // ============================================================
  // SECTION 5: TASK ENGINES (one subsection per task)
  // 5.1  Spatial Span
  // 5.2  Token Search
  // 5.3  Number Ladder
  // 5.4  Paired Associates
  // 5.5  Rotations
  // 5.6  Polygons
  // 5.7  Odd One Out
  // 5.8  Spatial Planning
  // 5.9  Feature Match
  // 5.10 Double Trouble
  // 5.11 Grammatical Reasoning
  // 5.12 Digit Span
  // ============================================================

  // ============================================================
  // SECTION 6: TASK ORCHESTRATOR
  // - Task sequencing
  // - Inter-task transitions
  // - Result collection
  // - Session management
  // ============================================================
  </script>
</body>
</html>
```

Each task engine has the same interface:

```
const TaskSpatialSpan = {
  init(config, prng) { ... },    // set up state
  start() { ... },                // begin the task
  render(ctx) { ... },            // draw current frame
  handleInput(action) { ... },    // process user input
  update(dt) { ... },             // per-frame logic
  getResults() { ... },           // return score + trial data
  cleanup() { ... }               // teardown
};
```

The orchestrator calls `init → start → [render + update + handleInput loop] → getResults → cleanup` for each task in sequence.

**Maya [80]:**
That interface is clean. The `config` parameter to `init` should include the PRNG seed so the task can create its own seeded PRNG instance. And `getResults` should return the full trial-level data, not just the final score. We need:

```
{
  taskId: 'spatial_span',
  score: 5.2,
  trials: [
    { level: 4, correct: true, rt: null, timestamp: ... },
    { level: 5, correct: true, rt: null, timestamp: ... },
    { level: 6, correct: false, rt: null, timestamp: ... },
    ...
  ],
  metadata: {
    seed: 12345,
    startTime: ...,
    endTime: ...,
    visibilityChanges: [...],
    terminationReason: 'consecutive_floor_failures'
  }
}
```

Sam needs the trial-level data for validity detection and psychometric analysis. Jordan needs the score for reporting. The full data goes into the JSON export.

**Dev [81]:**
Understood. Every task engine returns that full data structure. The trial-level data includes everything needed to reproduce and analyze the assessment.

One thing I want to nail down: the render loop architecture. I'm going with a single `requestAnimationFrame` loop that runs throughout the entire assessment session. The orchestrator sets a `currentTask` pointer, and the loop delegates to whatever task is active:

```
let currentTask = null;

function gameLoop(timestamp) {
  if (!currentTask) {
    requestAnimationFrame(gameLoop);
    return;
  }

  const dt = timestamp - lastTimestamp;
  lastTimestamp = timestamp;

  // Clear
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Update
  currentTask.update(dt);

  // Check termination
  if (currentTask.isComplete()) {
    const results = currentTask.getResults();
    resultStore.push(results);
    currentTask.cleanup();
    currentTask = orchestrator.nextTask();
    if (currentTask) currentTask.start();
    requestAnimationFrame(gameLoop);
    return;
  }

  // Render
  hitRegions.length = 0;
  currentTask.render(ctx);

  requestAnimationFrame(gameLoop);
}
```

The `hitRegions` array gets cleared and rebuilt every frame inside the task's `render` call. Pointer events check against the current frame's hit regions.

**Maya [82]:**
There's a subtlety with the completion check. For untimed tasks (Memory domain), `isComplete()` depends on the staircase's `terminated` flag. For timed tasks, it depends on `Timer.isExpired()`. But there's also a user-initiated completion possibility: what if the subject wants to skip or quit a task? In clinical settings, that's sometimes necessary — a subject becomes distressed or confused. We need a bail-out mechanism that records the incomplete attempt rather than silently discarding it.

**Dev [83]:**
I'll add a global "exit task" gesture — maybe a persistent small button in the corner that the task's render doesn't overlap. Tapping it sets `currentTask.forceTerminate = true`, which `isComplete()` checks. The `getResults()` call still returns whatever data was collected, and `metadata.terminationReason` becomes `'user_exit'` instead of `'completed'` or `'time_expired'` or `'consecutive_floor_failures'`.

The orchestrator treats a user-exited task the same as a completed one — it moves to the next task. The incomplete data is preserved for the clinician to interpret.

**Maya [84]:**
Good. And the clinician-facing report should flag user-exited tasks clearly. But that's Jordan and Rae's concern, not ours right now.

Let me raise one more scientific constraint about the Memory domain tasks. The untimed tasks don't have a global timer, but individual stimulus presentations ARE timed. In Spatial Span, the sequence flashes one box at a time, each for approximately 1 second, with a 500ms gap between flashes. In Number Ladder, the numbers appear simultaneously for about 2 seconds. In Paired Associates, each box reveals its object for about 2 seconds.

These presentation durations are fixed — they're part of the psychometric calibration. If you show the stimulus for longer, the task becomes easier and scores are inflated. If shorter, scores are deflated. The exact durations should be configurable constants, not hardcoded magic numbers buried in the render function.

**Dev [85]:**
I'll put them in a task-specific config object:

```
const SPATIAL_SPAN_CONFIG = {
  startLevel: 4,
  floor: 2,
  gridSize: 9,         // number of boxes
  gridCols: 3,
  flashDuration: 1000, // ms per box in sequence
  flashGap: 500,       // ms between flashes
  preSequenceDelay: 1000, // ms before sequence starts
  postSequenceDelay: 500  // ms after sequence before input enabled
};

const NUMBER_LADDER_CONFIG = {
  startLevel: 4,
  floor: 3,
  displayDuration: 2000,  // ms that numbers are visible
  gridCols: 5,
  gridRows: 5
};

const PAIRED_ASSOCIATES_CONFIG = {
  startLevel: 3,
  floor: 2,
  revealDuration: 2000,   // ms per box reveal
  revealGap: 500
};
```

Every timing value is a named constant. You can tweak them during calibration.

**Maya [86]:**
Perfect. Now, Spatial Span specifically — I need to clarify the grid layout. The original Corsi Block-Tapping Task uses an IRREGULAR grid — the blocks are NOT in a neat 3×3 arrangement. They're scattered semi-randomly across the field. This is intentional: a regular grid allows subjects to encode positions using a verbal strategy ("top-left, middle, bottom-right") rather than purely spatial memory, which corrupts the spatial memory construct.

However, the digital adaptation we're referencing (Cambridge Brain Sciences version) DOES use a more regular layout — approximately a 4×5 or similar grid of boxes. So we have a choice: faithful to the original Corsi (irregular), or faithful to the digital reference (regular grid).

**Dev [87]:**
That's a scientific call, not an engineering one. What do you recommend?

**Maya [88]:**
For our purposes — matching the digital reference platform — use a regular grid layout. The Cambridge Brain Sciences / Creyos implementation uses a grid of boxes, and since our stated goal is "100% or better vs. the comparison platform," we should match their paradigm. The Corsi irregular layout is more construct-valid in theory, but we'd lose comparability.

I'll note this as a known divergence from the classical paradigm. If we ever want a "research mode" with the irregular Corsi layout, we can add it as a config option. But the default should match the reference.

**Dev [89]:**
Roger. Regular grid, configurable box count. The box count for Spatial Span is typically 9 boxes (3×3) or 16 boxes (4×4). The sequence flashes a subset of those boxes. Do you know which grid size the reference uses?

**Maya [90]:**
The reference uses approximately 16-20 boxes in an irregular arrangement, but since we're regularizing it, a 4×4 grid (16 boxes) is a good match. The sequence length starts at 4 and scales up, so you need enough boxes that the sequence can't be trivially tracked. With 16 boxes and a sequence of length 7+, there's enough spatial complexity.

Actually — wait. The grid size should be fixed regardless of difficulty. You don't add more boxes as difficulty increases. You increase the SEQUENCE LENGTH within the same grid. The grid is always 16 boxes. At level 4, 4 of those 16 boxes flash in sequence. At level 8, 8 of those 16 boxes flash. The boxes selected for the sequence must be unique (no repeats within a sequence).

**Dev [91]:**
Got it. Fixed grid, variable sequence. The stimulus generator picks N unique box indices from the 16 available:

```
function generateSpatialSpanSequence(level, gridSize, prng) {
  const indices = Array.from({ length: gridSize }, (_, i) => i);
  // Fisher-Yates shuffle then take first 'level' elements
  for (let i = indices.length - 1; i > 0; i--) {
    const j = Math.floor(prng() * (i + 1));
    [indices[i], indices[j]] = [indices[j], indices[i]];
  }
  return indices.slice(0, level);
}
```

The sequence is presented by flashing each box in order. The subject then taps the boxes in the same order. We compare the subject's tap sequence to the generated sequence — exact order match is required.

**Maya [92]:**
Exact order match, and partial credit is NOT given. If the sequence is [3, 7, 1, 12] and the subject taps [3, 7, 1, 15], that's a failure — the trial is scored as incorrect. The staircase decrements difficulty. There's no "you got 3 out of 4 right" partial scoring.

However — and this is important for UX — the subject should be able to SEE which boxes they've tapped so far. Highlight tapped boxes in sequence. And they should be able to complete their entire response before the correctness check fires. Don't interrupt them at the first wrong tap. Let them tap the full sequence length, THEN evaluate.

**Dev [93]:**
Noted. The input mode for Spatial Span collects N taps (where N = current sequence length), shows visual feedback for each tap (highlight with sequence number), and evaluates only after the Nth tap. There might also be a "clear" or "undo last" button — I've seen that in some implementations. Include or exclude?

**Maya [94]:**
Exclude undo. The reference platform does not have undo. Once you tap a box, it's committed. This is part of the task — you need to be confident in your spatial memory before acting. An undo button would change the cognitive strategy from "recall then act" to "act then correct," which is a different construct.

**Dev [95]:**
Fair enough. No undo. Tap N boxes, evaluate, show result feedback briefly (correct/incorrect flash), then proceed to next trial.

Let's talk about Paired Associates, since it's related to Spatial Span but with objects. How does the reveal sequence work?

**Maya [96]:**
Paired Associates works in phases:

**Study phase:** N boxes are shown on screen. The boxes open one at a time in sequence, each revealing an object (shape/icon/pattern) for a fixed duration. Then the box closes. After all boxes have been revealed, there's a brief delay.

**Test phase:** An object is shown (e.g., a star) and the subject must tap the box where that object was hidden. This is repeated for each object.

The adaptive difficulty controls the number of box-object pairs (starting at 3, floor 2). All objects must be unique — no duplicates. The test phase presents objects in a random order (not the same order as the study phase reveal).

A trial is "correct" if ALL objects are placed in the correct boxes. If any single object is misplaced, the entire trial is incorrect for staircase purposes.

**Dev [97]:**
That all-or-nothing trial scoring for Paired Associates — is that confirmed? With 6+ pairs, getting them ALL right is very hard. One miss tanks the whole trial?

**Maya [98]:**
Let me reconsider. In some implementations, the staircase evaluates per-problem (all pairs correct = advance, any error = decrease). In others, the scoring might be more granular. Given that the final score is "average of correct difficulty levels," the definition of "correct" matters.

For this paradigm — yes, all-or-nothing for the staircase. The entire set of pairs at a given level constitutes one trial. If you recall 5 out of 6 correctly, the trial is scored as incorrect, and difficulty decreases. This is consistent with the reference implementation. The task IS supposed to be hard at higher levels — that's why it's adaptive. The average of correct levels will be pushed down by the all-or-nothing criterion, which is how the score distribution gets its spread.

For the detailed trial log, we should record WHICH pairs were correct and which were wrong, even though the staircase only cares about the binary outcome. That granular data is useful for analysis.

**Dev [99]:**
Got it. For objects to display in the boxes — what are we using? I need to generate or render objects. Are these:
(a) Simple colored shapes (circle, square, triangle, star, diamond, heart, etc.)
(b) Abstract patterns (stripes, dots, checkerboard)
(c) Recognizable icons (apple, house, car)
(d) Some combination?

**Maya [100]:**
The reference uses simple colored geometric shapes — circles, triangles, squares, stars, diamonds, etc. in various colors. These are ideal because they're language-independent (important for cross-cultural validity), quickly recognizable, and easy to render on Canvas without needing image assets.

Use at least 12-15 unique shape-color combinations so that at the highest difficulty levels (6-8 pairs), you have enough distinct objects without repetition. The objects for each trial should be randomly selected from the pool using the PRNG, and they must be visually distinct enough that the task measures spatial memory, not perceptual discrimination.

Don't use objects that are too similar (e.g., a red circle and a red oval). Make the visual differences obvious — color AND shape should both differ between objects in the same trial.

**Dev [101]:**
I'll build a pool like:

```
const OBJECTS = [
  { shape: 'circle',   color: '#e74c3c' },  // red circle
  { shape: 'square',   color: '#3498db' },  // blue square
  { shape: 'triangle', color: '#2ecc71' },  // green triangle
  { shape: 'star',     color: '#f1c40f' },  // yellow star
  { shape: 'diamond',  color: '#9b59b6' },  // purple diamond
  { shape: 'heart',    color: '#e67e22' },  // orange heart
  { shape: 'circle',   color: '#3498db' },  // blue circle
  { shape: 'square',   color: '#e74c3c' },  // red square
  { shape: 'triangle', color: '#f1c40f' },  // yellow triangle
  { shape: 'star',     color: '#2ecc71' },  // green star
  { shape: 'diamond',  color: '#e67e22' },  // orange diamond
  { shape: 'hexagon',  color: '#9b59b6' },  // purple hexagon
  { shape: 'pentagon', color: '#e74c3c' },  // red pentagon
  { shape: 'cross',    color: '#3498db' },  // blue cross
  { shape: 'arrow',    color: '#2ecc71' },  // green arrow
];
```

For each trial, shuffle and take the first N. Since each object differs in at least shape OR color (and most differ in both), they're easily distinguishable.

**Maya [102]:**
That pool looks good. Ensure no two objects in the same trial have both the same shape AND same color — but with this pool, as long as you don't have duplicates, that's guaranteed since each entry is unique.

Now, I want to raise the topic of Feature Match before we wrap up, because it has a specific rendering challenge.

Feature Match shows two grids of abstract shapes side by side. The subject determines if they're identical or if there's a difference. At easy levels: small grids (2×2), large/simple shapes, obvious differences. At hard levels: large grids (4×4 or 5×5), smaller shapes, subtle differences (one shape rotated, one color changed, one shape swapped).

The difficulty scales along two axes:
1. Grid size (more shapes = more to compare)
2. Difference subtlety (at low difficulty, a shape is completely different; at high difficulty, a shape might differ in only one feature)

For "different" trials, exactly ONE element differs between the two grids. For "same" trials, they're pixel-identical. The subject needs to find the one difference (or confirm there is none) under time pressure.

**Dev [103]:**
The "spot the difference" paradigm. For rendering, I generate one grid and then for "different" trials, modify exactly one cell. The grids need to be positioned side-by-side with enough separation that the subject can compare them without visual merging.

```
function generateFeatureMatchTrial(level, prng) {
  const gridSize = Math.min(2 + Math.floor(level / 3), 5); // 2×2 to 5×5
  const grid = [];

  for (let i = 0; i < gridSize * gridSize; i++) {
    grid.push({
      shape: SHAPES[Math.floor(prng() * SHAPES.length)],
      color: COLORS[Math.floor(prng() * COLORS.length)],
      rotation: Math.floor(prng() * 4) * 90
    });
  }

  const isDifferent = prng() < 0.5;
  let modifiedGrid = grid.map(item => ({ ...item }));
  let diffIndex = -1;

  if (isDifferent) {
    diffIndex = Math.floor(prng() * grid.length);
    if (level < 5) {
      // Easy: change shape entirely
      let newShape;
      do { newShape = SHAPES[Math.floor(prng() * SHAPES.length)]; }
      while (newShape === grid[diffIndex].shape);
      modifiedGrid[diffIndex].shape = newShape;
    } else {
      // Hard: change one feature subtly (rotation or color shade)
      modifiedGrid[diffIndex].rotation = (grid[diffIndex].rotation + 90) % 360;
    }
  }

  return {
    leftGrid: grid,
    rightGrid: modifiedGrid,
    isDifferent,
    diffIndex,
    gridSize
  };
}
```

**Maya [104]:**
The proportion of "same" vs "different" trials should be roughly 50/50, controlled by the PRNG. Don't let the proportion drift too far — if a subject gets 10 "different" trials in a row, they'll develop a response bias. The `prng() < 0.5` approach is fine probabilistically, but you might want to enforce balance over every 10-trial block.

Also, the response modality matters. After the grids are shown, the subject taps "SAME" or "DIFFERENT" — they do NOT tap on the specific cell that differs. This is a rapid visual comparison task, not a search task. Forcing them to identify the specific cell would be a different cognitive construct.

**Dev [105]:**
Understood — binary response only. Two large buttons below the grids: "SAME" and "DIFFERENT." No spatial identification.

For the 50/50 balance, I'll pre-generate trial types in balanced blocks:

```
function generateTrialTypes(count, prng) {
  const types = [];
  for (let i = 0; i < count; i += 10) {
    const block = Array(5).fill(true).concat(Array(5).fill(false));
    shuffle(block, prng);
    types.push(...block);
  }
  return types.slice(0, count);
}
```

This guarantees exactly 5 same + 5 different per 10-trial block.

**Maya [106]:**
Good. That block-balanced approach is standard in experimental psychology. Apply the same pattern to Double Trouble's CC/CI/IC/II trial types (balanced blocks of 4).

I think we've covered the major topics. Let me summarize the key decisions and outstanding items.

**Dev [107]:**
Before you summarize — one more thing. Number Ladder. The stimulus presentation is unique: numbered squares appear at random grid positions, the subject sees them briefly, they disappear, and then the subject must tap the POSITIONS in ascending numerical order. The numbers are visible only during the presentation phase. During recall, the grid is blank — the subject taps empty grid cells.

The challenge: the subject must remember both the positions AND the numbers associated with them, then recall in numerical order. This is a different memory encoding than Spatial Span (which is pure sequential position memory).

**Maya [108]:**
Correct. Number Ladder (Monkey Ladder in the reference) is a spatial-numerical binding task. The generation is:

1. Create an N×M grid (typically 5×5 or 6×6 — larger than Spatial Span's grid because positions need more spread).
2. Pick `level` unique random positions.
3. Assign numbers 1 through `level` to those positions.
4. Display all numbered squares simultaneously for the presentation duration (~2000ms at easy, potentially less at harder levels — check whether presentation duration is fixed or adaptive).
5. Hide all numbers.
6. Subject taps positions in ascending numerical order (tap where "1" was, then where "2" was, etc.).
7. If they tap a wrong position at any point, the trial is failed immediately — no "finish the sequence."

Wait — actually, I need to verify point 7. Does the recall terminate on first error, or does the subject complete the full sequence? This affects scoring. In the reference, I believe it terminates on first error — you don't get to continue tapping after a mistake.

**Dev [109]:**
That makes a difference for UX feedback. If it terminates on first error, the subject gets immediate feedback (the correct position flashes or is revealed) and the trial ends. The staircase then adjusts. This is different from Spatial Span where the subject taps the full sequence before evaluation.

**Maya [110]:**
The immediate termination on error is the correct behavior for Number Ladder. The rationale: in Spatial Span, the sequence is the SAME ORDER as presentation — you're recalling a temporal sequence. In Number Ladder, you're reconstructing an ORDER that's different from the spatial layout — you need to map numbers to positions and traverse them in numerical order. Allowing continued taps after an error would let subjects use elimination strategy ("well, 3 wasn't there, so try over here"), which measures a different construct.

So: tap the correct position → highlight it as confirmed → advance to next number. Tap the wrong position → reveal the correct position → trial ends → staircase adjusts.

**Dev [111]:**
Got it. The recall state machine for Number Ladder is:

```
State: AWAITING_TAP(currentNumber)
  On tap at position P:
    If P === positionOf(currentNumber):
      highlight P as correct
      If currentNumber === level:
        → TRIAL_COMPLETE (correct)
      Else:
        → AWAITING_TAP(currentNumber + 1)
    Else:
      reveal correct position of currentNumber
      → TRIAL_COMPLETE (incorrect)
```

Compared to Spatial Span:

```
State: COLLECTING_TAPS(tappedSoFar)
  On tap at position P:
    add P to tappedSoFar
    If tappedSoFar.length === sequenceLength:
      evaluate full sequence
      → TRIAL_COMPLETE (correct or incorrect)
```

Different state machines, same staircase wrapper. This is clean.

**Maya [112]:**
One more task to address: Token Search's visual presentation. Each box in Token Search either contains a token or doesn't. The subject can't tell which is which until they open a box. When they open a box with a token, the token is shown and the box remains "open" (visually distinct). When they open the empty box, the problem ends and resets.

Wait — I need to correct myself. Opening the empty box doesn't end the problem. The problem ends when ALL tokens are found OR when the subject opens a box they've already opened (revisit error). The empty box is just an unproductive search — it wastes a move but doesn't constitute an error. The specific error is REVISITING a previously searched box (they forgot they already looked there).

**Dev [113]:**
So the box states are:
- **Closed**: untouched, unknown contents
- **Opened (token found)**: was searched, contained a token, now depleted
- **Opened (empty)**: was searched, was empty, but this is not an error

And the error is tapping a box that's already in state "Opened (token found)" or "Opened (empty)" — any revisit is the error, regardless of what the box contained?

**Maya [114]:**
Let me think about this more carefully. In the standard Self-Ordered Search task:

- Each box can be opened by tapping it.
- If the box has a token the subject hasn't found yet: success, token is collected, box is now depleted.
- If the box has already been opened in this search round: ERROR — revisit. The subject forgot they already checked that box.
- If the box is empty: no token, but not an error. The subject continues searching.

Actually, there's a subtlety in how Token Search works at the problem level. Let me restate:

Each "problem" at level N has N boxes. There are exactly N-1 tokens (one box is always empty). The subject searches for tokens one at a time. After finding a token, ALL boxes close again (including ones previously searched). The subject must find the NEXT token by opening a box — but they must NOT reopen a box where a token was already found. That's the memory component: remembering which boxes have already yielded tokens.

The all-boxes-close-after-each-find is the key mechanic. The subject doesn't see which boxes are depleted. They must remember.

**Dev [115]:**
That changes the implementation significantly. After each token find, the visual resets — all boxes look identical again. The subject's only guide is their memory of which boxes they already found tokens in. If they reopen one of those depleted boxes, that's the error.

```
State: SEARCHING(depletedBoxes, tokensFound)
  All boxes rendered as closed (identical appearance)
  On tap box B:
    If B is in depletedBoxes:
      → ERROR: revisit. Problem ends.
    Else if B contains a token:
      Show token briefly
      depletedBoxes.add(B)
      tokensFound++
      If tokensFound === nTokens:
        → PROBLEM_COMPLETE (all found)
      Else:
        close all boxes again
        → SEARCHING(depletedBoxes, tokensFound + 1)
    Else (B is the empty box):
      Show empty briefly
      → continue SEARCHING (B is not added to depletedBoxes since
         it can be opened again... wait, can it?)
```

Actually — can the subject open the empty box multiple times? It has no token, so it's never "depleted." But opening it again is wasted effort, not a memory error per se.

**Maya [116]:**
In the standard implementation, the empty box CAN be opened multiple times without penalty — it's just a wasted search. The error is specifically and only: opening a box where a token was already found (a depleted box). The empty box is a red herring that's always available.

This is why the task gets harder with more boxes: with N boxes and N-1 tokens, after finding K tokens, there are K depleted boxes the subject must avoid and (N-K-1) safe boxes with tokens plus 1 empty box. As K increases, the ratio of dangerous (depleted) to safe boxes gets worse.

**Dev [117]:**
Understood. So `depletedBoxes` only tracks boxes where tokens were found. Opening the empty box is always allowed but yields nothing useful. The visual reset after each find is the core mechanic — the subject must maintain a mental map of depleted locations across multiple search rounds.

This is a clean state machine. I'll implement it accordingly.

OK — I think we've covered enough detail. Maya, let's do your summary of decisions and outstanding items.

**Maya [118]:**
## Summary of Decisions

**Architecture:**
1. Single Canvas element, full-viewport, one 2D context shared across all tasks.
2. Single `requestAnimationFrame` loop with task delegation via `currentTask` pointer.
3. Manual hit-region system rebuilt every frame.
4. Unified pointer event system with per-task input mode interpreters.
5. `performance.now()` for all timing. No `Date.now()`, no `setTimeout` for task-critical timing.
6. Visibility change: timed tasks don't pause (log interruptions), untimed tasks do pause.
7. DPR-aware Canvas resolution with coordinate normalization for pointer events.

**Adaptive Systems:**
8. Shared staircase engine for Memory domain + Digit Span: +1 correct, -1 error, floor, 3 consecutive floor failures terminates.
9. Shared timed adaptive engine for Reasoning domain + Feature Match: time-bounded, difficulty scales per trial.
10. Token Search uses staircase wrapper with custom per-problem scoring.
11. Double Trouble and Grammatical Reasoning are non-adaptive (fixed difficulty, time-bounded).

**Randomization:**
12. Mulberry32 PRNG, seeded per session+task.
13. Per-trial sub-seeds derived from master PRNG for reproducibility independent of adaptive branching.
14. All seeds logged in result data.
15. Block-balanced trial type distribution for non-adaptive tasks (Double Trouble 4-type blocks, Feature Match same/different blocks).

**Stimulus Generation:**
16. Spatial Span: fixed 4×4 grid (16 boxes), variable sequence length, no repeats.
17. Number Ladder: 5×5 or 6×6 grid, level numbers placed at random positions, 2000ms display, immediate termination on recall error.
18. Paired Associates: pool of 15+ distinct shape-color objects, all-or-nothing trial scoring, study then test phases, test order randomized.
19. Token Search: all boxes visually reset after each token find, error is revisiting depleted box only.
20. Rotations: asymmetric grid generation, mirror validation (mirror ≠ any rotation), difficulty via grid size and shape variety.
21. Polygons: semi-transparent overlapping irregular polygons, same-size target shape (no transform), distractor similarity scales with difficulty.
22. Odd One Out: constructive generation with validation, no-singleton constraint on non-rule features, 5 feature dimensions.
23. Spatial Planning: BFS-computed optimal move lookup table, difficulty = optimal move count, score = efficiency points per puzzle.
24. Double Trouble: 4-condition Stroop with balanced block distribution, full CC/CI/IC/II generation.
25. Grammatical Reasoning: 8 syntactic conditions (2×2×2), balanced trial distribution, exhaustive truth-table validation.
26. Feature Match: side-by-side grids, binary response only, difficulty via grid size and difference subtlety.
27. Digit Span: standard staircase with number pad input.

**Scoring:**
28. Five scoring function types: staircase average (A), weighted correct-minus-penalty (B), simple correct-minus-incorrect (C), spatial planning efficiency (D), token search average (E).
29. Type B scoring is parameterized — correct weight and incorrect weight are configurable per task.
30. All scores and trial-level data returned in standardized result objects.

**Build Order:**
31. Phase 1: Spatial Span → Double Trouble → Rotations → Digit Span (one per domain, proves all subsystems).
32. Phase 2: Remaining Memory tasks (Token Search, Number Ladder, Paired Associates).
33. Phase 3: Remaining Reasoning tasks (Polygons, Odd One Out, Spatial Planning).
34. Phase 4: Feature Match, Grammatical Reasoning.

**File Organization:**
35. Six sections: Utilities → Adaptive Engines → Scoring → Shared Rendering → Task Engines (12 subsections) → Orchestrator.
36. Standardized task engine interface: `init`, `start`, `render`, `handleInput`, `update`, `getResults`, `cleanup`.

**Outstanding Items:**
- Exact presentation durations for Number Ladder (fixed vs adaptive?) — needs reference verification.
- Paired Associates scoring formula — confirmed all-or-nothing for staircase, but verify against reference.
- Feature Match score range calibration (6-289) — need to derive exact formula from reference data.
- Rotations/Polygons penalty formula — flat -1 per incorrect, or variable? Needs calibration.
- Spatial Planning efficiency formula — confirmed configurable MAX_POINTS, default 3. Verify.
- Minimum cell size for Odd One Out rendering at max difficulty — needs visual testing.
- Digit Span specific parameters (start level, floor) — assumed 4 and 3, needs verification.

**Dev [119]:**
One more outstanding item: I need to figure out Spatial Planning's ball rendering and interaction model. Tap-to-pick-up, tap-peg-to-place, with the constraint that you can only move the top ball on a peg and can only place on a peg with room. The goal state visible throughout. We discussed the BFS solver and scoring, but the UX of moving balls needs design work — that's a Rae question more than a Maya question.

**Maya [120]:**
Agreed — flag that for Rae in the next full-team sync. The cognitive constraints are established (goal always visible, first-move latency captured, efficiency-based scoring). The interaction design is Rae's domain.

I'm satisfied with where we are. We have concrete decisions on every major architectural question, clear scientific constraints that can't be compromised, and a build order that validates the architecture early. Dev, anything else?

**Dev [121]:**
One final thing: estimated code size. With 12 task engines plus shared infrastructure, I'm projecting somewhere in the range of 3,000-5,000 lines of JavaScript inside the single HTML file. That's manageable — I've worked with single files larger than that. The section organization keeps it navigable. If it starts creeping past 6,000 lines and becomes genuinely painful, we revisit the single-file constraint per AGENTS.md: "single HTML file until unsustainable, then refactor."

But I don't think we'll hit that wall. Each task engine is probably 150-250 lines. Shared infrastructure is maybe 500-800 lines. Scoring and adaptive systems are another 200-300. It'll be dense but readable.

Let's ship Phase 1. I'll start with Spatial Span tomorrow.

**Maya [122]:**
Sounds good. I'll prepare the detailed timing and scoring specifications for the Phase 1 tasks — exact durations, exact formulas, edge cases — so you have a complete spec to implement against rather than discovering ambiguities mid-build.

---

*End of breakout session.*
