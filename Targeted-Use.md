# Targeted Use

Every skill, agent and command can be invoked on its own. These patterns cover narrower jobs than a full `/proofread`. In Claude Code, describe what you want and name the component; skills load automatically and agents are dispatched as fresh subagents.

## Try to break one theorem

You suspect one result. Skip everything else.

```text
> Use find-counterexample on Theorem 3 of papers/my-paper.pdf.
>   Theorem 3 states: "<paste statement>"
>   Proof: "<paste verbatim proof>"
>   System model: implicit-deadline sporadic tasks, m identical processors,
>     non-preemptive global scheduling.
```

The agent identifies attack surfaces from the proof, writes Python verification scripts to your working directory, iterates, and returns one report. If you already know the suspect step, say so and it becomes the primary attack surface:

```text
> Use find-counterexample on Theorem 3. The suspicious step is line 4 of the
>   proof, where the inductive step substitutes a lower bound for an upper
>   bound. Try parameter regimes where this gap is amplified.
```

## Audit one proof you just wrote

```text
> Use audit-proof in adversarial mode on the proof of Lemma 4 below.
>   Statement: "<paste>"
>   Proof: "<paste>"
>   System model: "<paste>"
```

If any issue is counterexample-falsifiable at `moderate` severity or worse, follow up with a counterexample hunt.

## Stress-test a finding you already have

A coauthor or reviewer flagged an issue, and you want an independent judgment before editing.

```text
> /stress-test-defense Theorem 3
>
> Audit: "<paste the concern>"
> Counterexample (if any): "<paste or 'none'>"
> Paper: papers/my-draft.pdf
```

This dispatches a fresh defender, then a separate fresh arbiter, and synthesizes both. It also works when the audit found only proof-style gaps and no falsifiable claim: the defender argues whether the gaps are presentation-only or load-bearing.

## Anticipate a referee objection

```text
> Use defend-finding on the following hypothetical objection:
>   "Theorem 5's proof implicitly assumes the schedule is work-conserving,
>    which contradicts the paper's claim to handle non-work-conserving policies."
> Paper: papers/my-draft.pdf
```

The defender returns the strongest legitimate defense, plus an *acknowledged flaws* section if the objection lands. Use it to decide whether to harden the proof or revise the claim.

## First-pass triage only

```text
> Use evaluate-paper on papers/my-draft.pdf.
```

Returns the inventory with first-pass verdicts and the model map. Stop if nothing is worse than `likely_correct`; otherwise audit the results at `uncertain` or worse.

## Check a restated theorem

```text
> Use verify-restatement on Theorem 1 of papers/my-draft.pdf, which restates
>   Liu and Layland's utilization bound.
```

The agent fetches the cited source (when fetching is allowed), finds the original statement, and compares preconditions, conclusion strength and quantifier scope.

## Audit several theorems in parallel

```text
> Audit Theorem 3, Theorem 5 and Lemma 7 of papers/my-draft.pdf in
>   adversarial mode. Run them in parallel where possible.
```

## Write up a finding from your own evidence

```text
> Use writeup-finding in latex format.
>   Result: Theorem 3 of my paper.
>   Audit summary: "<paste>"
>   Counterexample: τ₁: C=2 T=5 D=5, τ₂: C=3 T=7 D=7
>   Verification: deadline miss at t=14 in simulation.
>   Decided: add precondition D_i ≤ T_i / 2.
```

Returns a self-contained brief addressed to the author, useful as a starting draft for a revision note or erratum.

## Formalize one result

```text
> Formalize Theorem 3 of papers/my-draft.tex in Rocq on Prosa (library: prosa,
>   opam switch: proofreader-prosa).
```

> [!CAUTION]
> The same caveats apply as in a full run: have the statement independently reviewed (`review-formal-statement`), and check it against your paper yourself before relying on the outcome. See [Formalization](Formalization).
