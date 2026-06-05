# OUC LaTeX Thesis Template

中国海洋大学硕士论文 LaTeX 模板维护项目。仓库保存可复用模板、编译说明、格式化经验和 `ouc-latex` Codex skill；学生论文原稿、排版工作区和生成产物只保存在本地，不上传 GitHub。

## Directory

```text
.
├── AGENTS.md
├── README.md
├── templates/
│   └── OUC_Thesis_V2_2026/          # OUC 硕士论文模板
└── skills/
    └── ouc-latex/                   # 本项目沉淀的 Codex skill
```

本地使用时可以额外建立以下目录，但它们已被 `.gitignore` 忽略：

```text
drafts/<sample>/                     # 原始 DOCX/PDF、Pandoc 提取内容、图片
projects/<sample>/                   # 由模板复制出的论文排版工作区
projects/<sample>/output/            # 编译 PDF、提交 ZIP 等产物
```

## Compile

本项目推荐使用 XeLaTeX 编译中文论文。当前工作环境中 MiKTeX 安装在：

```powershell
D:\MiKTeX\miktex\bin\x64
```

从本地论文工作区编译，并将产物写入 `output/`：

```powershell
$env:Path='D:\MiKTeX\miktex\bin\x64;' + $env:Path
Set-Location 'D:\codex_project\latex模板\projects\<sample>'
New-Item -ItemType Directory -Force output | Out-Null
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
xelatex -interaction=nonstopmode -halt-on-error -output-directory=output OUC_Thesis_CN.tex
```

运行 XeLaTeX 至少两次，以生成稳定的目录、图表清单、交叉引用和书签。使用 `.bib` 参考文献时，在两轮 XeLaTeX 之间运行 BibTeX。

## Template Notes

- 默认以原始 OUC 论文模板为最高优先级。没有特殊情况、用户明确要求、学校规范冲突或编译兼容性问题时，排版应优先遵循原始模板的版式、命令和结构。
- 模板使用 `\section` 作为章，`\subsection` 作为节，`\subsubsection` 作为小节。
- 图表标题使用模板命令 `\captions{...}`。
- 附录条目使用 `\appendixsection{...}`。
- 模板已调整为连续电子阅读模式，避免双面打印逻辑插入大量空白页。
- 已做 XeLaTeX 兼容修复，包括 UTF-8、`hyperref`、旧 `ccmap/cmap` 等问题。
- 不建议修改模板全局字号、行距、字距，除非学校规范或用户明确要求。

## Formula Punctuation

公式标点按中文论文语义处理：

- 公式前引导句通常写作 `如下：`。
- 公式作为一句话结束时，公式末尾用句号。
- 公式后面继续接“式中……”或“该模型表明……”时，公式末尾用逗号。
- 后续解释如果不是新段落，使用 `\noindent`，避免自动空两格。

## Skill

`skills/ouc-latex/` 是本次工作沉淀出的 Codex skill，可用于之后继续处理中国海洋大学硕士论文模板排版任务。个人环境中的可用 skill 位于：

```text
C:\Users\l\.codex\skills\ouc-latex
```

如后续修改 skill，建议同步更新个人 skill 目录和本仓库副本。

## Privacy

不要提交以下内容：

- 论文原始 DOCX/PDF
- Pandoc 提取出的正文、图片和中间文件
- `projects/<sample>/` 下的论文正文工作区
- 编译生成的 PDF、ZIP、日志和临时文件
- 学生姓名、学号、论文题目或论文正文摘录
