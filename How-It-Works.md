# How It Works

`/proofread` runs a staged pipeline. Each stage narrows attention to the results most likely to be wrong, gathers evidence about them, and then subjects that evidence to an independent adversarial review before anything is reported as a finding.

## The pipeline

| Stage | Component | Form | Runs on | Purpose |
|---|---|---|---|---|
| 0 | `prepare-paper-context` | inline skill | the paper | Full text (`paper.md`, with OCR'd equations inline) and a result index (`paper-context.md`). |
| 1 | `evaluate-paper` | inline skill | the paper | Inventory of every formal result with a first-pass verdict, plus the **model map**. |
| 2 | `audit-proof` | inline skill | each flagged result | Deep audit of one proof; issues listed by severity. |
| 3 | `find-counterexample` | subagent | flagged results, per `hunt` | Agentic counterexample hunt: writes and runs Python verification scripts. |
| 3b | `formalize-result` + `review-formal-statement` | two subagents | `targets` (only with `formalize=lean\|rocq`) | Kernel-checked proof or refutation on a library you name, plus an independent review of each formal statement. |
| 4 | `defend-finding` → `arbitrate-finding` | two subagents | every flagged result | The strongest legitimate defense of the paper, then an impartial verdict. |
| 5 | `writeup-finding` (+ `writeup-formalization`) | inline skill | confirmed findings (+ `formal/`) | Author-facing briefs, and the formalization review document. |

### Stage 0: Preparing the paper

The paper (PDF or LaTeX) is normalized into a full-text `paper.md` and an index. For PDFs, equations that the text extractor mangles or misses are transcribed from page images, with a record of every ambiguous character for you to check. See [Paper Input and LaTeX](Paper-Input-and-LaTeX).

### Stage 1: Inventory and model map

`evaluate-paper` lists every theorem, lemma, corollary and proposition, and also formal claims made outside numbered environments (as `Claim <section>.<n>`). Each gets a location, its dependencies and a first-pass verdict. A result is **flagged** for audit if its verdict is `uncertain`, `likely_flawed` or `flawed`, and in `adversarial` mode also `likely_correct`.

Stage 1 also writes **`model-map.md`**: the paper's model made precise. It records what each concept means, which assumptions are stated and which are only implicit, degenerate and boundary cases, and readings the paper leaves open. Every later stage (except the statement reviewer, to keep its reading independent) works from this map, so the audit, the counterexample hunt, the formalizer, the defender and the arbiter agree on what counts as an instance of the model. Later stages report *Model map additions*, which are appended for subsequent stages.

Stage 1 also reports errors in worked examples, figures and tables, which appear in their own section of `report.md`.

### Stage 2: Audit

`audit-proof` runs once per flagged result, inline so you can follow along. It checks logical gaps, assumption consistency, boundary cases, dependency correctness and quantifier scope against a library of field-neutral [flaw patterns](https://github.com/binarybison/proofreader/blob/main/skills/audit-proof/references/flaw-patterns.md) plus any [domain packs](Domain-Packs) that apply. Each issue carries a severity and whether it is *counterexample-falsifiable*. A fourteen-question calibration filter suppresses common false positives (for example, an apparent error that is only an artifact of PDF extraction, or an error in the harmless direction).

### Stage 3: Counterexample hunt

With the default `hunt=auto`, every flagged result gets a hunt: a **full** hunt where the audit found a falsifiable issue of moderate or greater severity, and a **short** sweep of small instances and boundary values elsewhere. The hunt writes Python scripts to `counterexamples/`, checks every precondition exactly, and verifies that its simulator implements the paper's semantics. It distinguishes a counterexample to the **theorem** (`counterexample_found`) from one that breaks only a **step of the proof** while the theorem holds (`proof_step_counterexample`).

### Stage 3b: Formalization (optional)

See [Formalization](Formalization). A refutation of a result that was not flagged promotes it to the audit and adjudication stages.

### Stage 4: Defense and adjudication

Every flagged result, whatever the hunt found, goes to a fresh `defend-finding` subagent that mounts the strongest legitimate defense of the paper. It may fetch cited sources (unless `fetch=no`) to find appendices, technical reports or errata the audit missed. A separate, fresh `arbitrate-finding` subagent then reads the paper *first*, forms its own view, and only then reads the audit, the counterexample, any formal evidence and the defense, before rendering a verdict.

### Stage 5: Writeups

`writeup-finding` drafts a brief for each `true_positive` or `likely_true_positive` verdict, addressed to the paper's author. If formalization ran, `writeup-formalization` assembles the review document. `report.md` ties everything together.

## Why subagents?

The defender, arbiter, statement reviewer and counterexample hunter run as subagents in fresh, isolated contexts, for **structural independence**:

- The **defender** has an asymmetric incentive to defend. If it knew an arbiter would later rebut it in the same context, it would soften its case.
- The **arbiter** brings independent judgment because it produced neither the audit nor the defense; it reads both as documents.
- The **statement reviewer** never sees how a formal statement was proved, so a successful proof cannot color its judgment of whether the statement is faithful.
- The **counterexample hunt** and **formalization** are long and tool-heavy; isolating them keeps the noise out of the main conversation.

Independent subagents are also restricted to their briefed files: they never read other results' audits, defenses or verdicts. Claude Code, Codex, OpenCode and Antigravity all provide fresh-context subagents. In a tool without them, the orchestrator offers to run these stages inline and marks the report `independence: degraded`.

## Modes

Every skill accepts a `mode`:

- **`adversarial`** (default): red-team the paper. Triage casts a wider net, and the arbiter breaks genuine 50/50 ties against the paper. Suited to self-review, where you want to break your own work before someone else does.
- **`rigorous`**: reviewer tone. Issues are flagged clearly with severity and a suggested fix, and ties are broken fairly.

## Report directory

```
proofreader-report/
├── report.md                       # top-level summary
├── paper.md                        # Stage 0: full paper text, OCR inline
├── paper-context.md                # Stage 0: index, notation, OCR records
├── evaluation.md                   # Stage 1: inventory and first-pass verdicts
├── model-map.md                    # Stage 1: precise model + later additions
├── audits/<label>.md               # Stage 2
├── counterexamples/<label>.md      # Stage 3 report
├── counterexamples/<label>-*.py    # Stage 3 verification scripts
├── formal/                         # Stage 3b: Model.*, Helpers.*, <Module>/{Statement,Check,report,review}
├── defenses/<label>.md             # Stage 4
├── arbiters/<label>.md             # Stage 4
├── findings/<label>.<ext>          # Stage 5: one brief per confirmed flaw
└── formalization-review.<ext>      # Stage 5, if formalization ran
```

`<label>` is the result's name, lowercased and hyphenated (`Theorem 3` → `theorem-3`, `Lemma 4.2` → `lemma-4-2`). `report.md` and `findings/` are the deliverables; the rest is evidence, and it lets [`/diff-proofread`](Workflows#revision-rounds-with-diff-proofread) reuse work across drafts. If `out` already exists, `/proofread` asks before overwriting (or, with `confirm`, writes to `<out>-2/`, `<out>-3/`, …).
