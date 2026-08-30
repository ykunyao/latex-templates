# latex-templates

个人 LaTeX 模板与语法片段库。

- **新文档**：从 [skeleton/](skeleton/) 复制一份骨架作为起点。
- **写正文时**：从 [snippets/](snippets/) 找对应语法示例，把需要的段落连同标注的宏包一起拷走。

## 目录结构

```
latex-templates/
├── skeleton/                     # 文档骨架：整篇文档从这里开始
│   ├── article-zh.tex            # 中文文章（ctexart，XeLaTeX 编译）
│   ├── article-en.tex            # 英文文章（article，pdfLaTeX 编译）
│   └── slides-beamer.tex         # Beamer 幻灯片（16:9，中文）
└── snippets/                     # 语法片段：均可单独编译，对照 PDF 看效果
    ├── math.tex                  # 数学公式与环境
    ├── tables.tex                # 表格（三线表、合并单元格、自动列宽、跨页长表）
    ├── figures.tex               # 插图（并排、子图、文字环绕、TikZ）
    ├── algorithm-pseudocode.tex  # 算法伪代码
    ├── listings-code.tex         # 代码高亮
    ├── theorem-environments.tex  # 定理、引理、定义、证明
    └── references.bib            # BibTeX 条目示例
```

## 使用方式

- **skeleton/**：整份复制重命名后直接写内容。中文模板用 XeLaTeX 编译，英文模板用 pdfLaTeX。
- **snippets/**：每个文件都是一份**可独立编译的最小示例**。编译后对照源码与 PDF 查看效果；复制段落时注意把文件头部注释里标注的宏包一起复制到自己的导言区。
- **参考文献**：用 BibTeX 时把 `snippets/references.bib` 复制到文档同目录；骨架中默认使用手动 `thebibliography`（单遍编译即可），文件末尾注释了切换为 BibTeX 的方法。

## 编译

```bash
xelatex main.tex           # 中文文档
pdflatex main.tex          # 纯英文文档
latexmk -xelatex main.tex  # 含交叉引用/参考文献时建议 latexmk 自动多轮编译
```

示例图 `example-image` / `example-image-a` / `example-image-b` 由 TeX Live 的 `mwe` 宏包自带，仅作占位；正式使用时替换为自己的图片路径。

## 新增片段

在 `snippets/` 下新建 `xxx.tex`，保持「**可独立编译 + 中文注释说明**」的风格，头部用 `%` 注明所需宏包与编译方式即可。
