# Formalization (optional)

> [!CAUTION]
> **AI-generated formalizations must be reviewed by a person before you rely on them.** A kernel check shows only that each proof is valid for its formal statement *as written*. It does not show that the statement, or the definitions beneath it, mean what your paper means. Proofreader is neither sound nor complete, with or without a formal proof, and the generated code is **not ready to merge** into a proof library. Read [Limitations and Disclaimers: Autoformalized proofs](Limitations-and-Disclaimers#autoformalized-proofs) before using this feature.

A counterexample hunt that finds nothing is weak evidence: it sampled the space and came back empty. With `formalize=lean` or `formalize=rocq`, `/proofread` adds Stage 3b, which states target results in a proof assistant on a foundational library you name and tries to settle them with a kernel check.

```text
> /proofread papers/my-draft.tex formalize=rocq library=prosa
> /proofread papers/my-draft.tex formalize=rocq library=~/prosa targets=theorem-3,lemma-5 budget=25 total_budget=90
> /proofread papers/my-draft.tex formalize=lean library=~/lean/my-math-project
```

## Choosing a library

Proofreader is library-agnostic: it formalizes on any Lean or Rocq library you name. Formal statements are built on the library's definitions (for a real-time paper: tasks, jobs, arrival sequences, schedules, policies and schedulability), rather than on definitions invented for the occasion. The library's definitions have been reviewed, so statements inherit their rigor, and nothing foundational is rebuilt per paper.

| Paper | Recommended library |
|---|---|
| Real-time systems | **Rocq with [Prosa](Prosa)**, the exemplar: the established, readable library for schedulability analysis. `/proofreader-setup` can install it for you. |
| Mathematics, theoretical CS | **Lean with Mathlib**, or a Lean library built on it. There is no established Lean library for real-time scheduling today. |
| Anything else | Any Lean project or Rocq development you already use. |

[`/proofreader-setup`](First-Time-Setup#setting-up-formalization) finds a library you already have, installs Prosa (with your approval, or as commands for you to run), or creates a Mathlib project, and test-compiles it. For Rocq it also records the opam switch the library was built in (`opam_switch`), since compiled Rocq files load only under the Rocq version that built them. The formalizer **never modifies the library**: it writes into `proofreader-report/formal/` and checks against the library's build, recording the exact check command, library version and toolchain.

## What gets built

All formalized results for a paper live in **one shared module tree** under `proofreader-report/formal/`:

```
formal/
├── FormalizationMap.md     # each paper concept → the library notion that expresses it
├── Model.lean|.v           # shared paper-specific definitions (append-only)
├── Helpers.lean|.v         # shared proved helper lemmas
└── <Module>/               # e.g. Lemma1/, Theorem4/
    ├── Statement.lean|.v   # the formal statement, quoting the paper
    ├── Statement<N>.*      # any variant (repaired statement, special case)
    ├── Check.lean|.v       # proof or refutation (neutral name)
    ├── report.md           # formalizer's report
    └── review.md           # independent statement review
```

Downstream theorems import already-proved `<Dep>.Check` modules directly rather than copying the model or re-proving lemmas, and tightly coupled dependency chains can be formalized together in one pass. Results that were not flagged start right after Stage 1, in dependency order.

The files are literate: each opens with the disclaimer and a header, every declaration has a comment tied to its location in the paper, and each `Check.*` starts with a proof roadmap noting departures from the paper's proof. The code follows the library's idiom (MathComp/ssreflect and Prosa naming for Rocq; Mathlib style for Lean).

### Counterexample-guided proof loop

When a proof attempt stalls on an intermediate lemma or side condition, the formalizer probes the stuck goal immediately: in Lean or Rocq (`#eval` or bounded checks) when the library exposes a computable model, or in Python/Z3 when the statement is noncomputable or needs broad search. Any witness to the main statement is certified back in `Check.*`. If a target still ends `open` or `proved_restricted` on a concrete mathematical obstruction, `/proofread` may dispatch one targeted `find-counterexample` hunt seeded with where it got stuck.

## Outcomes

Each statement file gets one outcome. When the paper's claim admits several readings, the headline statement is the reading the paper's proof argues for.

| Outcome | Meaning |
|---|---|
| `proved` | The kernel accepted a proof of the formal statement. |
| `refuted` | The kernel accepted a proof of its negation (a certified counterexample). |
| `proved_conditional` | Proved, assuming other results of the paper that were **not** themselves proved. |
| `proved_restricted` | Proved for a stated special case only. |
| `bounded_check` | Holds on every instance in a stated finite domain (kernel-checked; external Z3 checks are weaker and labeled so). |
| `open` | Neither proved nor refuted within the budget; the report says where it got stuck. |
| `not_formalized` | Not stated (e.g. a library gap or time ran out). |

**What an outcome means depends on the statement review.** Read every outcome through the independent reviewer's verdict; see [Reading the Report: Statement-review verdicts](Reading-the-Report#statement-review-verdicts). For example, `proved` on a statement reviewed as `weaker` says little about your claim, and `refuted` on a statement reviewed as `stronger` says little either.

A formal proof that the **result** holds does not show that the **paper's proof** is sound, so proof-only findings survive formalization.

## Safeguards

Three safeguards reduce the risk of proving the wrong statement. **None removes it.**

1. **Statement first, in its own file.** Each statement is written in `<Module>/Statement.*` (importing append-only `Model.*`), quoting the paper and listing every modeling choice the paper left implicit. Proof code lives in separate, neutrally named `Check.*` files and may not weaken `Statement` or existing `Model` definitions. Every variant the formalizer also settles gets its own `Statement<N>.*` file and its own review; an outcome on an unreviewed statement is reported as unreviewed and not used in adjudication.
2. **Independent statement review.** A fresh `review-formal-statement` subagent, isolated from `Helpers.*`, `Check.*`, the formalizer's report and the `formal/` directory listing, judges whether each statement is faithful to the paper, stronger, weaker or different. It watches in particular for preconditions smuggled in from the paper's proof. It records SHA-256 hashes of `Statement.*` and `Model.*`, and `/proofread` re-reviews if either changed afterwards.
3. **Non-vacuity and axiom hygiene.** Each statement gets a non-vacuity witness checked directly, so a statement with unsatisfiable hypotheses cannot be "proved" trivially. Final artifacts may use no `sorry`/`admit`, no `native_decide`, and no axioms beyond the standard three (`propext`, `Classical.choice`, `Quot.sound` in Lean; closed under the global context in Rocq).

The statement reviewer is itself an LLM. Its verdict is a lead for you to verify, not a conclusion.

## Checking it yourself: the formalization review

Only you can say for certain what your theorem means. `writeup-formalization` produces `formalization-review.<ext>` (Markdown, LaTeX, HTML or PDF, per `format`), which opens with a disclaimer and puts everything that judgment needs in one place:

- the paper's text for each result, beside its formal statement verbatim;
- every model definition Proofreader wrote (library definitions are trusted and only named);
- the formalization map from paper notions to library notions, and the justification for each modeling choice;
- a part-by-part correspondence table;
- the independent review, the outcome and its axioms;
- specific questions for you;
- a single command to reproduce the check.

It shows no proofs: the kernel has checked them, so your attention goes to **what** was proved.

## After you have vetted it

The formalization is an artifact for you to review, not a library contribution. Its style, structure and proof techniques may not match a project such as [Prosa](Prosa#after-you-have-vetted-a-formalization), and it has not been through that project's review. If you choose, you can polish it and present it as supplementary material, in a follow-up paper, or as the starting point for a contribution made under the library's own guidelines and with its maintainers.
