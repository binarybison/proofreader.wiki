# Troubleshooting

## Start here

Run `/proofreader-setup check`. It installs and writes nothing, and reports the status of PDF extraction, LaTeX, your prover, your library, a test compile and your settings file, with the command that fixes anything not `ok`.

## A `/proofread` run failed on a missing tool or library

Run [`/proofreader-setup`](First-Time-Setup). With formalization on, `/proofread` test-compiles your library before launching; if that preflight fails, it shows the error and offers `formalize=off` or stopping to fix the setup.

## Rocq reports "bad version number" or cannot find Prosa

Compiled Rocq files load only under the Rocq version that built them, so a Prosa built in one opam switch fails in another (`… has bad version number … compiled with another version of Rocq`). Set `opam_switch` to the switch your Prosa was built in (`/proofreader-setup` finds it by test-compiling in every switch), or re-run `/proofreader-setup`. See [Prosa: Why Proofreader records the opam switch](Prosa#why-proofreader-records-the-opam-switch).

## The opam package gives an older Prosa than the latest release

The Rocq opam repository can trail Prosa's newest release. Install from source instead: `/proofreader-setup` detects this and recommends it, and the [Prosa](Prosa#installing-prosa) page has the commands.

## PDF verdicts look wrong around equations

PDF extraction can silently garble math. Check the *OCR-based equations* section of `report.md` against the paper, and prefer LaTeX source when you have it. Make sure `pymupdf` and `pymupdf4llm` are installed; without them Proofreader falls back to weaker extraction and cannot render pages for OCR. See [Paper Input and LaTeX](Paper-Input-and-LaTeX).

## The run takes too long or costs too much

- Set `total_budget=<minutes>` to cap the whole run and `budget=<minutes>` to cap each hunt or formalization.
- Use `hunt=audit` to hunt only where the audit found a falsifiable issue.
- Restrict formalization with `targets=<labels>`, or leave it off.
- Across drafts, use [`/diff-proofread`](Workflows#revision-rounds-with-diff-proofread), which re-audits only proofs that changed.

## My draft is confidential or under double-blind review

Pass `fetch=no` (or save `fetch: no` in `.claude/proofreader.local.md`), so no subagent fetches cited sources from the web.

## `/proofread` says the output directory exists

It asks before overwriting. Choose a new `out=`, or rename the old directory (e.g. to `…-v1/`). Unattended runs with `confirm` write to the next free `<out>-N/` automatically.

## The report says `independence: degraded`

The defender and arbiter ran inline rather than in fresh subagents, because your tool lacks them or they were unavailable. The verdicts are structurally weaker; consider re-running in a tool with subagents, or running `defend-finding` and `arbitrate-finding` in separate conversations.

## Codex

- **Commands or agents are missing:** install with `python3 scripts/port.py install codex`, not `codex plugin` or `/import`, which skip plugin agents and commands that use `$ARGUMENTS`.
- **Project agents do not load:** Codex loads project agents only in a project you have marked as trusted.
- **Hunts or formalization cannot run commands:** use a `workspace-write` sandbox with the report directory inside the workspace. Fetching needs network access; otherwise use `fetch=no`.

## OpenCode: subagents keep running after I stop a run

Subagents run on OpenCode's background server (`opencode serve --service`), even when the run was started with `opencode run --standalone`. Killing the `opencode run` process stops the orchestrator but not subagents it has already dispatched. To stop everything, run `opencode service stop` (this ends every session on the server; OpenCode restarts it on next use). With a local model, check that it has gone idle (for LM Studio, `lms ps`).

To check that agents loaded, run `opencode debug agents`; Proofreader's six should show `mode: subagent`.

## Antigravity

- **`agy plugin list` does not show a project install:** as of `agy` 1.5.26 it lists only user-level plugins. Sessions in the project still load it.
- **Shell commands are blocked:** the App sandboxes commands by default. Allow them for the session, or adjust the agent's `commandExecutionPolicy`.
- **PDF pages read poorly:** the file viewer has been reported unreliable with non-Gemini models; the skills fall back to rendering pages to PNG.

## Install refuses to overwrite a file

`port.py install` never overwrites a file it did not put there. It names the conflicting skill or agent; rename or remove it, then re-run.

## Still stuck?

Open an issue at [github.com/binarybison/proofreader/issues](https://github.com/binarybison/proofreader/issues), including the *Problems encountered* section of `report.md` if a run got that far.
