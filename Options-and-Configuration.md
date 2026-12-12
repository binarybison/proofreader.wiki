# Options and Configuration

Pass options after the paper path: `/proofread <paper.pdf|.tex> key=value …` (`$proofread` in Codex). Any option can instead be saved as a standing default in `.claude/proofreader.local.md`.

## `/proofread` options

| Option | Default | Meaning |
|---|---|---|
| `mode` | `adversarial` | `adversarial` (wider triage; arbiter breaks ties against the paper) or `rigorous` (reviewer tone; fair tie-breaking). |
| `format` | `markdown` | Format of finding briefs and the formalization review: `markdown`, `latex`, `html` (one self-contained page) or `pdf` (compiled from LaTeX, `.tex` kept). `report.md` is always Markdown. |
| `out` | `proofreader-report/` | Report directory. |
| `formalize` | `off` | Turn on [formalization](Formalization): `off`, `lean` or `rocq`. |
| `library` | — | Library to formalize against: `prosa` (installed with opam), a local path to a Prosa checkout or another Rocq library, or a Lake project. See [Prosa](Prosa). |
| `opam_switch` | — | Rocq only: the opam switch the library was built in (e.g. `proofreader-prosa`). Checks run through `opam exec --switch=…`, whatever switch your shell has active. Unset: the active switch. `/proofreader-setup` records it. |
| `targets` | `flagged` | Which results to formalize: `flagged`, `all`, or a comma-separated list of labels (e.g. `theorem-3,lemma-5`). |
| `hunt` | `auto` | Counterexample-hunt policy: `auto` (full hunt where the audit found a falsifiable issue, short sweep elsewhere), `full` (full hunt on every flagged result) or `audit` (hunt only where the audit found a falsifiable issue; the 1.x behavior). |
| `budget` | — | Soft time budget in minutes **per open-ended subagent** (each full hunt or formalization pass; short hunts get `min(8, budget)`; the reviewer, defender and arbiter get about half). If unset, the orchestrator picks a default and logs it. |
| `total_budget` | — | Soft wall-clock budget in minutes for the **whole run**. Reserves about 20–25% for adjudication and the report, caps subagent budgets to fit, and skips unstarted hunts and formalizations (highest-priority targets first) when time runs short. Skipped targets are listed under *Open questions*. |
| `fetch` | `yes` | Whether subagents may fetch cited open-access sources (arXiv, technical reports, author errata): `yes`, `no` (confidential or double-blind draft, or no network) or `ask` (asked once at plan confirmation). |
| `domain` | — | Comma-separated [domain pack](Domain-Packs) names, or `none`. If unset, packs are auto-detected from the paper. |
| `confirm` | *(interactive)* | Bare flag, not `key=value`. Skips the plan-confirmation pause for unattended or batch runs. |

### Unattended runs (`confirm`)

With `confirm`, `/proofread` asks nothing. It treats `fetch=ask` as `no`, writes to the next free `<out>-N/` if `out` exists, skips formalization if `formalize` is on without a `library` or the library's preflight compile fails, and logs each such choice under *Problems encountered* in `report.md`.

### Preflight compile

When formalization is on, `/proofread` test-compiles a two-line file importing one library module before launching. If it fails, you see the error and can choose `formalize=off` or stop to run [`/proofreader-setup`](First-Time-Setup), so a broken toolchain costs seconds rather than most of a run.

## Standing defaults: `.claude/proofreader.local.md`

Put YAML frontmatter with the same keys in `.claude/proofreader.local.md` in your working directory. Options on the command line override it. [`/proofreader-setup`](First-Time-Setup) writes this file for you.

```markdown
---
mode: rigorous
formalize: rocq
library: prosa
opam_switch: proofreader-prosa
targets: flagged
hunt: auto
budget: 20
total_budget: 60
fetch: no
---
```

The file is read in every supported tool, not only Claude Code.

## Other commands

| Command | Arguments |
|---|---|
| `/proofreader-setup` | `[formalize=off\|lean\|rocq] [library=<path\|name>] [opam_switch=<name>] [check]` |
| `/diff-proofread` | `<old paper or report dir> <new paper or report dir> [mode=…] [domain=…] [format=…]` |
| `/stress-test-defense` | `<result-label> [mode=adversarial\|rigorous]` |

Individual skills take `mode` in plain language, e.g. *"Audit the proof of Theorem 3 in rigorous mode."*
