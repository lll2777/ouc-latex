# Project Memory

- First principle: use the original OUC LaTeX template as the formatting authority. The goal is to turn irregular drafts into documents that match the template, not to invent a parallel layout.
- Keep student drafts, formatted workspaces, generated PDFs, ZIP files, extracted media, names, IDs, and paper text local-only.
- Table repair note: Pandoc/Markdown extraction can break DOCX tables, causing crowded headers, collapsed columns, or Markdown-like residue. When this happens, inspect the source DOCX table cells or source data directly, rebuild the LaTeX table with explicit column widths and template-compatible three-line styling, then visually verify the rendered PDF.
- Figure/table captions should use the template caption mechanism, with table captions above tables and figure captions below figures. Cross references should use LaTeX labels/refs so rendered numbers follow chapter-based template numbering.
- Formula punctuation remains part of sentence grammar: use a period when the displayed formula ends the sentence, a comma when the following explanation continues it, and `\noindent` for continuation text that is not a new paragraph.
- The `ouc-latex` skill is now maintained only inside this project at `skills/ouc-latex`; the personal global install was intentionally removed.
