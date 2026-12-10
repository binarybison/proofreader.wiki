# Reading the Report

`report.md` summarizes the run; the per-stage files hold the evidence. This page explains every verdict and outcome scale you will see.

## `report.md` sections

| Section | Contents |
|---|---|
| *Summary* | What the paper claims, counts of results / flagged / confirmed, the extraction basis (`latex_source`, `pdf_text_clean` or `pdf_text_with_ocr`), and the domain packs used. |
| *OCR-based equations* | Every equation transcribed from a page image, with a `Human-check` line naming characters to verify. Only for PDF input. |
| *Confirmed findings* | Results the arbiter judged `true_positive` or `likely_true_positive`, linked to their briefs. Findings marked **proof only** mean the result likely holds but the paper's proof does not establish it. |
| *Formal evidence* | One row per formal statement file: outcome, statement-review verdict and what it establishes. Only when formalization ran. |
| *Errors in examples and figures* | Mistakes in worked examples, figures and tables. Reported, not adjudicated. |
| *Open questions* | `inconclusive` verdicts, `open` formalizations, and anything skipped for time. |
| *Dismissed concerns* | Flags the arbiter judged false positives, with the reason. |
| *Proof-style concerns only* | Gaps or unclear steps that do not threaten the result. |
| *Run record* / *Problems encountered* | Settings, budgets, and anything that failed or was missing. |

## Stage 1: first-pass verdicts (`evaluation.md`)

`correct` · `likely_correct` · `uncertain` · `likely_flawed` · `flawed`

`correct` is used only when every step is spelled out. Results at `uncertain` or worse are flagged for audit; in `adversarial` mode, `likely_correct` is flagged too. A first-pass verdict is a triage signal, not a finding.

## Stage 2: audits (`audits/<label>.md`)

Each audit gives a verdict on the same five-point scale and lists issues, each with:

- **Severity:** `minor` · `moderate` · `serious` · `critical`
- **Counterexample-falsifiable?** `yes` if a concrete instance could violate the claim, `no` if the issue is structural (a gap in reasoning). A `yes` at `moderate` or above triggers a full counterexample hunt.

Audits separate two questions: whether the **result** is true and whether the **proof** is sound. A true result with an unsound proof still needs a fix, but a different one.

## Stage 3: counterexample outcomes (`counterexamples/<label>.md`)

| Outcome | Meaning |
|---|---|
| `counterexample_found` | A fully valid instance (every precondition checked exactly) violates the theorem's conclusion. |
| `proof_step_counterexample` | An instance breaks a step of the proof, while the theorem's conclusion holds or is unchecked. The question becomes whether the proof establishes the result. |
| `no_counterexample` | Nothing found within the stated search bounds. Not evidence of correctness; after a serious audit concern, it usually means the proof, not the result, needs tightening. |
| `inconclusive` | The hunt could not resolve the question (e.g. a load-bearing formula was illegible). The report says what would resolve it. |

The verification scripts are kept next to each report so you can re-run them.

## Stage 4: arbiter verdicts (`arbiters/<label>.md`)

| Verdict | Meaning |
|---|---|
| `true_positive` | The flaw is genuine, the arbiter verified it independently, and the defense does not overcome it. |
| `likely_true_positive` | Evidence strongly favors the audit, with minor residual uncertainty (e.g. a cited reference that could not be retrieved). In `adversarial` mode, genuine ties land here. |
| `inconclusive` | Cannot be resolved from the available evidence, or neither side is right. |
| `likely_false_positive` | The defense is persuasive, though the concern is not fully ruled out. |
| `false_positive` | The audit was wrong, e.g. a reasoning error or a counterexample that violates a precondition. |

For confirmed findings the arbiter also classifies the flaw:

- **Flaw type:** `proof_gap`, `incorrect_formula`, `missing_precondition`, `false_independence`, `notation_ambiguity`, `wrong_cited_result`, `incomplete_case_analysis`, `other`.
- **Safety impact:** `unsafe_bound`, `suboptimal_claim`, `misleading_comparison`, `no_safety_impact`.
- **Severity** (`minor` … `critical`), **scope** (`isolated`, `propagates_to_dependents`, `affects_citing_papers`) and the downstream results affected, plus a quantitative magnitude where possible (e.g. "72 cycles too tight").

## Formalization outcomes

See [Formalization: Outcomes](Formalization#outcomes) for `proved`, `refuted`, `proved_conditional`, `proved_restricted`, `bounded_check`, `open` and `not_formalized`.

> [!CAUTION]
> A formal outcome is only as good as the correspondence between the formal statement and your paper. Read it through the statement-review verdict below, and then check the statement yourself in the formalization review.

## Statement-review verdicts

Let *P* be the paper's claim and *F* the formal statement.

| Verdict | Relationship | A proof of *F* means | A refutation of *F* means |
|---|---|---|---|
| `faithful` | *F* ⇔ *P* under readings the paper supports | no counterexample to *P* | *P* is false |
| `faithful_with_noted_choices` | *F* ⇔ *P* given the stated modeling choices | no counterexample under those readings | *P* is false under those readings; check whether another reading survives |
| `weaker` | *P* ⇒ *F* (e.g. *F* adds a hypothesis) | little about *P* | *P* is false |
| `stronger` | *F* ⇒ *P* (e.g. *F* drops a hypothesis) | no counterexample to *P* | little about *P* |
| `different` | neither implies the other | nothing reliable | nothing reliable |
| `vacuous_suspect` | hypotheses may be unsatisfiable | nothing until a witness is checked | — |

When the paper admits several readings, the review gives a verdict per reading, leading with the one the paper's proof argues for.

Remember that the reviewer is an LLM, and that even a `faithful` verdict is a claim for you to check. See [Limitations and Disclaimers](Limitations-and-Disclaimers#autoformalized-proofs).

## Finding briefs (`findings/<label>.<ext>`)

Each confirmed flaw gets a self-contained brief addressed to the paper's author: what fails, the evidence (counterexample, formal evidence, arbiter rationale) and a proposed fix. Adapt it as you see fit for a revision, a note to coauthors or an erratum.
