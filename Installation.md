# Installation

Proofreader is written as a Claude Code plugin. The same skills and agents run in Codex, OpenCode and Antigravity through a small installer, and in any other LLM tool by pasting the prompt files. The pipeline, prompts and report format are the same everywhere.

| | Claude Code | Codex | OpenCode | Antigravity |
|---|---|---|---|---|
| Install | plugin marketplace | `port.py install codex` | `port.py install opencode` | `port.py install antigravity` |
| Run the pipeline | `/proofread paper.pdf` | `$proofread paper.pdf` | `/proofread paper.pdf` | `/proofread paper.pdf` |
| Fresh-context subagents | yes | yes | yes | yes |
| Per-agent tool limits (e.g. arbiter cannot edit files) | yes | no: agents inherit the session's sandbox | yes | yes |
| Reading a PDF page as an image | native | renders to PNG, then `view_image` | native for whole PDFs; renders single pages | native page ranges; render fallback |
| Fetching cited sources (unless `fetch=no`) | WebFetch | `curl` via the shell, if network is allowed | `webfetch` | `read_url_content` |

## Prerequisites

- **Python 3.9+.** The installer uses only the standard library.
- **PyMuPDF** for PDF input: `pip install pymupdf pymupdf4llm`. `pymupdf4llm` is the preferred text extractor, and PyMuPDF renders pages to images for equation OCR.
- **Optional, for `format=latex` or `format=pdf`:** a TeX distribution with `latexmk` and `lualatex` (or `xelatex`).
- **Optional, for [formalization](Formalization):** a Rocq or Lean toolchain with a built library. For real-time papers we recommend Rocq with [Prosa](Prosa), which [First-Time Setup](First-Time-Setup) can install for you (opam, a dedicated switch and the `rocq-prosa` package) or walk you through. For Lean, `elan` and a built Lake project.

Clone the repository once:

```sh
git clone https://github.com/binarybison/proofreader.git ~/proofreader
```

## Claude Code (recommended)

Proofreader is not yet on a public marketplace, so install it from the local clone. Claude Code needs two steps: register the clone as a local marketplace, then install the plugin from it.

```text
/plugin marketplace add ~/proofreader
/plugin install proofreader@binarybison
```

The marketplace name (`binarybison`) comes from `.claude-plugin/marketplace.json`; the plugin name (`proofreader`) comes from `.claude-plugin/plugin.json`.

After installing, the skills load automatically on relevant prompts, the subagents can be dispatched by the orchestrators or by name, and `/proofread`, `/proofreader-setup`, `/stress-test-defense` and `/diff-proofread` are available as slash commands.

**Updating:** run `git pull` in `~/proofreader`. Claude Code reads the plugin from disk, so no reinstall is needed. The plugin follows the clone's checked-out branch.

## Codex, OpenCode and Antigravity

`scripts/port.py` translates the plugin into each tool's format (agent definitions, tool names, commands as skills where needed) and copies it into that tool's configuration directories.

```sh
cd ~/proofreader
python3 scripts/port.py install codex          # then: $proofread paper.pdf
python3 scripts/port.py install opencode       # then: /proofread paper.pdf
python3 scripts/port.py install antigravity    # then: /proofread paper.pdf
```

- **Project scope:** add `--project <dir>` to install into one project's configuration instead of your user configuration. Use it to try Proofreader in one repository, or to commit a pinned copy alongside a paper.
- **Updating:** `git pull`, then re-run the same `install` command. Files removed from Proofreader are removed from your install too.
- **Uninstalling:** `python3 scripts/port.py uninstall <tool>` (with the same `--project`, if you used one).
- **Safety:** `install` never overwrites a file it did not put there. If a skill or agent of the same name already exists, it stops and names it. It records what it installed in `~/.proofreader/installs/`, which is what `uninstall` removes.

### Codex

Requires a Codex release with subagents (CLI 0.174 or later has them on by default).

- Installs skills into `~/.agents/skills/` (the slash commands become skills, since Codex has deprecated custom prompts) and the six agents into `~/.codex/agents/` as TOML (`$CODEX_HOME/agents/` if set).
- Run `$proofread papers/my-draft.pdf`, or pick the skill from `/skills`.
- **Use the installer, not `codex plugin` or `/import`.** Codex can read the Claude plugin manifest, but it does not load plugin agents and skips commands that use `$ARGUMENTS`, which includes all of Proofreader's.
- Project installs write `<dir>/.agents/skills/` and `<dir>/.codex/agents/`; Codex loads project agents only in trusted projects.
- **Tool limits are not enforced per agent.** The arbiter and statement reviewer inherit your sandbox and *could* edit files; their instructions tell them not to.
- **Sandbox:** a `workspace-write` sandbox with the report directory inside the workspace suffices for most runs. Fetching cited sources needs network access; otherwise use `fetch=no`.

### OpenCode

Requires OpenCode 2.4 or later (V2 configuration).

- Installs into `~/.config/opencode/` (or `$XDG_CONFIG_HOME/opencode/`): `skills/`, `agents/` (as `mode: subagent`, with each agent's tool list translated into a `permissions` list), and `commands/`.
- Project installs write `<dir>/.opencode/{skills,agents,commands}/`.
- Subagents run in the background and inherit the session's model.
- Check with `opencode debug agents`: Proofreader's six agents should show `mode: subagent`.
- See [Troubleshooting](Troubleshooting#opencode-subagents-keep-running-after-i-stop-a-run) for stopping a run.

### Antigravity

Works in the Antigravity App, IDE and CLI (`agy`) in releases with plugins and custom subagents (tested with `agy` 1.5.26).

```sh
python3 scripts/port.py install antigravity
agy plugin list    # proofreader should appear, enabled, with 10 skills and 6 agents
```

- Installs a native plugin into `~/.gemini/config/plugins/proofreader/`. Commands become skills (Antigravity plugins do not load commands); skills are invoked as slash commands, so usage is unchanged.
- Project installs go to `<dir>/.agents/plugins/proofreader/`. As of `agy` 1.5.26, `agy plugin list` shows only user-level plugins, so it will not show a project install.
- **Use the installer rather than `agy plugin import`**, whose generic tool mapping has not been validated.
- Antigravity loads only the first 24,000 bytes of a skill; the installer moves overflow from `audit-proof` into a `references/` file, so nothing is lost.
- The App sandboxes shell commands by default. Counterexample hunts and formalization need Python and your Lean or Rocq toolchain; allow commands for the session if they are blocked.

## Any other LLM tool

Every skill, agent and command is plain Markdown with YAML frontmatter. Paste the body of `skills/<name>/SKILL.md`, `agents/<name>.md` or `commands/<name>.md` into your tool as a prompt and append your inputs.

> [!IMPORTANT]
> The defender, arbiter and counterexample hunter rely on running in **separate, fresh contexts**. Without a subagent mechanism, open a separate conversation for `defend-finding` and another for `arbitrate-finding`, and run them in sequence. Running them inline in one chat works as a fallback but is structurally weaker; mark such reports `independence: degraded`.

## Next step

Run [`/proofreader-setup`](First-Time-Setup) (`$proofreader-setup` in Codex) in the directory where you will work on your paper.
