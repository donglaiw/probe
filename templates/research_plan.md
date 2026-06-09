# Deep-research prompt + findings — <topic>

A research_plan entry pairs a deep-research *prompt* with its *findings* and the
forward *plan* they feed. Keep the prompt and the findings together so the next
agent can re-run or extend the search. Backs the levers in `state.yaml`.

## Prompt (for a deep-research pass)

> <Self-contained question. State the objective metric, the current best, the
> specific gap, and what a good answer would let you decide. Ask for methods with
> evidence, not opinions; ask for the cheapest test of each.>

## Findings

<What the search returned: candidate methods, their evidence, their cost, and —
critically — the **cheap gate** for each (how to test it for <1% of a full run
before committing). Tag any that an existing `state.yaml:invariant` already
kills.>

## Forward plan

<Which finding becomes a lever, its preregistration sketch (hypothesis,
predicted Δ, kill_criterion, cheap_gate, cost), and where it slots in
`state.yaml`. One concrete next experiment, not a survey.>
