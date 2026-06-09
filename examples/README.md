# Reference instance — NISB connectomics decoding

`probe` was extracted from a live research workspace. It is the worked example of
every concept in `protocol/PROBE_PROTOCOL.md`; read it to see the templates filled
in for real.

| concept | how the NISB workspace instantiates it |
|---|---|
| **objective** | NERL on the seed101 frozen benchmark |
| **cheap surrogate** | "node-LUT scoring" — samples the prediction at ~791k skeleton nodes and reproduces the full-decode NERL *exactly* (e.g. `0.601431`) at <1% cost. The asset that makes the whole loop cheap. |
| **tracks** | three error classes — false-merge (cut), false-split (heal), fill (coverage) — each with a `current` and an oracle `ceiling`, so `headroom` is a number |
| **ceiling probes** | branch-merge oracle (0.772), fill oracle (0.685) — measured *before* chasing them |
| **preregistration → lesson** | ~14 `lesson_*.md`, each opening with hypothesis / predicted Δ / kill_criterion / cheap_gate, closing with a scored verdict |
| **invariants** | e.g. "no realizer over a frozen label map beats baseline — the missing signal is image-level" (kills a whole family of decode-side ideas) |
| **implement handoff** | training-stage levers (a new loss, a finetune) were built as code and scored back into the objective — exactly the `implement=` step |

The original lives at `dev/nisb/` in the PyTorch-Connectomics tree:
`state.yaml`, `loop.md`, `lessons/lessons.md` + `lesson_*.md`, `error_analysis/`,
`research_plan/`, and the surrogate scripts. If you have access to it, it is the
best tutorial for this skill; if not, the table above is the shape to reproduce
with `probe bootstrap` on your own project.

> Note: that workspace predates the skill — it's where the loop was discovered.
> The templates here are the generalized form; the NISB files are the concrete
> proof they describe something real.
