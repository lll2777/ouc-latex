# Project Notes

## Purpose

This workspace contains a Chinese master thesis LaTeX formatting project using the OUC thesis template and an unformatted sample thesis. The repository also includes the `ouc-latex` Codex skill created from this workflow.

## Important Paths

- Original template: `templates/OUC_Thesis_V2_2026/OUC_Thesis_V2_2026`
- Source draft package: `drafts/sample1`
- Working formatted thesis: `projects/sample1`
- Main LaTeX entry: `projects/sample1/OUC_Thesis_CN.tex`
- Output PDF: `projects/sample1/output/OUC_Thesis_CN.pdf`
- Project skill copy: `skills/ouc-latex`
- Personal installed skill: `C:\Users\l\.codex\skills\ouc-latex`
- Extracted Word media used by the thesis: `projects/sample1/docx_media/media`
- Intermediate extracted Markdown: `drafts/sample1/extracted.md`
- Intermediate Pandoc LaTeX: `drafts/sample1/pandoc.tex`

## Toolchain

MiKTeX was installed on drive D as requested:

```powershell
D:\MiKTeX\miktex\bin\x64
```

For this project, compile with XeLaTeX from the working thesis directory and place build output under `output/`:

```powershell
$env:Path='D:\MiKTeX\miktex\bin\x64;' + $env:Path
Set-Location 'D:\codex_project\latex模板\projects\sample1'
New-Item -ItemType Directory -Force output | Out-Null
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
```

Run XeLaTeX at least twice after structural changes so the table of contents, figure list, table list, and bookmarks settle.

## Encoding Notes

The original template files were GBK/ANSI encoded. The working copy in `projects/sample1` has been converted to UTF-8 and adjusted for XeLaTeX.

Keep edits in UTF-8. Do not edit the original template unless explicitly requested.

## Template Notes

- The template uses `\section` for thesis chapters.
- Use `\subsection` for sections and `\subsubsection` for subsections.
- Use `\captions{...}` for figure and table captions.
- Figures and tables are numbered by chapter, for example `5-1`.
- Appendix sections use `\appendixsection{...}`.
- `\kongbaiye` has been changed to plain `\clearpage` in both the original template and `projects/sample1`, so output is optimized for continuous electronic/single-sided reading instead of double-sided odd-page chapter starts.

## Known Compatibility Adjustments

In `projects/sample1/Packages/Packages_Default.tex`:

- The old pdfTeX-only `ccmap/cmap` behavior is disabled for XeLaTeX.
- The `pdftex` option was removed from `hyperref`.

In `projects/sample1/Settings/Settings_Custom.tex`:

- CJK font families are defined for `song`, `hei`, and `kai`.
- `\headheight` is set to reduce `fancyhdr` warnings.

## Current Output Status

The formatted PDF was successfully generated:

```text
D:\codex_project\latex模板\projects\sample1\output\OUC_Thesis_CN.pdf
```

Fresh verification showed:

- XeLaTeX exits successfully.
- PDF had 61 pages before continuous-reading blank-page removal.
- After changing `\kongbaiye` to continuous-reading mode, the formatted PDF recompiles to 42 pages.
- Key title, author, chapter, reference, and appendix text is extractable.
- PDF contains the Word sample image objects.

Some non-fatal LaTeX warnings remain, mostly from the template and local line-width/font substitutions.
