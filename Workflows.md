# Workflows

These are the end-to-end stories Proofreader is built for. For narrower one-off uses, see [Targeted Use](Targeted-Use).

## Pre-submission self-review

You have a draft and want to find the holes before a reviewer does.

1. **Use the LaTeX source if you have it.** Theorem-environment boundaries, math and `\label`/`\ref` structure survive LaTeX extraction exactly; PDF extraction is heuristic. See [Paper Input and LaTeX](Paper-Input-and-LaTeX).
2. **Run the full pipeline** in the default adversarial mode, into a versioned directory:
   ```text
   > /proofread papers/my-draft.tex out=proofreader-report-v1/
   ```
   The orchestrator prints a plan and waits for confirmation. Adversarial mode is the right setting here: you want the worst plausible reading of your own work, so you can decide what to harden *before* submission.
3. **Triage the confirmed findings.** For each `true_positive` or `likely_true_positive`, decide whether the fix is a tightened precondition, a proof rewrite or a revised result. Findings marked *proof only* mean the result likely holds but the published proof does not establish it. See [Reading the Report](Reading-the-Report).
4. **Check any formal evidence yourself.** If you ran with `formalize=`, read `formalization-review.<ext>` and confirm each statement says what your theorem says before counting a `proved` outcome in your favor. See [Limitations and Disclaimers](Limitations-and-Disclaimers#autoformalized-proofs).
5. **Annotate your source.** Run `annotate-latex` to place `% PROOFREADER` comments next to the affected proofs. They do not change the rendered PDF. See [Paper Input and LaTeX](Paper-Input-and-LaTeX#annotating-your-latex-source).
6. **Revise** one annotation at a time, removing each as you fix the underlying issue.
7. **Verify the fixes** with a revision round (below), and iterate until no regressions or new findings appear.

## Revision rounds with `/diff-proofread`

After revising, run `/proofread` on the new draft into a fresh directory, then compare:

```text
> /proofread papers/my-draft.tex out=proofreader-report-v2/
> /diff-proofread proofreader-report-v1/ proofreader-report-v2/
```

`/diff-proofread` accepts either two papers or two existing report directories. With raw papers, it first runs `/proofread` on each with the same `mode` and `domain`. It matches results across versions by label, then by statement text for renumbered results, and classifies each:

| Class | v1 → v2 | Meaning |
|---|---|---|
| **Regression** | correct → flawed | Your edit introduced a problem. Listed first: highest priority. |
| **Fixed** | flawed → correct | Issue resolved. |
| **Partially fixed** | flawed → uncertain | Severity reduced; concerns remain. |
| **Unfixed** | flawed → flawed | Issue persists. |
| **Stable** | correct → correct | Unchanged. |
| **New** / **Removed** | — | Result added or dropped; confirm removals were intentional. |

It also diffs result truth and proof soundness separately, so a proof-only rewrite shows up. Audits whose verbatim proof text and model-map rows did not change are reused, and formal artifacts carry forward when a statement is unchanged, so only the proofs you touched cost anything.

**Tip:** keep the report directories under version control next to the draft. The audit history becomes a record for coauthors and for your future self.

## Reviewing your past publications

You want to audit results you have already published, to issue errata, inform follow-up work, or sharpen your sense of which patterns to scrutinize in current drafts.

1. **Prioritize.** Token cost compounds across a publication record, so do not bulk-run blindly. Start with results that downstream papers rely on, headline theorems, anything you have had a nagging doubt about, and theorems restated from prior work.
2. **Prefer LaTeX source** if you still have it. For older PDFs, check the OCR'd equations in `report.md` before trusting verdicts that rest on them.
3. **Run `/proofread`** in the default adversarial mode.
4. **Let the defender and arbiter filter false positives.** Older papers often defer proofs to technical reports, appendices on author webpages or journal versions; the defender can fetch these (unless `fetch=no`). The chain is designed to be conservative against the audit.
5. **Check existing errata** before treating a finding as new.
6. **Run `verify-restatement`** on theorems your paper restated from prior work. Precondition drift and strengthened conclusions in restatements are a common, hard-to-spot flaw that propagates as if it were the original result.
7. **Decide what to do with each confirmed finding:** a private note, a footnote in a successor paper, an entry on your errata page, a formal erratum, or, rarely, contacting authors who cited the result. `writeup-finding` drafts a brief you can adapt for any of these.

## Composing with a writing review

Proofreader deliberately does not review writing quality. For a complete pre-submission pass, chain it with a general review tool:

```text
> /proofread papers/my-draft.pdf
> [review confirmed findings, revise]
> /review papers/my-draft.pdf          # or any general writing-review tool
> [revise prose, organization, related work]
```

Run Proofreader first: correctness fixes usually require larger revisions than prose fixes, and polishing prose on a still-changing draft wastes effort.
