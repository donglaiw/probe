# The <PROJECT> research loop (probe)

How this workspace turns an intuition into a run and a lesson. This file is the
project-tuned control flow; the generic contract is `probe`'s
`protocol/PROBE_PROTOCOL.md`. The data it runs on:

- current numbers / objective  → [`state.yaml`](state.yaml)
- distilled verdicts (branches) → [`lessons/lessons.md`](lessons/lessons.md)
- evidence behind verdicts      → `error_analysis/`
- forward plans + deep research → `research_plan/`

```
error_analysis → state.yaml → (select) → prereg → (cheap gate) → [implement] → run → lesson → state.yaml
                     ^                                                                            │
                     └────────────────────────────────────────────────────────────────────────┘
```

## 1. Select — the objective

next lever = **argmax over `state.yaml` open levers of `headroom × P(realizable) ÷ cost`**.
Confirm the choice before spending.

## 2. Preregister — the falsifiable header (BEFORE running)

Fill `templates/lesson.md`: hypothesis, target ceiling, predicted Δ, cheap_gate,
kill_criterion, cost. No kill_criterion ⇒ not ready.

## 3. The cheap-gate law

> No idea earns expensive compute until a surrogate that costs <1% of the full
> run passes.

**This project's surrogate:** <describe it — what it is, how to run it, and the
reference points it must reproduce exactly. This is the asset that makes the loop
cheap; keep this section accurate.>

Gate ladder (cheapest first): <exact surrogate> → <oracle ceiling> →
<candidate-recall vs oracle> → <no-retrain diagnostic>.

## 4. Invariants — the auto-pruner

Class-level kills (mirror `state.yaml:invariants`). A proposal that violates one
has `P(realizable)=0`. Add one whenever a lesson kills a *class* of idea.

## 5. Land — write the lesson, update the state

A finished lever ⇒ (1) `lessons/lesson_<slug>.md` (prereg header + verdict),
(2) a `lessons.md` row, (3) the `state.yaml` edit, (4) a `runs/<slug>/.done`.
Record negatives with the same care as positives.

## 6. Implement backend

Levers that need code go to `implement=` (`none` | `full-claude` | `full-codex`
| `ccc-duet`). The kill_criterion is the acceptance check; the cheap_gate is the
first verification step.
