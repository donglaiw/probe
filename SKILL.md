---
name: probe
description: Turn one research intuition into a preregistered run and a recorded lesson. Drives a cheap-gate-first experiment loop (select → preregister → gate → implement → verdict → lesson) over a machine-readable objective (state.yaml), so empirical research/ablations/"does X help my metric" work compounds instead of scattering. Cross-agent (Claude or Codex coordinator; full-Claude / full-Codex / optional ccc-duet for the implement step). Use when the user wants to test an idea, run an ablation, decide what to try next, or capture why something did/didn't work.
---
# Skill: probe — the research loop

Use this skill to take a hunch and run it through a disciplined experiment loop
that ends in a recorded verdict. It is the **scientific outer loop** that sits
*above* engineering loops like CCC: probe decides *what* to try and *whether it
worked*; it delegates *building the code* to a configurable implement backend.

**Before doing anything else, read `protocol/PROBE_PROTOCOL.md`.** It is the
canonical source for the loop, the `state.yaml` objective schema, the
preregistration + cheap-gate contract, the lesson format, cross-agent backends,
interactivity points, and resume behavior. This file is only the operator
checklist.

## Invocation

```text
/probe "<path to the knowledge base folder>" "<one intuition>"
```

**The first positional is always the knowledge-base folder** (the workspace that
holds `state.yaml` + `lessons/`). The second positional is either an **intuition**
(free text — the core path) or an **action keyword**:

- `"<intuition>"` — the default, core path: turn one sentence into a
  preregistration, run its cheap gate, optionally implement + execute, then write
  the lesson and update `state.yaml`. **The low-friction entry.**
- *(omitted)* — `/probe "<path>"` with no second arg: print `status` and propose
  the top untried levers; ask what to run.
- `bootstrap` — first time for this knowledge base: interview the user for the
  objective metric, the **cheap surrogate**, the error decomposition, and the
  ceiling probes; scaffold the workspace (`scripts/probe-init.sh` +
  `state.yaml`, `loop.md`, `lessons/`, …).
- `next` — let the loop pick the highest-value untried lever
  (`argmax headroom × P(realizable) ÷ cost`) from `state.yaml`, confirm with the
  user, then proceed as if that lever were the intuition.
- `lesson [<name>]` — close out a run: record the verdict and update the objective.
- `status` — print the `state.yaml` objective (tracks, headroom, open levers,
  in-flight, invariants) and the open preregistrations.

Optional trailing modifiers: `implement=<full-claude|full-codex|ccc-duet|none>`
(who builds code a lever needs; default `none`, i.e. research/diagnostic-only
until the user opts into implementation) and `auto` (fewer human stops — see
protocol).

## Operator checklist (one loop turn)

1. Resolve the knowledge-base folder from the **first positional**. If it has no
   `state.yaml`, the only valid action is `bootstrap` — run it (interactive) and
   stop. If the second positional is free text, treat it as the intuition.
2. **Select.** For `run "<intuition>"` use that intuition; for `next` apply the
   selection rule to `state.yaml` and **ask the user to confirm or override** the
   chosen lever before spending anything.
3. **Preregister.** Write `lessons/lesson_<slug>.md` from `templates/lesson.md`:
   hypothesis, the `state.yaml` lever/track it targets, predicted Δmetric,
   **kill_criterion**, the **cheap_gate**, and cost. Show it to the user and get
   sign-off. An idea without a falsifiable kill_criterion is not ready to run.
4. **Cheap-gate.** Run the surrogate that costs <1% of the full run (protocol §
   "cheap-gate law"). If no surrogate exists, say so explicitly and ask the user
   whether to proceed without one — never skip silently.
   - Gate fails → jump to step 7 with a negative verdict.
5. **Implement (only if the lever needs code).** Resolve `implement=`:
   `full-claude`/`full-codex` → `scripts/probe-run-agent.sh`; `ccc-duet` → invoke
   the `ccc` skill with the preregistration as `task.md`; `none` → do the
   analysis in-session. The kill_criterion becomes the acceptance check; the
   cheap_gate becomes the first verification step.
6. **Execute & score** against the objective metric.
7. **Land.** Write the verdict into the lesson (preregistration header preserved),
   add/refresh the `lessons.md` index row, and update `state.yaml` (move the lever
   to `realized`/`ruled_out`, adjust `current`/`headroom`, and if the failure was
   class-level, add an `invariant`). **Confirm the state edit with the user.**

Only an explicit `lesson`/land step writes verdicts into `state.yaml`.

## Interactivity (the default; `auto` relaxes it)

Stop for the user at: lever selection (step 2), preregistration sign-off (3),
a missing surrogate (4), the gate verdict (4), and the final state edit (7).
The point of the loop is to make it *cheap and safe* for the user to turn an
intuition into a run and a lesson — keep them in the decision seat, do the
bookkeeping for them.

## Cross-agent

The coordinator runs in the current session (Claude or Codex). Delegated steps
(implement, or an optional second-opinion review) run through non-interactive
CLIs via `scripts/probe-run-agent.sh` (`claude --print …` or `codex exec …`),
resolved from `implement=`, then `$PROBE_IMPLEMENT`, then the default `none`.
`ccc-duet` is one optional implement backend, not a dependency.
