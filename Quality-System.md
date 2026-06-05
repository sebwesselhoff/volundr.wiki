# Quality System

Every card gets scored. Every score is tracked. Low scores generate steering rules. High scores become reference patterns.

## Scoring Rubric (1-10)

| Dimension | Weight | 1-2 | 5-6 | 9-10 |
|-----------|--------|-----|-----|------|
| Completeness | 3x | Missing most requirements | All files present, some gaps | Every ISC criterion met |
| Code Quality | 3x | Broken, no types | Works, reasonable | Clean, idiomatic, well-structured |
| Format Compliance | 2x | Ignored conventions | Mostly followed | Perfect adherence |
| Correctness | 2x | Logic errors | Works, some edge cases missed | Handles all cases |

**Formula:** `Score = (C×3 + Q×3 + F×2 + R×2) / 10`

## Thresholds

| Score | Rating | Action |
|-------|--------|--------|
| 9.0+ | Excellent | Flag as reference pattern |
| 7.0+ | Good | Accept, note improvements |
| 5.0+ | Needs Work | Fix issues |
| < 5.0 | Poor | Fix immediately, generate steering rule |

## Blind Card Reviewer

Every card gets two scores:

1. **Self-score** (tag: `self`) — the building agent scores its own work. Tends optimistic.
2. **Reviewer score** (tag: `reviewer`) — a blind reviewer agent scores independently. This is the **official** score and **replaces the self-score** for gating purposes.

The blind reviewer:
- Is a separate Haiku agent (~$0.01 per review)
- Reads: card spec, ISC criteria, git diff, file contents
- Never sees the self-score
- Scores each ISC criterion as pass/fail with evidence
- Provides the 4-dimension score
- The quality gate checks the reviewer's score (gate >= 5.0)

The blind review is often paired with an **adversarial refute-pass** — a second pass that actively tries to disprove the reviewer's pass verdicts before the score is accepted as official.

**Calibration guide for the reviewer:**
- Meeting the spec is a 7, not a 10
- A 10 means you'd use this as a reference implementation
- Compiling is the floor, not an achievement

## Review Types on the Dashboard

The compliance page shows review type badges:
- **S** (gray) — Self-review by building agent
- **R** (blue) — Blind review by independent reviewer
- **H** (green) — Human review (manual scoring)

When both exist, the reviewer score is primary (shown prominently), self-score is dimmed below it for calibration comparison.

## Pre-Review Gates

Before a card reaches the blind reviewer, it must clear deterministic gates:

1. **Anti-stub / no-mock gate** — a deterministic check that runs before review, rejecting stubbed-out implementations and mock placeholders left where real logic belongs.
2. **vldr-verify evidence-before-completion gate** — before any "done / works / passes / is fixed / is complete" claim, the [[vldr-verify|Skills]] gate runs a **fresh** verification command, captures its **output + exit code**, and emits a **citable evidence block**. No completion claim is accepted without it.
3. **Tiered quality gate** — a statistically-confident, tiered quality gate calibrated against a fixture corpus (`framework/quality/calibration`), so the gate's pass/fail thresholds are grounded in known-good and known-bad reference cards rather than ad-hoc judgment.

> ISC criteria use the `text` field — each criterion is a present-tense binary assertion. A card cannot leave backlog without ISC, and cannot reach done with unverified ISC.

## Build Gate

Runs after every agent completes:

1. **Type check** — `npx tsc --noEmit`
2. **Production build** — `next build` or `vite build` (UI projects)
3. **Smoke test** — curl the affected route (if dev server running)
4. **Antipattern grep** — check for known-bad patterns from constraints
5. **Card completion manifest** — written after all gates pass
6. **Spotcheck** — cross-branch review before merge (parallel rounds)

## Steering Rules

When a card scores below 5.0:
1. Volundr analyzes why it failed
2. Generates a one-sentence rule: actionable, references the card and failed dimension
3. Appends to `constraints.md` under `## Steering Rules`
4. The rule is injected into every future agent's prompt

Example:
```
- [CARD-TL-007] Never assign a card without acceptance criteria to an agent —
  vague specs produce unreviewed scope creep. (score: 3.5, failed: completeness)
```

Rules can be suppressed by the developer: "suppress that rule" → prefixed with `[SUPPRESSED]`.

## Optimization Cycle

Every 5 completed cards:
1. Review quality trends
2. Identify patterns (low-scoring domains, problematic card types)
3. Log insights as lessons
4. Adjust agent prompts if patterns emerge
