# Quick Start

This page assumes you have [installed](Installation) Proofreader and run [`/proofreader-setup`](First-Time-Setup).

## Run the full pipeline

```text
> /proofread papers/my-draft.tex
```

A PDF works too (`/proofread papers/my-draft.pdf`), but LaTeX source is more faithful; see [Paper Input and LaTeX](Paper-Input-and-LaTeX).

Before launching, `/proofread` prints a short plan (the stages, roughly how many audits, hunts and formalizations it expects) and waits for you to confirm. Pass the bare flag `confirm` to skip that pause for unattended runs.

With formalization and time caps:

```text
> /proofread papers/my-draft.tex formalize=rocq library=prosa budget=20 total_budget=60
```

See [Options and Configuration](Options-and-Configuration) for every setting, and [Prosa](Prosa) for setting up the library used here.

> [!NOTE]
> Expect a full run to take a while and to use a non-trivial number of tokens. Cost is dominated by counterexample hunts, formalization and adjudication, and it varies widely with how many results are flagged. Use `total_budget=` to cap wall-clock time.

## Read the report

Results land in `proofreader-report/` (change with `out=`). Start with:

- **`report.md`**: the top-level summary. Its *Confirmed findings* section lists every result the arbiter judged a real flaw, with links to the evidence.
- **`findings/<label>.md`**: one brief per confirmed flaw, addressed to you as the author: what fails, the evidence, and a proposed fix.
- **`formalization-review.md`** (only if formalization ran): the paper's text beside each formal statement, for you to check. **Read it before trusting any formal outcome.**

`report.md` also has sections for open questions, dismissed concerns (flags the arbiter rejected), proof-style concerns, errors in worked examples and figures, OCR'd equations to check by hand, a run record and any problems encountered.

[Reading the Report](Reading-the-Report) explains every verdict. [How It Works](How-It-Works#report-directory) describes the rest of the directory.

## Then what?

1. Triage each confirmed finding: tighten a precondition, rewrite the proof, or revise the result.
2. Optionally run `annotate-latex` to put `% PROOFREADER` comments next to the affected proofs in your source.
3. Revise, re-run `/proofread` into a new directory, and compare with `/diff-proofread`.

[Workflows](Workflows) walks through this loop in detail.
