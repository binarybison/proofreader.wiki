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

It ends with a table of each check (PDF extraction, LaTeX, prover, opam switch, library, test compile, settings file), its status (`ok`, `installed`, `skipped`, `missing`, `failed`), and the exact command to fix anything that is not `ok`.

**It asks before acting.** Every install, build, clone or file write is shown first and waits for your approval. It installs into your active Python environment, opam switch or `elan`, never uses `sudo` or `--break-system-packages` without asking, and never modifies a library checkout except to build it.

## Setting up formalization

Formalization is optional, and Proofreader works with any Lean or Rocq library. For real-time systems papers we recommend Rocq with [Prosa](Prosa); for mathematics or theory papers, Lean with Mathlib. If you plan to use formalization, read [Formalization](Formalization) and the [disclaimers about autoformalized proofs](Limitations-and-Disclaimers#autoformalized-proofs) first.

### Rocq with Prosa (recommended for real-time papers)

[Prosa](Prosa) is the exemplar library: the established, readable Rocq library for real-time schedulability analysis. Setup can install it for you.

1. **opam.** Checks for opam, the OCaml package manager through which Rocq and Prosa are distributed, and offers to install it (`brew install opam` on macOS, the distribution package or official installer on Linux) and run `opam init`.
2. **Finds an existing Prosa** in **every** opam switch, not only the active one, and in checkouts it finds or you name (`~/prosa`, `~/src`, `~/code`, …). A Prosa compiled under one Rocq version cannot be loaded by another, so each candidate is paired with the switch it was built in.
3. **Test-compiles** a one-line Prosa import with `opam exec --switch=<switch> -- rocq c …`, the command the formalizer uses. A library counts as ready only when this compiles.
4. **If none compiles, or the one found is older than the latest release, offers to install the latest Prosa release.** It compares the latest release tag with the newest opam package and recommends whichever route installs the latest release:
   - **From source:** a checkout of the latest release, in a switch created by Prosa's own `scripts/mk-opam-switch.sh`, built with `make`. The route while the opam repository trails the latest release, and for browsing or modifying Prosa.
   - **Released package:** a dedicated switch, `proofreader-prosa`, with the `rocq-prosa` package from the Rocq opam repository, once opam has the latest release.
   - **Guide only:** the complete command sequence, for you to run yourself.

   Creating a switch compiles OCaml, Rocq and MathComp, which takes a while; setup says so before starting. Versions come from Prosa's own README and scripts, not from Proofreader, so they stay current.
5. **Records** `library:` (`prosa` for the package, or the checkout path) and `opam_switch:`, so `/proofread` uses the right Rocq whatever switch your shell has active.
6. **Points you to Prosa's documentation**, since checking the formalization review means reading the Prosa definitions it names.

See the [Prosa](Prosa) page for details and the manual commands.

### Another Rocq library

Setup asks for the checkout path, reads the logical name from its `_CoqProject` and its build steps from its README, finds the switch it builds in, test-compiles an import, and records `library:` and `opam_switch:`.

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

With `check`, setup installs nothing and writes nothing; it only reports. You can also pre-answer questions: `/proofreader-setup formalize=rocq library=~/prosa opam_switch=my-rocq-switch`.

## Next step

[Quick Start](Quick-Start).
