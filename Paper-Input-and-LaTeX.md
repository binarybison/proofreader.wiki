# Paper Input and LaTeX

Proofreader accepts a PDF, a single `.tex` file, the main file of a multi-file LaTeX project, or pre-extracted text. `prepare-paper-context` normalizes any of these into `paper.md` (the full text) and `paper-context.md` (an index of results, notation and extraction records) once at the start, so later stages do not re-parse the paper.

## Prefer LaTeX source

LaTeX input preserves theorem-environment boundaries, math symbols and the `\label`/`\ref` structure exactly. PDF extraction is heuristic, and math is where it fails: a ceiling read as a floor, a dropped `+1`, `≤` read as `<`, or a flipped subscript can each turn a correct proof into an apparent error, or hide a real one.

## How PDF math is handled

For PDFs, Proofreader extracts text with `pymupdf4llm` and then looks for equations the extractor missed or mangled: equations embedded as images, or math with corrupted glyphs. It transcribes these from the **page image** and records each transcription with a `Human-check` line naming every ambiguous character and its risk, for example:

> **OCR — Eq. (10), page 7** *(parser: math-as-figure; transcribed from page image)*
> …
> **Human-check**: the two ceilings were rendered tightly and could be brackets or floors in the original — verify the rounding direction on page 7.

Figures that carry facts a proof relies on (schedule order, table values) are transcribed the same way. If a region is illegible even in the image, it is marked `OCR-failed` and any dependent result is capped at `uncertain`.

All OCR records appear in one section of `report.md`, so you can check them in a single place. **If a verdict rests on OCR'd math, check the record against the page before acting on it.**

In tools that cannot read a PDF page as an image (e.g. Codex), Proofreader renders the page to PNG with `skills/prepare-paper-context/scripts/render_page.py`.

## Annotating your LaTeX source

`annotate-latex` writes the findings into your `.tex` source next to the affected proof environments and labeled equations, so you can address them in your editor.

```text
> Annotate my LaTeX with the findings from proofreader-report/.
```

- **Comments only.** Every annotation line begins with `% PROOFREADER`, so the rendered PDF is unchanged and no packages are added. It never edits proof text, statements or the preamble, and never compiles.
- **Diff first.** It shows a unified diff and applies it only with your approval.
- It skips findings the arbiter judged `false_positive`.
- It writes `annotations-index.md` next to the paper, including a one-line command to strip every annotation:
  ```sh
  sed -i '/^% PROOFREADER/d' paper.tex
  ```
  (On macOS, use `sed -i ''`.)
