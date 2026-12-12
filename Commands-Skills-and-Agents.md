# Commands, Skills and Agents

Proofreader consists of four slash commands, inline skills that run in the main conversation, and six subagents that run in fresh, isolated contexts. Every component is a plain Markdown file in the [repository](https://github.com/binarybison/proofreader).

## Slash commands

| Command | What it does |
|---|---|
| [`/proofread <paper>`](https://github.com/binarybison/proofreader/blob/main/commands/proofread.md) | The full pipeline; see [How It Works](How-It-Works). Writes a report directory. |
| [`/proofreader-setup`](https://github.com/binarybison/proofreader/blob/main/commands/proofreader-setup.md) | One-time setup: checks tools, installs Rocq and [Prosa](Prosa) (or finds or builds another Lean or Rocq library), test-compiles it, and saves settings. See [First-Time Setup](First-Time-Setup). |
| [`/stress-test-defense <result>`](https://github.com/binarybison/proofreader/blob/main/commands/stress-test-defense.md) | Runs a fresh defender, then a fresh arbiter, on an existing finding, and synthesizes their outputs. |
| [`/diff-proofread <old> <new>`](https://github.com/binarybison/proofreader/blob/main/commands/diff-proofread.md) | Compares two drafts (or two report directories): fixed, regressed, new, unchanged. See [Workflows](Workflows#revision-rounds-with-diff-proofread). |

In Codex the commands are skills invoked with `$` (e.g. `$proofread`); in Antigravity they are skills invoked with `/`.

## Inline skills

| Skill | What it does |
|---|---|
| [`prepare-paper-context`](https://github.com/binarybison/proofreader/blob/main/skills/prepare-paper-context/SKILL.md) | Normalizes a PDF, LaTeX file or project into full text plus an index; OCRs mangled equations and fact-bearing figures with human-check records. |
| [`evaluate-paper`](https://github.com/binarybison/proofreader/blob/main/skills/evaluate-paper/SKILL.md) | Inventories every formal result with a first-pass verdict, and writes the model map. Does not score novelty, significance or writing. |
| [`audit-proof`](https://github.com/binarybison/proofreader/blob/main/skills/audit-proof/SKILL.md) | Deep audit of one proof: gaps, assumptions, boundary cases, dependencies, quantifier scope. Issues by severity. |
| [`writeup-finding`](https://github.com/binarybison/proofreader/blob/main/skills/writeup-finding/SKILL.md) | A self-contained brief of a confirmed finding, addressed to the author, in Markdown, LaTeX, HTML or PDF. |
| [`writeup-formalization`](https://github.com/binarybison/proofreader/blob/main/skills/writeup-formalization/SKILL.md) | The formalization review: paper text beside each formal statement, modeling choices, the independent review and questions for the author. Opens with a disclaimer that the formalization is unreviewed AI output. |
| [`annotate-latex`](https://github.com/binarybison/proofreader/blob/main/skills/annotate-latex/SKILL.md) | Writes findings into your `.tex` source as `% PROOFREADER` comments, after showing a diff. |

## Subagents

| Agent | What it does |
|---|---|
| [`find-counterexample`](https://github.com/binarybison/proofreader/blob/main/agents/find-counterexample.md) | Agentic counterexample hunt (full or short): writes and runs Python verification scripts against the paper's exact preconditions. |
| [`defend-finding`](https://github.com/binarybison/proofreader/blob/main/agents/defend-finding.md) | Mounts the strongest legitimate defense of the paper against a finding; may fetch cited sources unless `fetch=no`. |
| [`arbitrate-finding`](https://github.com/binarybison/proofreader/blob/main/agents/arbitrate-finding.md) | Reads the paper first, then both sides, and renders a true/false-positive verdict with a flaw classification. |
| [`verify-restatement`](https://github.com/binarybison/proofreader/blob/main/agents/verify-restatement.md) | Fetches the source of a restated theorem and compares preconditions, conclusion strength and quantifier scope. |
| [`formalize-result`](https://github.com/binarybison/proofreader/blob/main/agents/formalize-result.md) | *Optional.* Formalizes results in Lean or Rocq on a library you name, as one shared module tree, and tries to prove or refute them with a kernel check. See [Formalization](Formalization). |
| [`review-formal-statement`](https://github.com/binarybison/proofreader/blob/main/agents/review-formal-statement.md) | *Optional.* Judges, without seeing the proof, whether a formal statement says what the paper claims, and what a proof or refutation of it establishes. |

## Why some components are subagents

See [How It Works: Why subagents?](How-It-Works#why-subagents). In short, fresh contexts give the defender, arbiter and statement reviewer genuine independence, and keep the long hunts and formalizations out of the main conversation.
