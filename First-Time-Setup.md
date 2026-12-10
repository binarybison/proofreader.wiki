# First-Time Setup

After [installing](Installation), run the setup command once in the directory where you will work on your paper:

```text
/proofreader-setup
```

(`$proofreader-setup` in Codex.) It takes you from "plugin installed" to "`/proofread` runs with the settings you want", and records your choices so later runs need no flags.

## What it does

1. **Reads existing settings** from `.claude/proofreader.local.md`, if present, and uses them as defaults. Settings live per working directory, so you can keep one file per paper project.
2. **Checks paper input.** Verifies that `pymupdf` and `pymupdf4llm` import, and offers to install them. Without them, Proofreader falls back to weaker text extraction and cannot render pages for equation OCR. LaTeX source needs nothing extra.
3. **Asks for an output format** for finding briefs and the formalization review: `markdown` (default), `latex`, `html` or `pdf`. For `latex` and `pdf` it checks for `latexmk` and `lualatex`/`xelatex`, and tells you how to install a TeX distribution if they are missing. It does not install one itself.
4. **Offers optional formalization** (Lean or Rocq), explaining what it costs: a toolchain, a built library, and much longer runs. See below.
5. **Offers the remaining standing choices:** `mode`, `fetch`, `total_budget` and `domain`, each with its default and a reason you might change it.
6. **Writes `.claude/proofreader.local.md`** after showing you its full content, keeping any keys you did not change.

It ends with a table of each check (PDF extraction, LaTeX, prover, library, test compile, settings file), its status (`ok`, `installed`, `skipped`, `missing`, `failed`), and the exact command to fix anything that is not `ok`.

**It asks before acting.** Every install, build, clone or file write is shown first and waits for your approval. It installs into your active Python environment, opam switch or `elan`, never uses `sudo` or `--break-system-packages` without asking, and never modifies a library checkout except to build it.

## Setting up formalization

Formalization is optional. If you plan to use it, read [Formalization](Formalization) and the [disclaimers about autoformalized proofs](Limitations-and-Disclaimers#autoformalized-proofs) first.

### Rocq with Prosa

[Prosa](https://prosa.mpi-sws.org/) is the established library for real-time scheduling. Setup:

1. Checks for Rocq (`rocq --version`, or `coqc --version` on older installs) and your opam switches.
2. Looks for an existing Prosa: a checkout you name, an opam install, or a `prosa*` directory in likely places such as `~/prosa`, `~/src` or `~/code`.
3. Test-compiles a two-line file that imports a Prosa module, using the exact command the formalizer uses. A library counts as ready only when this compiles.
4. If Prosa is missing, offers to build it from source, step by step. The opam package `coq-prosa` stops at 0.5 (Coq < 8.17), so for Rocq 9.x Prosa is built from source: clone `https://github.com/PROSA-Project/prosa`, use an opam switch with the Rocq and MathComp versions Prosa's README requires (at the time of writing, `rocq-core` 9.0–9.1 and MathComp 2.4–2.5), and run `make -j<cores>` (about 5 minutes on 8 cores).
5. Records `library:` as the checkout's absolute path, or `prosa` for an opam install.

### Lean

Proofreader formalizes on a Lake project you name.

1. Checks for `elan`, `lake` and `lean`, and offers the official `elan` installer if they are missing.
2. Asks which library to use. There is no established Lean library for real-time scheduling today; for a real-time paper, Rocq with Prosa is the stronger choice. For a mathematics or theory paper, Mathlib suffices, and setup can create a Mathlib project for you (`lake new <name> math`, `lake exe cache get`, `lake build`).
3. For an existing project, reads the `lakefile` for the root module, builds it if you agree, and test-compiles a two-line import.
4. Records `library:` as the project's absolute path.

Setup also asks which results to formalize (`targets`, default `flagged`) and a per-subagent time budget (`budget`, in minutes).

## Verifying an existing setup

```text
/proofreader-setup check
```

With `check`, setup installs nothing and writes nothing; it only reports. You can also pre-answer questions: `/proofreader-setup formalize=rocq library=~/prosa`.

## Next step

[Quick Start](Quick-Start).
