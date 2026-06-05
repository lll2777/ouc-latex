# Project Notes

## Purpose

This workspace contains a Chinese master thesis LaTeX formatting project using the OUC thesis template and an unformatted sample thesis.

## Important Paths

- Original template: `OUC_Thesis_V2_2026/OUC_Thesis_V2_2026`
- Working formatted thesis: `thesis_formatted`
- Main LaTeX entry: `thesis_formatted/OUC_Thesis_CN.tex`
- Output PDF: `thesis_formatted/OUC_Thesis_CN.pdf`
- Extracted Word media: `thesis_formatted/docx_media/media`
- Intermediate extracted Markdown: `sample_extracted.md`
- Intermediate Pandoc LaTeX: `sample_pandoc.tex`

## Toolchain

MiKTeX was installed on drive D as requested:

```powershell
D:\MiKTeX\miktex\bin\x64
```

For this project, compile with XeLaTeX from the working thesis directory:

```powershell
$env:Path='D:\MiKTeX\miktex\bin\x64;' + $env:Path
Set-Location 'D:\codex_project\latex模板\thesis_formatted'
xelatex -interaction=nonstopmode -halt-on-error OUC_Thesis_CN.tex
xelatex -interaction=nonstopmode -halt-on-error OUC_Thesis_CN.tex
```

Run XeLaTeX at least twice after structural changes so the table of contents, figure list, table list, and bookmarks settle.

## Encoding Notes

The original template files were GBK/ANSI encoded. The working copy in `thesis_formatted` has been converted to UTF-8 and adjusted for XeLaTeX.

Keep edits in UTF-8. Do not edit the original template unless explicitly requested.

## Template Notes

- The template uses `\section` for thesis chapters.
- Use `\subsection` for sections and `\subsubsection` for subsections.
- Use `\captions{...}` for figure and table captions.
- Figures and tables are numbered by chapter, for example `5-1`.
- Appendix sections use `\appendixsection{...}`.
- `\kongbaiye` has been changed to plain `\clearpage` in both the original template and `thesis_formatted`, so output is optimized for continuous electronic/single-sided reading instead of double-sided odd-page chapter starts.

## Known Compatibility Adjustments

In `thesis_formatted/Packages/Packages_Default.tex`:

- The old pdfTeX-only `ccmap/cmap` behavior is disabled for XeLaTeX.
- The `pdftex` option was removed from `hyperref`.

In `thesis_formatted/Settings/Settings_Custom.tex`:

- CJK font families are defined for `song`, `hei`, and `kai`.
- `\headheight` is set to reduce `fancyhdr` warnings.

## Current Output Status

The formatted PDF was successfully generated:

```text
D:\codex_project\latex模板\thesis_formatted\OUC_Thesis_CN.pdf
```

Fresh verification originally showed:

- XeLaTeX exits successfully.
- PDF had 61 pages before continuous-reading blank-page removal.
- Key title, author, chapter, reference, and appendix text is extractable.
- PDF contains 5 image objects from the Word sample.

After changing `\kongbaiye` to continuous-reading mode, the formatted PDF recompiles to 42 pages.

Some non-fatal LaTeX warnings remain, mostly from the template and local line-width/font substitutions.
