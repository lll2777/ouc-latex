# OUC LaTeX Thesis Project

中国海洋大学硕士论文 LaTeX 模板排版项目。仓库包含原始模板、未排版样稿、中间提取结果、已排版并可编译的论文工作区，以及本项目沉淀出的 `ouc-latex` Codex skill。

## Directory

```text
.
├── AGENTS.md
├── README.md
├── templates/
│   └── OUC_Thesis_V2_2026/          # 原始 OUC 模板，只读参考
├── drafts/
│   └── sample1/
│       ├── source.docx              # 未排版 Word 样稿
│       ├── source.pdf               # 未排版 PDF 样稿
│       ├── extracted.md             # Pandoc 提取 Markdown
│       ├── pandoc.tex               # Pandoc 中间 LaTeX
│       └── media_source/            # Word 原始提取图片
├── projects/
│   └── sample1/
│       ├── OUC_Thesis_CN.tex        # 当前论文主文件
│       ├── Chapters/
│       ├── FrontBackMatter/
│       ├── Packages/
│       ├── Settings/
│       ├── Graphics/
│       ├── docx_media/              # 当前论文使用的样稿图片
│       └── output/
│           └── OUC_Thesis_CN.pdf    # 当前编译产物
└── skills/
    └── ouc-latex/                   # 本项目沉淀的 Codex skill
```

## Compile

本项目使用 XeLaTeX 编译中文论文。当前环境中 MiKTeX 安装在：

```powershell
D:\MiKTeX\miktex\bin\x64
```

从论文工作区编译，并将产物写入 `output/`：

```powershell
$env:Path='D:\MiKTeX\miktex\bin\x64;' + $env:Path
Set-Location 'D:\codex_project\latex模板\projects\sample1'
New-Item -ItemType Directory -Force output | Out-Null
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
```

运行 XeLaTeX 至少两次，以生成稳定的目录、图表清单、交叉引用和书签。编译后的 PDF 位于：

```text
projects/sample1/output/OUC_Thesis_CN.pdf
```

## Current Status

- 已按硕士论文修正页眉和研究成果标题。
- 已改为连续阅读模式，避免双面打印模板自动插入大量空白页。
- 已加入正文上标引用 `\upcite{}`，并与参考文献条目对应。
- 已将 Word 样稿中的 5 张图片排入正文。
- 当前 PDF 重新编译后为 42 页。

## Skill

`skills/ouc-latex/` 是本次工作沉淀出的 Codex skill，可用于之后继续处理中国海洋大学硕士论文模板排版任务。个人环境中的可用 skill 仍位于：

```text
C:\Users\l\.codex\skills\ouc-latex
```

仓库内副本用于版本管理和迁移；如后续修改 skill，建议同步更新个人 skill 目录和本仓库副本。

## Notes

原始模板保存在 `templates/` 下作为参考。后续论文内容编辑建议优先在 `projects/sample1/` 工作区进行。

如果修改章节、引用、目录或图表，请至少重新运行两次 XeLaTeX。
