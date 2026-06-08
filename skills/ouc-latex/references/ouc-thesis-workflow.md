# OUC Thesis Workflow Reference

## Workspace Recognition

Typical files in this repository layout:

- Original template folder: `templates/OUC_Thesis_V2_2026/OUC_Thesis_V2_2026`
- Draft source package: `drafts/sample1`
- Working copy: `projects/sample1`
- Main entry: `OUC_Thesis_CN.tex`
- Settings: `Settings/Settings_Default.tex`, `Settings/Settings_Custom.tex`
- Packages: `Packages/Packages_Default.tex`, `Packages/Packages_Custom.tex`
- Body: `Chapters/Chapters*.tex`
- Front/back matter: `FrontBackMatter/*.tex`
- Draft: `.docx` and/or `.pdf`

Use `rg --files` first. Avoid editing the original template until the user asks; use a working copy such as `projects/sample1`.

Template priority is the default rule. Unless there is a clear special circumstance, a direct user request, a school-writing-spec conflict, or a compilation/compatibility problem, follow the original OUC thesis template's layout, commands, and structure first.

When publishing the reusable repository, keep thesis work local. Do not stage `drafts/`, `projects/`, generated PDFs/ZIPs, extracted media, student names, student IDs, thesis titles, or long draft excerpts.

## Toolchain

Check:

```powershell
Get-Command xelatex,latexmk,pdflatex,bibtex,pandoc -ErrorAction SilentlyContinue
```

If MiKTeX is installed on D drive, prepend it for the session:

```powershell
$env:Path='D:\MiKTeX\miktex\bin\x64;' + $env:Path
```

Compile:

```powershell
Set-Location 'D:\path\to\projects\sample1'
New-Item -ItemType Directory -Force output | Out-Null
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
```

Run more times if log says labels/bookmarks changed.

## DOCX Extraction

Extract text and images:

```powershell
pandoc -f docx -t markdown --wrap=none --extract-media='drafts/sample1/media_source' -o drafts/sample1/extracted.md drafts/sample1/source.docx
```

Pandoc tables from loosely formatted Word drafts may be malformed. If a generated table looks squeezed, misaligned, or still resembles Markdown, rebuild it from the source DOCX table cells or table data in LaTeX with `booktabs`, `tabularx`, or `longtable`; do not trust the loose markdown table as the final layout.

## Legacy Encoding Conversion

Old OUC templates may be GBK/ANSI. Symptoms include:

- Chinese text appears garbled when reading files.
- `Package CJK Error: Invalid character code`.
- `ctexart` warns UTF-8 is default but source is not UTF-8.

Convert only the working copy unless explicitly asked to alter the original:

```powershell
@'
from pathlib import Path
root = Path(r'D:\path\to\projects\sample1')
for p in root.rglob('*'):
    if p.suffix.lower() in {'.tex', '.sty', '.bib'}:
        data = p.read_bytes()
        try:
            text = data.decode('utf-8')
        except UnicodeDecodeError:
            text = data.decode('gbk')
        p.write_text(text, encoding='utf-8', newline='\n')
'@ | python -
```

## XeLaTeX Compatibility Fixes

For the working copy:

- Disable old pdfTeX-only `ccmap` or `cmap` lines if they cause problems under XeLaTeX.
- Remove `pdftex` from `hyperref` options:

```tex
\usepackage[bookmarks=true,pdfstartview=FitH,
colorlinks=true,linkcolor=black,citecolor=black,unicode]{hyperref}
```

- In `Settings/Settings_Custom.tex`, define template font families if warnings say `song`, `hei`, or `kai` is unknown:

```tex
\setCJKfamilyfont{song}{SimSun}
\setCJKfamilyfont{hei}{SimHei}
\setCJKfamilyfont{kai}{KaiTi}
\setlength{\headheight}{16pt}
```

## Master Thesis Corrections

Search and replace residual doctoral wording:

```powershell
rg -n "博士|攻读.*学位|中国海洋大学.*学位论文" projects/sample1 -g "*.tex"
```

Expected replacements:

- `中国海洋大学博士学位论文` -> `中国海洋大学硕士学位论文`
- `攻读博士学位期间取得的研究成果` -> `攻读硕士学位期间取得的研究成果`
- `攻读博士学位` -> `攻读硕士学位`

## Continuous Reading / Blank Pages

Original templates may define `\kongbaiye` to insert blank pages for double-sided printing:

```tex
\newcommand{\kongbaiye}{
    \ifodd\value{page}
    \clearpage
    ~
    \thispagestyle{empty}
    \cleardoublepage
    \clearpage
    \else
    \clearpage
    \fi
}
```

For electronic/single-sided continuous reading, change it to:

```tex
\newcommand{\kongbaiye}{
    \clearpage
}
```

## References and Citations

For simple placeholder/reference-list workflows, use:

```tex
\begin{thebibliography}{99}
\bibitem{1} ...
\end{thebibliography}
```

Use `\upcite{1}` or `\upcite{1,2}` in正文. Verify:

```powershell
rg -n "\\(up)?cite\\{|\\bibitem\\{" projects/sample1 -g "*.tex"
Select-String -LiteralPath projects\sample1\output\OUC_Thesis_CN.log -Pattern "Citation .* undefined|undefined references"
```

## Formula Punctuation and Notation

Treat displayed formulas as part of the surrounding sentence:

- Lead into formulas with a colon when appropriate, for example `如下：`.
- End the displayed formula with a period if it completes the sentence.
- End the displayed formula with a comma if the following text continues the same sentence, such as `式中...` or `该模型表明...`.
- Use `\noindent` before continuing explanatory text when it should not begin a new indented paragraph.
- Preserve the template's global font size, line spacing, and character spacing unless the user explicitly asks or the school specification requires a change.
- Use italic lowercase variables for scalar quantities when appropriate, and bold/vector notation for vectors unless discipline-specific notation says otherwise.

## PDF Verification

When PyMuPDF is available:

```powershell
@'
from pathlib import Path
import fitz
pdf = Path(r'D:\path\to\OUC_Thesis_CN.pdf')
doc = fitz.open(pdf)
text = '\n'.join(page.get_text() for page in doc)
blank = []
images = 0
for i, page in enumerate(doc, start=1):
    imgs = page.get_images(full=True)
    images += len(imgs)
    if not page.get_text().strip() and not imgs and not page.get_drawings():
        blank.append(i)
print('PAGES:', doc.page_count)
print('BLANK_PAGES:', blank)
print('IMAGE_OBJECTS:', images)
for key in ['硕士学位论文', '参考文献', '附录']:
    print(key, key in text)
'@ | python -
```

Render representative pages when layout matters:

```python
pix = doc.load_page(page_no - 1).get_pixmap(matrix=fitz.Matrix(0.55, 0.55), alpha=False)
pix.save(f'preview_page_{page_no}.png')
```

## Common Failure Modes

- `ccmap.sty not found`: old package assumption; use XeLaTeX and disable `ccmap/cmap` in the working copy.
- `Invalid character code`: source encoding mismatch; convert GBK template copy to UTF-8.
- Many blank pages: `\kongbaiye` is using `\cleardoublepage`; change to `\clearpage` for continuous reading.
- Header says 博士: search settings and front/back matter for doctoral wording and replace with 硕士.
- References list exists but no citations: add `\upcite{...}` in body and recompile twice.
- Table headers crowd together or columns collapse: inspect the source DOCX table, not the extracted markdown, then rebuild the table with explicit column widths and verify the PDF page visually.
