# OUC LaTeX Thesis Project

中国海洋大学硕士论文 LaTeX 模板排版项目。项目包含原始 OUC 模板、未排版样稿、Word 内容提取结果，以及已经按模板整理并成功编译的论文工作副本。

## 目录结构

- `OUC_Thesis_V2_2026/`：原始 OUC LaTeX 模板。
- `thesis_formatted/`：已排版的硕士论文工作副本。
- `thesis_formatted/OUC_Thesis_CN.tex`：当前论文主入口文件。
- `thesis_formatted/OUC_Thesis_CN.pdf`：当前已编译 PDF。
- `thesis_formatted/Chapters/`：正文各章。
- `thesis_formatted/FrontBackMatter/`：封面、摘要、目录、参考文献、附录、致谢等。
- `thesis_formatted/docx_media/`：从 Word 样稿提取的图片。
- `sample_extracted.md`：从 Word 样稿提取的 Markdown 中间文件。
- `sample_pandoc.tex`：Pandoc 转换得到的 LaTeX 中间文件。

## 编译环境

本项目使用 XeLaTeX 编译中文论文。当前环境中 MiKTeX 安装在：

```powershell
D:\MiKTeX\miktex\bin\x64
```

编译前将 MiKTeX 加入当前 PowerShell 会话路径：

```powershell
$env:Path='D:\MiKTeX\miktex\bin\x64;' + $env:Path
```

## 编译命令

进入工作副本目录：

```powershell
cd 'D:\codex_project\latex模板\thesis_formatted'
```

运行 XeLaTeX 两次，以生成稳定的目录、图表清单、交叉引用和书签：

```powershell
xelatex -interaction=nonstopmode -halt-on-error OUC_Thesis_CN.tex
xelatex -interaction=nonstopmode -halt-on-error OUC_Thesis_CN.tex
```

编译完成后 PDF 位于：

```text
thesis_formatted/OUC_Thesis_CN.pdf
```

## 当前排版状态

- 已按硕士论文修正页眉和研究成果标题。
- 已改为连续阅读模式，避免双面打印模板自动插入大量空白页。
- 已加入正文上标引用 `\upcite{}`，并与参考文献条目对应。
- 已将 Word 样稿中的 5 张图片排入正文。
- 当前 PDF 编译结果为 42 页。

## 注意事项

原始模板存在旧编码和旧宏包兼容问题。建议后续编辑优先在 `thesis_formatted/` 工作副本中进行。

如果修改章节、引用、目录或图表，请至少重新运行两次 XeLaTeX。
