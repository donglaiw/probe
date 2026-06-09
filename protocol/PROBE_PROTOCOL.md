# PROBE PROTOCOL

Canonical contract for the `probe` research loop. The `SKILL.md` operator
checklist defers to this document for all details.

`probe` exists to make one thing cheap and repeatable: **turn a research
intuition into a preregistered run and a recorded lesson**, against a
machine-readable objective, so empirical work compounds instead of scattering.
It is the scientific outer loop; it delegates building code to a configurable
implement backend (full-Claude, full-Codex, or — optionally — `ccc-duet`).

---

## 1. Core concepts

- **Objective (`state.yaml`).** A machine-readable statement of *where the
  headroom is*: per **track** (a class of problem) a `current` score, a
  `ceiling` (an oracle/upper bound), the `headroom = ceiling − current`, the open
  **levers** (things you could try), and what's `realized` vs `ruled_out`. This
  is the loop's objective function — the thing `next` does `argmax` over.
- **Lever.** A candidate experiment attached to a track. Has an estimated
  `headroom × P(realizable) ÷ cost`.
- **Cheap surrogate.** A proxy for the real metric that costs <1% of a full run
  and is *faithful* (reproduces known reference points exactly). This is the most
  important and least portable asset; defining one is mandatory at bootstrap.
- **Preregistration.** A falsifiable header written *before* spending: hypothesis,
  target, predicted Δ, **kill_criterion**, **cheap_gate**, cost. Post-hoc
  rationalization is how dead branches survive; preregistration kills them early.
- **Invariant.** A class-level kill extracted from a lesson ("no method of shape
  X can beat Y because Z"). New levers that violate an invariant score 0 — the
  loop auto-prunes them instead of re-deriving the failure.
- **Lesson.** The durable record: the preregistration header + the verdict +
  links to the script/run. One per tried lever; indexed in `lessons.md`.

## 2. The loop

```
        ┌──────────────────────────────────────────────────────────────┐
        │                         state.yaml                           │
        │              (objective: tracks, headroom, levers)           │
        └───────────────┬───────────────────────────▲──────────────────┘
                        │ select (argmax h·P/cost)   │ land (verdict)
                        ▼                            │
   intuition ─► preregister ─► CHEAP GATE ─► implement? ─► execute ─► score ─► lesson
                  (falsifiable)   (<1% cost)   (backend)              (metric)
                                     │ fail ─────────────────────────────► lesson (negative)
```

1. **Select** — the intuition (`/probe "<kb>" "<intuition>"`) supplies the lever
   directly; `next` applies the selection rule to `state.yaml`. Always confirm the
   lever with the human before spending.
2. **Preregister** — write the falsifiable header (`templates/lesson.md`). No
   kill_criterion ⇒ not ready to run.
3. **Cheap-gate** — run the surrogate. Fail ⇒ negative lesson, stop. No surrogate
   ⇒ ask the human, record the decision.
4. **Implement** — only if the lever needs code; resolve the backend (§6).
5. **Execute & score** — against the real objective metric.
6. **Land** — verdict into the lesson; update `state.yaml`; add an invariant if
   the kill was class-level.

## 3. The selection rule

> **next lever = argmax over `state.yaml` open levers of
> `headroom × P(realizable) ÷ cost`.**

- `headroom = ceiling − current` (oracle/ceiling probes define every ceiling —
  *measure the ceiling before chasing it*).
- `P(realizable)` is downgraded to 0 the moment an **invariant** says the lever's
  signal can't exist under the project's constraints.
- `cost` ≈ free when it reuses the surrogate; high when it needs a retrain/build.

The rule is advisory input to a human decision, not an autopilot. Surface the top
2–3 levers with their numbers and let the user choose.

## 4. The cheap-gate law

> **No idea earns expensive compute until it clears a surrogate that costs <1% of
> the full run.**

Pick the cheapest gate that applies:

| gate kind | example |
|---|---|
| exact surrogate of the metric | a node/sample-level scorer that reproduces the full metric |
| oracle ceiling | "is there *any* headroom for this lever?" |
| candidate recall vs an oracle set | "a fixer can't recover what it never proposes" |
| no-retrain diagnostic | run the current model under the new condition; measure separability/AUC before committing a retrain |

If the gate fails, write the lesson and update `state.yaml`. **Do not** run the
expensive version "to be sure." If *no* surrogate exists, say so explicitly and
get a human decision; record it in the preregistration.

## 5. Workspace layout

`probe` operates on a research workspace (any directory). `bootstrap` scaffolds:

```
<workspace>/
├── state.yaml          # the objective (this protocol's schema)
├── loop.md             # project-tuned copy of the methodology + the surrogate's contract
├── lessons/
│   ├── lessons.md      # index (one row per lever)
│   └── lesson_*.md     # preregistration header + verdict, per lever
├── error_analysis/     # the evidence behind the ceilings/lessons (optional)
├── research_plan/      # deep-research prompts + findings + forward plans (optional)
└── runs/               # per-lever run artifacts: prereg snapshot, gate output, logs
```

`state.yaml`, `loop.md`, and `lessons/` are required; the rest are created on
first use. `runs/<slug>/` holds a `.done` sentinel when a lever's verdict is
landed, so the loop is resumable and idempotent.

## 6. Cross-agent backends

The **coordinator** is the current session (Claude or Codex) — it runs the
checklist, talks to the human, and owns `state.yaml`.

The **implement backend** (`implement=`, else `$PROBE_IMPLEMENT`, else `none`)
handles a lever that needs code:

| value | behavior |
|---|---|
| `none` (default) | research/diagnostic-only; coordinator does any analysis in-session. Levers that need code are blocked until the user opts in. |
| `full-claude` | `scripts/probe-run-agent.sh claude "<prompt>" <out>` — one non-interactive Claude pass implements + self-checks. |
| `full-codex` | `scripts/probe-run-agent.sh codex "<prompt>" <out>` — one non-interactive Codex pass. |
| `ccc-duet` | invoke [`ccc-duet`](https://github.com/donglaiw/ccc-duet) with the preregistration as `task.md` (planner/coder split, reviews, `.done` sentinels). Optional dependency. |

The implement prompt is built from the preregistration: the lever description is
the task, the **kill_criterion is the acceptance check**, and the **cheap_gate is
the first verification step**. `ccc-duet` is one option, never required —
`probe` works fully with `none` (pure research) or `full-*` (single-pass build).

Optionally, a delegated **second-opinion review** of a verdict can be run through
the *other* agent (Codex reviewing a Claude verdict, or vice versa) via the same
`probe-run-agent.sh`; keep it advisory and attach it to the lesson.

## 7. Interactivity

Default mode stops for the human at five points: lever **selection**,
preregistration **sign-off**, a **missing surrogate**, the **gate verdict**, and
the final **state edit**. `auto` collapses these to two mandatory stops —
preregistration sign-off and the final state edit — and proceeds on its own
selection and gate calls otherwise; it still halts on a missing surrogate or a
hard failure. The loop's purpose is to keep the human in the decision seat while
doing the bookkeeping for them.

## 8. Bootstrap (once per project)

Interview the user and write `state.yaml` + `loop.md`. Elicit, in order:

1. **Objective metric** — what number defines success, and how it's computed.
2. **Cheap surrogate** — the <1%-cost faithful proxy. *Press on this.* If the
   user has none, the first lever should be "build a surrogate"; without one the
   loop has no cheap-gate and degrades to expensive trial-and-error. Record the
   reference points the surrogate must reproduce exactly.
3. **Error decomposition / tracks** — the classes of problem and, where known,
   each track's `current` and `ceiling` (run ceiling probes if absent).
4. **Known invariants** — anything already known to not work, and why
   (seeds the auto-pruner).

Then scaffold from `templates/` and confirm with the user.

## 9. Land: verdict, lesson, state update

A finished lever produces exactly:

1. a `lessons/lesson_<slug>.md` — the preregistration header **unchanged**, plus a
   **Verdict** section (what happened, the scored number vs the prediction, the
   reason), and a link to the script/run;
2. one row in `lessons.md`;
3. the matching `state.yaml` edit — move the lever to `realized` (with the number)
   or `ruled_out`; update `current`/`headroom`/`status`; if the failure killed a
   *class* of approach, add an `invariant`;
4. a `runs/<slug>/.done` sentinel.

Record negative results with the same care as positive ones — a clearly-killed
branch with a reason is the loop's main product. Never silently drop a lever.

## 10. Resume & idempotency

A lever with a `runs/<slug>/.done` sentinel is complete; re-running it is a
no-op unless the user forces it. `status` reconstructs progress from `state.yaml`
+ the `.done` sentinels, so an interrupted loop resumes cleanly.
