# Project Notes

## Purpose

This workspace contains an Ocean University of China master thesis LaTeX template maintenance project and the `ouc-latex` Codex skill created from the formatting workflow.

The GitHub repository should contain reusable template, tooling, workflow notes, and skills only. Student thesis drafts, extracted content, formatted thesis workspaces, generated PDFs, and assignment ZIP files must stay local and must not be uploaded.

## Important Paths

- Original template: `templates/OUC_Thesis_V2_2026/OUC_Thesis_V2_2026`
- Local source drafts: `drafts/<sample>` (ignored by git)
- Local formatted thesis workspaces: `projects/<sample>` (ignored by git)
- Project skill copy: `skills/ouc-latex`

## Toolchain

MiKTeX was installed on drive D as requested:

```powershell
D:\MiKTeX\miktex\bin\x64
```

Compile with XeLaTeX from a local working thesis directory and place build output under `output/`:

```powershell
$env:Path='D:\MiKTeX\miktex\bin\x64;' + $env:Path
Set-Location 'D:\codex_project\latex模板\projects\<sample>'
New-Item -ItemType Directory -Force output | Out-Null
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
```

Run XeLaTeX at least twice after structural changes so the table of contents, figure list, table list, and bookmarks settle. Run BibTeX between XeLaTeX passes when bibliography entries are managed through `.bib` files.

## Repository Privacy Rules

- Do not stage or commit `drafts/`, `projects/`, generated PDFs, generated ZIP files, or extracted student-paper media.
- If thesis content was accidentally tracked, remove it from the git index with `git rm --cached` while keeping the local files.
- Keep README/AGENTS examples generic. Do not include student names, student IDs, thesis titles, or long excerpts from drafts.

## Template Notes

- Template priority is the default rule: unless there is a clear special circumstance, a direct user request, a school-writing-spec conflict, or a compilation/compatibility problem, follow the original OUC thesis template's layout and commands first.
- The template uses `\section` for thesis chapters.
- Use `\subsection` for sections and `\subsubsection` for subsections.
- Use `\captions{...}` for figure and table captions.
- Figures and tables are numbered by chapter, for example `5-1`.
- Appendix sections use `\appendixsection{...}`.
- `\kongbaiye` has been changed to plain `\clearpage` in the template so output is optimized for continuous electronic/single-sided reading instead of double-sided odd-page chapter starts.
- If a table is squeezed, misaligned, or still looks like Markdown, rebuild it from the source DOCX table cells or table data with explicit column widths; do not trust extracted markdown tables as the final layout.

## Formatting Rules Remembered

- Treat the original thesis template as the highest-priority formatting authority when there is no conflict.
- Do not change the template's global font size, line spacing, or character spacing unless the user explicitly asks and the school specification requires it.
- Formula lead-in text should usually end with a colon, for example `如下：`.
- If a displayed formula completes the sentence, put a period at the end of the formula.
- If a displayed formula continues into the following explanation, put a comma at the end of the formula and start the following explanation with `\noindent` so it is not treated as a new indented paragraph.
- For mathematical notation, keep scalar variables italic lowercase when appropriate, use bold or vector notation for vectors, and preserve discipline-specific notation if the draft or specification clearly requires it.

## Known Compatibility Adjustments

In the template and working copies:

- Legacy GBK/ANSI text sources may need conversion to UTF-8 for stable XeLaTeX compilation.
- The old pdfTeX-only `ccmap/cmap` behavior is disabled for XeLaTeX.
- The `pdftex` option was removed from `hyperref`.
- CJK font families are defined for `song`, `hei`, and `kai`.
- `\headheight` is set to reduce `fancyhdr` warnings.
- Declaration signature/date lines use fixed-width blocks to avoid overflow.

## Current Verification Memory

- The original template compiles successfully with XeLaTeX after the compatibility updates.
- The original template's formula example now explicitly documents the punctuation rule for formulas that continue into following explanatory text.
- Table repair is a recurring risk: source DOCX tables must be checked directly when columns collapse, headers crowd together, or labels wrap awkwardly.
- Some non-fatal LaTeX warnings remain, mostly from the template's example content and font substitutions.
