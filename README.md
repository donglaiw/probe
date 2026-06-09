# probe — a research loop you can install

`probe` is a Claude/Codex **skill** that turns one research intuition into a
**preregistered run and a recorded lesson**, against a machine-readable objective
— so empirical research, ablations, and "does X actually help my metric?" work
*compounds* instead of scattering across notebooks and stale TODOs.

It is the **scientific outer loop**. It decides *what* to try and *whether it
worked*; it delegates *building the code* to a configurable backend. Think of it
as the layer above an engineering loop like CCC:

```
probe  (science: select → preregister → cheap-gate → VERDICT → lesson → update objective)
  └── when a lever needs code ──▶ implement backend: full-Claude | full-Codex | ccc-duet (optional)
```

## Why it exists

Most research loops lose their own history. `probe` enforces four disciplines
that keep it from doing so:

1. **A machine-readable objective** (`state.yaml`): per-track `current`,
   `ceiling`, `headroom`, open `levers`. The loop does `argmax headroom·P/cost`
   over it — so "what's most worth trying" is a computation, not a vibe.
2. **Preregistration**: every run starts with a falsifiable header (hypothesis,
   predicted Δ, **kill_criterion**, **cheap_gate**, cost). Written *before*
   spending, so dead branches die early instead of being rationalized.
3. **The cheap-gate law**: no expensive compute until a <1%-cost faithful
   surrogate passes. The surrogate is your project's most valuable asset; the
   loop makes defining one mandatory.
4. **Invariants**: class-level kills extracted from lessons auto-prune whole
   families of future proposals, so you never re-derive the same dead end.

## Install

It's a standard skill folder. Either copy/symlink it into your skills dir:

```bash
ln -s "$PWD/probe" ~/.claude/skills/probe      # Claude
# (or wire it into your Codex skill/plugin path the same way)
```

…or add the repo to your skill marketplace. Then invoke `/probe` (Claude) or the
equivalent in Codex.

## Use

The first positional is always the **knowledge-base folder**; the second is an
**intuition** or an **action keyword**:

```text
/probe "<kb>" "<your intuition>"   # core path: prereg → gate → [implement] → verdict → lesson
/probe "<kb>"                      # no intuition: show status + propose the top untried levers
/probe "<kb>" bootstrap            # once per project: define metric, surrogate, tracks → scaffold
/probe "<kb>" next                 # let the loop pick the highest-value untried lever
/probe "<kb>" status               # show the objective + open levers + invariants
/probe "<kb>" lesson <name>        # close out a run: record verdict, update state
```

Trailing modifiers: `implement=<none|full-claude|full-codex|ccc-duet>` (default
`none`), `auto` (fewer human stops).

## Cross-agent

The **coordinator** runs in your current session — Claude or Codex. Delegated
steps (implement, optional second-opinion review) run non-interactively through
`scripts/probe-run-agent.sh` (`claude --print …` / `codex exec …`).
[`ccc-duet`](https://github.com/donglaiw/ccc-duet) is *one optional* implement
backend, never a dependency: `probe` works fully with `none` (pure research) or
`full-claude` / `full-codex` (single-pass build).

## Layout

```
probe/
├── SKILL.md                     # operator checklist (the skill entry point)
├── protocol/PROBE_PROTOCOL.md   # canonical contract — read this first
├── templates/                   # state.yaml, loop.md, lesson.md, research_plan.md
├── scripts/                     # probe-init.sh (scaffold), probe-run-agent.sh (cross-agent CLI)
└── examples/                    # reference instances (see below)
```

## Reference instance

The loop was extracted from a real project: a connectomics decoding research
workspace (`dev/nisb/`) whose objective is NERL on a frozen benchmark, whose
cheap surrogate is "node-LUT scoring" (reproduces the full metric exactly at <1%
cost), and whose ~14 lessons, `state.yaml`, and `loop.md` are exactly the shapes
templated here. That workspace is the worked example of every concept in the
protocol.
