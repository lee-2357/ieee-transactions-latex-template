# IEEE Transactions LaTeX 模板

基于 Michael Shell 维护的 **IEEEtran 1.8b**。通用 IEEE Transactions 期刊稿件从 [`bare_jrnl.tex`](bare_jrnl.tex) 开始，默认使用 `\documentclass[journal]{IEEEtran}` 排成双栏。

## 关键文件

| 文件 | 用途 |
| --- | --- |
| [`bare_jrnl.tex`](bare_jrnl.tex) | 通用期刊主文件，含标题、作者、摘要、关键词、图表、附录与参考文献示例 |
| [`IEEEtran.cls`](IEEEtran.cls) | IEEEtran 文档类 |
| [`bibtex/IEEEtran.bst`](bibtex/IEEEtran.bst) | IEEE 数字编号参考文献的 BibTeX 样式 |
| [`IEEEtran_HOWTO.pdf`](IEEEtran_HOWTO.pdf) | 文档类选项、排版和投稿模式说明 |

期刊有专用模板时，从 IEEE Template Selector 按刊名选择。发行包也提供 Communications Society、Computer Society 和 Transactions on Magnetics 的期刊示例。

## 使用方法

安装带 `latexmk` 和 pdfLaTeX 的 TeX 发行版，在仓库根目录运行：

```sh
cp bare_jrnl.tex paper.tex
latexmk -pdf paper.tex
```

在 `paper.tex` 中替换示例内容。示例自带手写参考文献。使用 BibTeX 时，移除 `thebibliography` 环境，在同一目录创建 `references.bib`，并在原位置加入：

```latex
\bibliographystyle{bibtex/IEEEtran}
\bibliography{references}
```

再次运行 `latexmk -pdf paper.tex` 即可。也可以上传到 Overleaf，将 `paper.tex` 设为主文档，并选择 pdfLaTeX。

## 论文格式

- 保留模板的页面尺寸、栏宽、字体和字号设置。按目标期刊的作者指南确认审稿版式、匿名要求、页数和补充材料要求。
- 使用 `abstract` 和 `IEEEkeywords` 编写摘要与关键词。用 `\section` 和 `\subsection` 组织正文。
- 图注置于图下，表题置于表上。在正文中通过 `\label` 和 `\ref` 引用图表。
- 用 `\cite` 生成方括号编号引用，并用 `IEEEtran.bst` 按引用顺序排参考文献。

## 来源与许可

- [CTAN IEEEtran 发行页](https://ctan.org/pkg/ieeetran)
- [IEEE Author Center 期刊模板说明](https://journals.ieeeauthorcenter.ieee.org/create-your-ieee-journal-article/authoring-tools-and-templates/tools-for-ieee-authors/ieee-article-templates/)
- [IEEE Template Selector](https://template-selector.ieee.org/)

原始模板和 BibTeX 文件保留了上游版权与许可声明。各组件的许可请见[上游 README](README)、[BibTeX README](bibtex/README)及源文件头部。
