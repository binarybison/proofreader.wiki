# Limitations and Disclaimers

Proofreader is a screening tool. We have found it useful in practice, but it is important to understand exactly what its output does and does not establish before acting on it.

## Proofreader is neither sound nor complete

- **Not sound.** Proofreader can flag a correct result as flawed. The [defender and arbiter](How-It-Works#why-subagents) chain is designed to filter such false positives, but it is itself an LLM process and can be wrong.
- **Not complete.** Proofreader can miss real flaws entirely. A clean report, a `no_counterexample` hunt, or an `open` formalization is **not** evidence that a result or its proof is correct.
- **Stochastic.** Two runs on the same paper can produce different findings. Treat each run as one sample of a careful reader's attention, not as a deterministic check.

Every finding, positive or negative, needs the author's judgment.

## Autoformalized proofs

> [!CAUTION]
> **Do not trust a formal result until you have checked its statement against your paper.** Formalization raises assurance; it does not make Proofreader sound or complete.

When you run `/proofread` with `formalize=lean` or `formalize=rocq`, Proofreader writes Lean or Rocq files and tries to prove or refute each target result with a kernel check. Every generated file opens with this disclaimer, verbatim:

> AI-GENERATED FORMALIZATION — NOT HUMAN-REVIEWED. Produced automatically by Proofreader. Kernel checking shows only that the proofs are valid for the statements as written; it does not show that the statements and definitions mean what the paper means. A human must review this file for semantic alignment with the paper before relying on any result in it. Not ready to merge into a proof library as is.

The formalization review document (`formalization-review.<ext>`) opens with a matching disclaimer: it is an aid to your review, not evidence that the formalization is correct.

### Why a compiled proof is not a certificate

A `proved` outcome means the Lean or Rocq kernel accepted a proof of the **formal statement as written**. It does not mean that statement, or the model and library definitions beneath it, say what your paper says. An AI-generated statement can compile and be proved while:

- dropping a hypothesis the paper states, or adding one the paper never states (including a precondition smuggled in from the paper's *proof* rather than its *theorem*);
- reading a quantifier differently;
- using a library notion that is stronger or weaker than yours;
- fixing a modeling choice that your claim does not make, such as discrete time, execution costs at their upper bound, or a particular tie-breaking rule.

A machine-checked proof of the wrong statement is worse than no proof, because it reads as certainty.

Further limits:

- The **independent statement review** (`review-formal-statement`) is also an LLM and can miss the same things. Its verdict is a lead to verify, not a conclusion.
- The **trusted base** includes the library's definitions, the toolchain, and the printed axioms, not only the kernel.
- A proof that the **result** holds says nothing about whether the **paper's own proof** is sound. Proof-only findings survive formalization.
- An `open` or `not_formalized` outcome is not evidence of a flaw or of correctness. Formalization covers only the targets chosen, within a time budget, and may stall on library gaps or proof difficulty.

### The generated code is not ready to merge

The formalization is written to settle a question and to be reviewed against the paper, not to join a proof library. Its style, documentation, structure, naming and proof techniques may not match what a project such as [Prosa](https://prosa.mpi-sws.org/) expects, and it has not been through that project's review. Contributing a result means reworking it under the library's own guidelines and with its maintainers.

### It is still a useful artifact

The files under `proofreader-report/formal/` are kept, built and documented: every file says it is AI-generated and needs human review, every statement quotes the paper, and the formalization review lays out the paper-to-formal correspondence for you to check. Once you have vetted it, you can polish the formalization and present it elsewhere if you choose: as supplementary material, in a follow-up paper, or as the starting point for a library contribution.

### What the safeguards do (and do not) remove

Proofreader takes three steps to reduce the risk of a faithful-looking but wrong formalization; none of them removes it. See [Formalization: Safeguards](Formalization#safeguards).

## Other limitations

- **PDF extraction is lossy.** Equations, subscripts and inequality directions can be garbled. Proofreader OCRs load-bearing formulas from page images and shows you the transcription, but you should check any verdict that rests on OCR'd math. Prefer LaTeX source when you have it; see [Paper Input and LaTeX](Paper-Input-and-LaTeX).
- **Cost and time vary widely.** Counterexample hunts, formalization and adjudication dominate. A paper with two clean theorems costs far less than one with eight contested ones. Use `budget=` and `total_budget=` to bound a run; see [Options and Configuration](Options-and-Configuration).
- **Web fetches.** By default (`fetch=yes`) the defender and `verify-restatement` may fetch cited open-access sources. Use `fetch=no` for a confidential or double-blind draft.
- **Independence depends on the tool.** In tools without fresh-context subagents, the defender and arbiter run inline and the report is marked `independence: degraded`.
- **Writing quality is out of scope.** Proofreader does not review prose, organization, related work or figures.
