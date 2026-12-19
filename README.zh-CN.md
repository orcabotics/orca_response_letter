# Response Letter 回复信模板

[English](README.md) · **简体中文** · [打开主文件](main.tex)

这份 LaTeX 模板用于逐条回复编辑和审稿人的意见。把意见放进粉框，直接用普通段落写回复。需要展示论文改动时，再用蓝框摘录正文。模板会自动编号、生成可点击的目录，并为每条意见添加 PDF 书签。

![粉框是审稿意见，普通段落是作者回复，蓝框是论文摘录，蓝字标出修改内容](docs/example.png)

## 快速开始

1. 打开 [main.tex](main.tex)，修改称呼、日期和落款。匿名评审时保持 `\author{}` 为空。
2. 把方括号中的填写提示换成实际内容。编辑有具体意见时保留 `\editor`。每位审稿人写一次 `\reviewer`。
3. 编译后打开 `main.pdf`，检查目录和书签能否跳转到相应的意见。

**Overleaf** · 上传项目 ZIP，选择 `main.tex` 作为主文件，使用 pdfLaTeX 编译。

**本地编译** · 使用包含 LaTeX 2021-06 或更新版本的 TeX 发行版。在 `main.tex` 所在目录运行下面的命令。

```sh
latexmk -pdf main.tex
```

**没有参考文献时，只需 [main.tex](main.tex) 和 [responsestyle.sty](responsestyle.sty) 两个文件。** 如果手动编译，连续运行两次 `pdflatex main.tex` 更新目录和链接，跳过 BibTeX。

## 写一条回复

下面的示例展示了如何给意见加标签、摘录修改后的正文，再在下一条回复中引用前面的意见。

```tex
\reviewer

\point[table-note]{Please explain what the dashes in the table mean.}

We added a note below the table to define the symbol.

\revision[Table note]{
  \rv{A dash indicates that the entry is not applicable.}
}

\point{Does the same convention apply throughout the manuscript?}

Yes. We checked the other tables and used the same wording as in
our response to Comment~\ref{table-note}.
```

| 想做什么 | 怎么写 |
| --- | --- |
| 开始给编辑的回复 | `\editor` |
| 切换审稿人 | `\reviewer` 自动递增，`\reviewer[3]` 直接跳到第 3 位 |
| 新增一条自动编号的粉框意见 | `\point{...}` |
| 引用另一条意见 | 用 `\point[key]{...}` 设置唯一标签。`\ref{key}` 显示编号，`\nameref{key}` 显示完整标题。 |
| 撰写回复 | 在意见下方直接写正文，可以分段、列举或插入公式。 |
| 用蓝框摘录论文 | `\revision[位置]{...}`。不需要标题时写 `\revision{...}`。 |
| 只标蓝改动的文字 | 在摘录中用 `\rv{...}` 包住改动部分 |
| 标记待办 | `\tbd{...}` 会显示红字，并在编译日志中给出警告。提交前移除这条命令。 |

每位审稿人的意见都从 1 开始编号。例如，`\reviewer[3]` 之后的前两条意见为 3.1 和 3.2。再写一次 `\reviewer`，下一条就是 4.1。标签可以用 `table-note` 这样便于辨认的名称。调整顺序后，重新编译即可更新引用。

如果没有修改论文，直接在回复中解释原因，省略蓝框即可。同一条回复涉及多处修改时，可以连续使用多个 `\revision`，分别标明位置。

### 长意见和多段摘录

`cmt` 和 `rev` 环境与简写命令使用相同的样式，都支持跨页。遇到多段文字或列表时，可以用下面的写法。

```tex
\begin{cmt}\label{clarity}
  Please clarify the following points.
  \begin{enumerate}
    \item Where is the term first defined?
    \item Is its use consistent throughout?
  \end{enumerate}
\end{cmt}

We moved the definition to the first occurrence and checked each later use.

\begin{rev}[Glossary]
  [Existing text.]

  \rv{[Revised definition.]}
\end{rev}
```

粘贴纯文本时，记得转义 LaTeX 特殊字符，例如 `\%`、`\&`、`\_` 和 `\#`。较大的表格和图片建议放在彩色框外。

## 调整结构与多人协作

- **简短回复** · 删除 `\responsecontents` 可一并去掉横线、目录和强制分页。不需要颜色说明时可删除 `\responsekey`。
- **详细目录** · 首页目录默认只列编辑和审稿人。PDF 书签可直接跳到每条意见。要让首页目录也列出各条意见，在 `\responsecontents` 前加 `\setcounter{tocdepth}{2}`。
- **另起一页** · 在对应的 `\reviewer` 前加 `\clearpage`。
- **多人分工** · 回复较长时，可在 `main.tex` 中统一安排顺序，每人单独维护一份回复。将示例的编辑和审稿人部分替换成下面几行，并新建相应的 `.tex` 文件。

```tex
\editor
\input{responses/editor}

\reviewer
\input{responses/reviewer-1}

\reviewer
\input{responses/reviewer-2}
```

每份子文件直接从 `\point{...}` 写起。导言区、`\editor`、`\reviewer` 和文献命令留在主文件，编译时始终选择 `main.tex`。

## VS Code 快捷输入

用 VS Code 打开包含[代码片段](.vscode/response-letter.code-snippets)的项目文件夹。在 LaTeX 文件里输入下表中的前缀，从补全列表中选中对应片段，再按 **Tab** 依次填写各项。

| 前缀 | 插入内容 |
| --- | --- |
| `rlp` | 意见和回复 |
| `rlfull` | 意见、回复、修改位置和标蓝的摘录 |
| `rlrev` | 修改位置和标蓝的摘录 |
| `rlnew` | 可折叠的新审稿人分区，包含第一条意见和回复 |

使用 LaTeX Workshop 时，保留首行 `% !LW recipe=latexmk`，让 `latexmk` 按需调用 BibTeX。通过 `% region` 标记可以分别折叠首页、编辑和各位审稿人的回复。

## 可选参考文献

1. 在 `main.tex` 同一目录中新建 `references.bib`，写入 BibTeX 条目。
2. 正文中用 `\cite{key}` 引用，将 `key` 换成实际的文献键。
3. 保留 `main.tex` 末尾的 `\responsebibliography{references}`，运行 `latexmk -pdf main.tex`。

默认使用标准的 `unsrt` 样式，按引用顺序编号。如果期刊提供了 `.bst` 文件，将它放入项目目录，在方括号中填写不带扩展名的文件名。例如，使用 `Science.bst` 时写成 `\responsebibliography[Science]{references}`。

模板会检查本次编译中是否使用了 `\cite`、`\citen` 或 `\nocite`。删掉最后一处引用后，重新编译就会移除文献列表。有引用时如需手动编译，依次运行一次 pdfLaTeX、一次 BibTeX（`bibtex main`）和两次 pdfLaTeX。

## 提交前检查

- 替换所有方括号内的填写提示和示例位置。搜索 `\tbd`，检查编译警告。
- 对照审稿原文确认每条意见都有回复。按最终修订稿核对页码与行号。
- 交叉引用显示 `??` 时，检查标签是否遗漏或重名，再重新编译。如果没有引用却出现 BibTeX 报错，请将固定运行 BibTeX 的编译方案切换为 `latexmk`。
- 匿名评审时检查姓名、致谢、文件名和 PDF 属性。请勿将真实审稿意见或未发表的稿件提交到公开仓库。忽略规则会排除编译产物，`main.tex` 或 `references.bib` 中的真实内容仍可能被误提交。

## 许可

模板采用 [MIT 许可证](LICENSE)。
