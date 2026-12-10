# Domain Packs

Proofreader's built-in [flaw patterns](https://github.com/binarybison/proofreader/blob/main/skills/audit-proof/references/flaw-patterns.md), false-positive calibration filter, counterexample attack surfaces and standard results are **field-neutral**: they apply to mathematics, theoretical CS, physics and engineering papers as well as to systems papers. Subfield knowledge lives in **domain packs**, which extend the core without replacing it.

## Available packs

| Pack | Status | Scope |
|---|---|---|
| [`real-time`](https://github.com/binarybison/proofreader/blob/main/skills/audit-proof/domain-packs/real-time.md) | Full | Real-time scheduling and timing analysis: uniprocessor and multiprocessor scheduling, response-time analysis, mixed-criticality, DAG tasks, probabilistic timing, shared resources, networks, control. |
| [`network-calculus`](https://github.com/binarybison/proofreader/blob/main/skills/audit-proof/domain-packs/network-calculus.md) | Starter | Deterministic network calculus, (min,+) algebra, arrival and service curves. |

A paper that matches no pack runs on the built-in patterns alone.

## How packs are selected

- `/proofread` selects packs once, after Stage 0: the packs named in `domain=`, none with `domain=none`, or otherwise every pack whose `detection_hints` clearly match the paper. The choice is recorded in `report.md` and passed to every stage.
- When you run `audit-proof` or `evaluate-paper` on their own, name a pack or let clear detection hints select one.

## What a pack contains

| Section | Read by | Purpose |
|---|---|---|
| frontmatter `detection_hints` | `/proofread`, `audit-proof` | Choosing the pack. |
| *When this pack applies* | every stage | Scope. |
| *Model checklist* | `evaluate-paper`, `audit-proof` | Model choices to record and check. |
| *Triage red flags* | `evaluate-paper` | Which results deserve an audit. |
| *Common flaws in this subfield* | `audit-proof` | Subfield forms of the built-in flaw families. |
| *Standard results commonly invoked* | `audit-proof`, `defend-finding`, `arbitrate-finding` | Steps not treated as gaps when their hypotheses hold. |
| *Definitions and standing assumptions to check* | `defend-finding`, `arbitrate-finding` | Assumptions that often exclude a concern. |
| *Counterexample attack surfaces* | `find-counterexample` | Instance shapes that break claims. |
| *Short-hunt defaults* | `find-counterexample` | Sizes and parameter ranges for short hunts. |

Only the frontmatter and *When this pack applies* are required.

## Contributing a pack

Packs are Markdown files in [`skills/audit-proof/domain-packs/`](https://github.com/binarybison/proofreader/blob/main/skills/audit-proof/domain-packs/). Candidate future packs include control-theoretic bounds, probabilistic real-time, distributed real-time, shared hardware resources, online algorithms, numerical analysis and statistical physics.

- **Hand-written:** start from `real-time.md` (full) or `network-calculus.md` (minimal). Do not repeat the built-in patterns; give the subfield's *form* of each, tagged with its family (e.g. `carry-in omitted (F8)`). List standard results with their hypotheses, add attack surfaces and short-hunt defaults, and write specific detection hints.
- **From observed flaws:** tag the mechanism of each flaw in a subfield corpus, group them into the built-in families keeping only subfield-specific detail, draft in the template below without naming papers, and hand-edit to avoid overgeneralization.

Keep packs concise (a few thousand words at most), since several stages read them alongside the paper.

```markdown
---
name: <pack-name>
applies_to: one line describing which papers this targets
detection_hints:
  - keywords, notation, venues or citations that signal the subfield
---

# Domain pack: <Pack name>

## When this pack applies
## Model checklist
## Triage red flags
## Common flaws in this subfield
## Standard results commonly invoked in this subfield
## Definitions and standing assumptions to check
## Counterexample attack surfaces
## Short-hunt defaults
```

See the [domain-pack README](https://github.com/binarybison/proofreader/blob/main/skills/audit-proof/domain-packs/README.md) for details. Pull requests are welcome.
