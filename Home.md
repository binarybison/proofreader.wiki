# Proofreader

Proofreader is an agentic LLM tool for **pre-submission self-review of formal, proof-based papers**. It is designed for the author who wants to find the holes in their own proofs before a reviewer, or a later reader, does. It inventories every formal result in a paper, audits the shaky proofs, hunts for counterexamples by writing and running Python, optionally formalizes results in Lean or Rocq, and stress-tests every finding with an independent defender and arbiter.

> The name is a deliberate double entendre: the tool proofreads, in the copy-editor's sense, by reading proofs, in the formal sense.

> [!WARNING]
> **Proofreader screens; it does not certify.** Its output is stochastic and *neither sound nor complete*: it can flag correct results, and it can miss real flaws entirely. Every finding needs the author's judgment. See [Limitations and Disclaimers](Limitations-and-Disclaimers).

> [!CAUTION]
> **Autoformalized proofs are not to be trusted until a person has checked them.** When Proofreader produces a Lean or Rocq proof, the kernel has checked only that the proof is valid for the *formal statement as written*. It has not checked that the statement, or the definitions beneath it, mean what your paper means. The generated code is also **not ready to merge** into a proof library such as Prosa. Read [Formalization](Formalization) and [Limitations and Disclaimers](Limitations-and-Disclaimers#autoformalized-proofs) before relying on any formal result.

## Getting started

1. [Installation](Installation): Claude Code, Codex, OpenCode, Antigravity, or any other LLM tool.
2. [First-Time Setup](First-Time-Setup): run `/proofreader-setup` once per project. It can also install Rocq and [Prosa](Prosa) for formalization.
3. [Quick Start](Quick-Start): run `/proofread` on a paper and read the report.

## Using Proofreader

- [How It Works](How-It-Works): the six-stage pipeline, the report directory, and why some stages run as independent subagents.
- [Options and Configuration](Options-and-Configuration): every `/proofread` setting and the `.claude/proofreader.local.md` defaults file.
- [Workflows](Workflows): pre-submission self-review, revision rounds with `/diff-proofread`, and auditing your past publications.
- [Targeted Use](Targeted-Use): running one skill or agent on its own, such as a single-theorem counterexample hunt.
- [Reading the Report](Reading-the-Report): every verdict and outcome scale, and what each one means.
- [Paper Input and LaTeX](Paper-Input-and-LaTeX): PDF vs. LaTeX input, equation OCR, and annotating your source with findings.

## Features

- [Formalization](Formalization): optional Lean or Rocq formalization on a library you name, with independent statement review.
- [Prosa](Prosa): the exemplar formalization library for real-time systems, and how `/proofreader-setup` installs it.
- [Domain Packs](Domain-Packs): subfield knowledge for real-time systems and network calculus, and how to write your own.
- [Commands, Skills and Agents](Commands-Skills-and-Agents): reference for every component.

## Reference

- [Limitations and Disclaimers](Limitations-and-Disclaimers)
- [Troubleshooting](Troubleshooting)
- [Citing Proofreader](Citing-Proofreader)
- [CHANGELOG](https://github.com/binarybison/proofreader/blob/main/CHANGELOG.md) and the [v2 design notes](https://github.com/binarybison/proofreader/blob/main/docs/v2-design.md)

## Scope

- **In scope:** papers whose contributions are formal proofs. The core flaw patterns are field-neutral (mathematics, theoretical CS, physics, engineering analyses); [domain packs](Domain-Packs) add knowledge for real-time systems and network calculus.
- **Partially in scope:** experimental and systems papers. Proofreader checks whatever formal claims they make, but does not evaluate experiments.
- **Partially in scope:** formalization in proof assistants, as evidence for you to vet, not as a certificate.
- **Deliberately out of scope:** general writing quality (prose, structure, related work, figures). Proofreader's value is proof scrutiny, and mixing in writing feedback would dilute what a clean report means. Chain it with a general review tool instead; see [Workflows](Workflows#composing-with-a-writing-review).
