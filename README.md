# Response Letter

**English** · [简体中文](README.zh-CN.md) · [Start editing](main.tex)

A LaTeX template for point-by-point replies to an editor and reviewers. Paste each comment, write your reply as ordinary text, and quote the revised manuscript only where it helps. The template numbers comments, builds a linked contents page and adds a PDF bookmark for every comment.

![A reviewer comment in pink, the author's reply in plain text and a manuscript excerpt with changes in blue](docs/example.png)

## Quick start

1. Open [main.tex](main.tex). Edit the greeting, date and sign-off. Leave `\author{}` empty for anonymous review.
2. Replace the bracketed prompts with your own text. Keep `\editor` if the editor left comments. Add one `\reviewer` for each reviewer.
3. Compile and open `main.pdf`. Check that the contents and bookmarks take you to the right comments.

**Overleaf** · Upload the project ZIP, select `main.tex` as the main document and compile with pdfLaTeX.

**Local build** · Use a recent TeX distribution with LaTeX 2021-06 or newer. Run this command in the folder containing `main.tex`.

```sh
latexmk -pdf main.tex
```

**Without references, only [main.tex](main.tex) and [responsestyle.sty](responsestyle.sty) are needed.** If you build manually, run `pdflatex main.tex` twice to populate the contents and links. Skip BibTeX.

## Write a response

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

| What you want to do | What to write |
| --- | --- |
| Start the editor's section | `\editor` |
| Start the next reviewer | `\reviewer` or `\reviewer[3]` to jump to Reviewer 3 |
| Add a numbered pink comment | `\point{...}` |
| Refer back to a comment | Give it a unique label with `\point[key]{...}`. Use `\ref{key}` for its number or `\nameref{key}` for its full heading. |
| Write your reply | Start a normal paragraph after the comment. Lists, equations and multiple paragraphs work here. |
| Quote the manuscript | `\revision[Location]{...}` or `\revision{...}` for an untitled blue box |
| Highlight only the words that changed | `\rv{...}` inside an excerpt |
| Mark work in progress | `\tbd{...}` prints red text and a warning in the compile log. Remove the command before submission. |

Each reviewer starts a new sequence. For example, the first two comments after `\reviewer[3]` are 3.1 and 3.2. The next `\reviewer` starts at 4.1. Use a descriptive label such as `table-note` so that references stay correct when you reorder comments.

If you made no change, explain the decision in your reply and omit the excerpt. To quote more than one passage, add another `\revision` with its own location.

### Long comments and excerpts

The `cmt` and `rev` environments use the same breakable boxes as the short commands. They are convenient for lists and multi-paragraph passages.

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

When pasting plain text, escape LaTeX special characters such as `\%`, `\&`, `\_` and `\#`. Keep long tables and figures outside the colored boxes.

## Organize a longer letter

- **Short letter** · Remove `\responsecontents` to omit the rule, contents and forced page break. Remove `\responsekey` if the color key is unnecessary.
- **Detailed navigation** · The printed contents list only recipients. PDF bookmarks include individual comments. To print those too, add `\setcounter{tocdepth}{2}` before `\responsecontents`.
- **Page breaks** · Put `\clearpage` before a particular `\reviewer` to start that section on a new page.
- **Coauthors** · For a longer letter, keep the order in `main.tex` and put each person's comments, replies and excerpts in a separate file. Replace the sample response sections with the following block and create the corresponding files.

```tex
\editor
\input{responses/editor}

\reviewer
\input{responses/reviewer-1}

\reviewer
\input{responses/reviewer-2}
```

Begin each included file with `\point{...}`. Keep the preamble, recipient commands and bibliography in `main.tex`. Compile `main.tex`.

## VS Code shortcuts

Open the folder containing [the snippets](.vscode/response-letter.code-snippets) as a workspace. In a LaTeX file, type a prefix, select the snippet from completions and press **Tab** to move between fields.

| Prefix | Inserts |
| --- | --- |
| `rlp` | Comment and reply |
| `rlfull` | Comment, reply, location and highlighted excerpt |
| `rlrev` | Location and highlighted excerpt |
| `rlnew` | A foldable reviewer section with the first comment and reply |

With LaTeX Workshop, retain `% !LW recipe=latexmk` on the first line to let `latexmk` run BibTeX only when needed. The `% region` markers fold the cover letter, editor and reviewer sections independently.

## Optional references

1. Create `references.bib` beside `main.tex` and add your BibTeX records.
2. Cite a record with `\cite{key}`, replacing `key` with its actual citation key.
3. Keep `\responsebibliography{references}` near the end of `main.tex` and run `latexmk -pdf main.tex`.

The standard `unsrt` style numbers references in order of citation. To use a journal style, put its `.bst` file in the project and pass the filename without the extension, for example `\responsebibliography[Science]{references}` for `Science.bst`.

The template checks for `\cite`, `\citen` and `\nocite` in the current run. Removing the last citation also removes the reference list on the next build. With citations, a manual build runs pdfLaTeX, BibTeX (`bibtex main`), then pdfLaTeX twice.

## Before submitting

- Replace all bracketed prompts and sample locations. Search for `\tbd` and check the log for warnings.
- Verify every reply against the original comments. Check page and line numbers against the final revised manuscript.
- If a reference shows `??`, check for a missing or duplicate label and rebuild. If BibTeX reports no citations, switch from a fixed BibTeX recipe to `latexmk`.
- Check names, acknowledgments, filenames and PDF properties for anonymous review. Keep real reviews and unpublished drafts out of public repositories. The ignore rules exclude build artifacts. You can still accidentally commit real content in `main.tex` or `references.bib`.

## License

The template is distributed under the [MIT License](LICENSE).
