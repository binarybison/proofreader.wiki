# Prosa

[Prosa](https://prosa.mpi-sws.org/) is the exemplar library for Proofreader's optional [formalization](Formalization) stage. Proofreader itself is library-agnostic: it formalizes on any Lean or Rocq library you name. For real-time systems papers, though, we recommend Rocq with Prosa, and [`/proofreader-setup`](First-Time-Setup) can install both for you.

> [!CAUTION]
> Building on Prosa makes formal statements rest on reviewed definitions, but it does not make an AI-generated formalization trustworthy. Check every statement against your paper before relying on it, and do not treat the generated code as a Prosa contribution. See [Limitations and Disclaimers](Limitations-and-Disclaimers#autoformalized-proofs).

## What Prosa is

Prosa is an open-source library of definitions and machine-checked proofs for real-time schedulability analysis, written for the [Rocq Prover](https://rocq-prover.org). It has been developed since 2016 by the MPI-SWS Real-Time Systems group and contributors. Prosa prioritizes readability over all other concerns, so that its specifications stay accessible to real-time researchers without a background in formal proofs. It is organized as:

| Module | Contents |
|---|---|
| `behavior/` | Trace-based semantics of system behavior: jobs, arrival sequences, schedules, service. Every result builds on it. |
| `model/` | System models: task models, arrival curves, processor models, preemption models, scheduling policies. Mutually exclusive alternatives (e.g. sporadic vs. periodic, uni- vs. multiprocessor) that results pick and choose from. |
| `analysis/` | Definitions and facts needed to establish properties such as schedulability and response time. |
| `results/` | High-level analysis results, including response-time analyses for a range of models and policies. |
| `implementation/` | Concrete instances of the axiomatic models, which show the model assumptions are not contradictory. |

## Why Prosa is the exemplar

- **Reviewed definitions.** Formal statements are only as faithful as the definitions beneath them. Building on Prosa's definitions of tasks, jobs, arrivals, schedules, policies and schedulability means the foundation has already been reviewed by the community, rather than invented by an LLM for one paper.
- **Readable definitions.** The formalization review names the Prosa definition each statement rests on. Because Prosa is written to be read by scheduling researchers, you can open those definitions and judge whether they mean what your paper means, which is exactly the check the review asks of you.
- **Existing results to start from.** When Prosa already formalizes your result or a close variant (for example, one of its response-time analyses), the formalizer starts from it and says so in its report.
- **Coverage.** Most of what a real-time scheduling paper assumes (sporadic tasks, arrival curves, fixed-priority and EDF scheduling, preemption models, uniprocessor and multiprocessor platforms) already has a Prosa definition.

## Installing Prosa

### With `/proofreader-setup` (recommended)

```text
/proofreader-setup formalize=rocq
```

Setup first checks **every** opam switch, and any Prosa checkout it can find, for a Prosa that compiles. If none does, or the one it finds is older than the latest release, it offers to install the latest release. It compares the latest release tag with the newest opam package and recommends whichever route installs the latest release. Neither Proofreader nor its documentation hardcodes a Prosa, Rocq or OCaml version. It shows every command before running it, and runs nothing without your approval.

| Route | What it does | Use it when |
|---|---|---|
| **From source** | Clones Prosa, checks out the latest release tag, creates a switch with Prosa's own `scripts/mk-opam-switch.sh` (which pins the Rocq and MathComp versions that release needs), and builds it with `make`. | The opam repository trails the latest release, or you want to browse or modify the sources. |
| **Released package** | Creates a dedicated, initially empty opam switch, `proofreader-prosa`, with the Rocq opam repository, and installs the `rocq-prosa` package; opam picks a compatible OCaml. | The opam repository has the latest release, and you want to use Prosa, not modify it. |
| **Guide only** | Prints the complete, commented command sequence for the route you choose. | You would rather run the installation yourself. Re-run `/proofreader-setup` afterwards to test and save the settings. |

Creating a switch compiles OCaml, Rocq and MathComp, which takes a while. Setup ends by test-compiling a Prosa import and saving `library:` and `opam_switch:` to `.claude/proofreader.local.md`.

### Manually

The full commands, including how to compare the latest release with the newest opam package, are in [`docs/install.md`](https://github.com/binarybison/proofreader/blob/main/docs/install.md#rocq-and-prosa). In brief, from source:

```sh
brew install opam && opam init        # if opam is missing (macOS; Linux: see opam.ocaml.org)
git clone https://gitlab.mpi-sws.org/RT-PROOFS/rt-proofs.git ~/prosa
cd ~/prosa
git checkout "$(git tag --sort=-v:refname | head -1)"   # latest release
less scripts/mk-opam-switch.sh                           # read it first: it names the switch it creates
bash scripts/mk-opam-switch.sh
opam exec --switch=<switch-it-created> -- make -j"$(getconf _NPROCESSORS_ONLN)"
```

and then in `.claude/proofreader.local.md`:

```markdown
---
formalize: rocq
library: /Users/you/prosa
opam_switch: <switch-it-created>
---
```

Once the opam repository has the latest release, the released package is simpler: `opam switch create proofreader-prosa --empty --repositories=default,rocq-released=https://rocq-prover.org/opam/released`, then `opam install --switch=proofreader-prosa rocq-prosa`, with `library: prosa` and `opam_switch: proofreader-prosa`. Prosa's own [README](https://gitlab.mpi-sws.org/RT-PROOFS/rt-proofs/-/blob/master/README.md) is the authority on dependency versions.

### Why Proofreader records the opam switch

Prosa compiled under one Rocq version cannot be loaded by another; Rocq rejects the compiled files with a *bad version number* error. Many Rocq users have several opam switches, so Proofreader records the one your Prosa was built in (`opam_switch`) and runs every check through `opam exec --switch=…`, whatever switch your shell has active.

## Using Prosa with Proofreader

```text
> /proofread papers/my-rtss-draft.tex formalize=rocq library=prosa
> /proofread papers/my-rtss-draft.tex formalize=rocq library=~/prosa targets=theorem-3 budget=25
```

With your settings saved, `formalize=rocq` alone is enough. Before launching, `/proofread` test-compiles a Prosa import in the recorded switch, so a broken setup costs seconds rather than most of a run.

The formalizer writes everything under `proofreader-report/formal/` and never modifies Prosa. Its files follow Prosa's idiom (MathComp/ssreflect style; `H_`, `job_`, `task_` and `valid_*` naming), and each records the exact check command, Prosa version and Rocq version.

## Reading Prosa definitions

Checking the [formalization review](Formalization#checking-it-yourself-the-formalization-review) means reading the Prosa definitions it names. Browse them in Prosa's [online documentation](https://prosa.mpi-sws.org/documentation.html), or, in a source checkout, generate it locally with `make htmlpretty -j`.

## After you have vetted a formalization

If you publish a formalization built on Prosa, for example as supplementary material, cite Prosa too; see its [publications page](https://prosa.mpi-sws.org/publications.html). The generated code is **not ready to merge** into Prosa: its style, structure and proof techniques have not been through Prosa's review. To contribute a result, rework it under Prosa's contribution guidelines and with its maintainers.

## Other libraries

- **Another Rocq library:** build it in an opam switch, and set `library:` to its checkout path and `opam_switch:` to the switch. Proofreader reads its logical name from `_CoqProject`.
- **Lean:** set `library:` to a Lake project. For mathematics or theory papers, Mathlib suffices. There is no established Lean library for real-time scheduling today.

See [First-Time Setup](First-Time-Setup#setting-up-formalization).
