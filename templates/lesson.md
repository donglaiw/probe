---
# Preregistration — fill BEFORE running. The header is frozen once you start;
# the Verdict is written after. (See protocol/PROBE_PROTOCOL.md §1–2, §9.)
lever_id: <slug>
track: <which state.yaml track>
status: prereg            # prereg | gated | running | landed
---

# Lesson — <one-line title>

## Preregistration

- **hypothesis:** <what signal does this add that the baseline lacks?>
- **targets:** <the ceiling/headroom it chases, with the number>
- **predicted Δ:** <your number, written before running>
- **cheap_gate:** <the <1%-cost surrogate that must pass first; see loop.md>
- **kill_criterion:** <the observation that ends this branch>
- **cost:** <reused surrogate | one build | retrain | …>
- **implement:** <none | full-claude | full-codex | ccc-duet>

## Cheap-gate result

<what the surrogate said. If it failed, the verdict is negative — stop here.>

## Verdict

<what happened; the scored number vs the prediction; the reason. Link the
script/run. State plainly whether the kill_criterion fired.>

**Outcome:** <realized <number> | ruled_out | in_flight>
**State update:** <what changed in state.yaml>
**Invariant (if class-level kill):** <new rule, or "none">

<!-- Link related lessons with [[lesson_other]]. -->
