---
name: ouc-latex
description: Use when formatting, repairing, or compiling Ocean University of China (OUC) master thesis LaTeX templates, especially when converting unformatted DOCX/PDF drafts into properly typeset Chinese thesis PDFs with XeLaTeX.
---

# OUC LaTeX

## Overview

Use this skill to turn an unformatted Chinese master thesis draft into an OUC-template LaTeX project and compiled PDF. The original OUC thesis template has the highest formatting priority by default: unless there is a clear special circumstance, a direct user request, a school-writing-spec conflict, or a compilation/compatibility problem, follow the original template's layout, commands, and structure first. The job is to make the draft read like the original template, not to invent a new layout. Prioritize a working UTF-8 XeLaTeX copy, preserve the original template unless the user explicitly asks to modify it, and verify the PDF rather than trusting compilation alone.

## Core Workflow

1. Inventory the workspace with `rg --files`; identify the original template, the unformatted draft, images, and any existing formatted work copy.
2. Check the toolchain: `xelatex`, `latexmk`, `pdflatex`, `bibtex`, and `pandoc`. If TeX is missing and the user wants D-drive installs, install MiKTeX/TeX tools on `D:\`.
3. Extract DOCX content and media with Pandoc when needed. In the organized repository layout, keep source drafts under `drafts/<sample>/`:

```powershell
pandoc -f docx -t markdown --wrap=none --extract-media='drafts/sample1/media_source' -o drafts/sample1/extracted.md drafts/sample1/source.docx
```

4. Create a working copy of the template for formatting, for example `projects/sample1`. Convert text sources in the working copy from GBK/ANSI to UTF-8 when the template is old or Chinese text compiles as invalid characters.
5. Prefer XeLaTeX for Chinese thesis output. Remove pdfTeX-only assumptions in the working copy, especially old `ccmap/cmap` usage and `hyperref[pdftex]`.
6. Map thesis structure into template files: cover metadata, abstract, contents, `Chapters/Chapters*.tex`, references, appendix, research results, acknowledgements, and vita.
7. Use template conventions:
   - `\section` = thesis chapter.
   - `\subsection` = section.
   - `\subsubsection` = subsection.
   - `\captions{...}` for figures/tables.
   - `\upcite{...}` for superscript references.
   - `\appendixsection{...}` for appendix entries.
   - If a table looks squeezed, malformed, or still resembles Markdown, rebuild it from the source DOCX table or table data in LaTeX; do not trust Pandoc's loose table text as the final layout.
8. Compile at least twice with XeLaTeX, then verify page count, key text, images, references, and lack of fatal log errors.

## Required Checks

- Confirm the thesis is marked as a master thesis, not a doctoral thesis, in title pages, headers, and research-result headings.
- If the user wants continuous electronic reading, redefine `\kongbaiye` as plain `\clearpage`; the original template often inserts blank pages for double-sided printing.
- Ensure every `\upcite{key}` has a matching `\bibitem{key}` or `.bib` entry, and every reference intended for use is cited.
- Verify table headers remain readable, cells do not collapse, captions stay above tables, and table labels follow the template's chapter-based numbering.
- Inspect the PDF with PyMuPDF or a similar tool when available: page count, key extracted text, blank pages, and image object count.

## Formatting Rules

- Treat the original OUC thesis template as the highest-priority formatting authority when there is no conflict.
- Preserve the OUC template's global font size, line spacing, and character spacing unless the user explicitly asks for a change or the school specification requires it.
- Formula lead-in text usually ends with a colon, for example `如下：`.
- If a displayed formula completes the sentence, put a period at the end of the formula.
- If a displayed formula continues into the following explanation, put a comma at the end of the formula and start the following explanation with `\noindent` so it is not treated as a new indented paragraph.
- Use italic lowercase variables for scalar quantities when appropriate, and bold or vector notation for vectors. Preserve discipline-specific notation when the draft or school specification clearly requires it.

## Repository Privacy

- Do not upload student thesis content unless the user explicitly requests it.
- Keep `drafts/`, `projects/`, generated PDFs, generated ZIP files, and extracted media local-only when publishing the reusable template/skill repository.
- Keep public README and project notes generic: avoid student names, student IDs, thesis titles, and long draft excerpts.

## Detailed Reference

Read `references/ouc-thesis-workflow.md` when doing implementation, debugging LaTeX failures, converting legacy encodings, or needing exact PowerShell/Python snippets.
