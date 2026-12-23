# MIT resume template in LaTeX

A one-page LaTeX resume in the layout of the sample resumes from MIT's career office. Section names sit in a column on the left, organisations are in bold capitals, and the page is set in Times. It suits students and new graduates, in engineering and science above all.

**This is not an official MIT template.** We wrote it from scratch and are not affiliated with the Massachusetts Institute of Technology. You don't need to be at MIT to use it.

| Engineering or science student | Software, new graduate |
|:---:|:---:|
| <a href="resume.pdf"><img src="preview.webp" alt="Resume in the MIT layout" width="380"></a> | <a href="software.pdf"><img src="software.webp" alt="Resume in the MIT layout, software version" width="380"></a> |
| Education, experience, leadership, skills, awards | Education, internships, projects, skills |
| [![Open in Overleaf](docs/open-in-overleaf.svg)](https://www.overleaf.com/docs?engine=pdflatex&snip_uri=https://raw.githubusercontent.com/The-Latex-Lab/mit-latex-resume-template/main/resume.tex) | [![Open in Overleaf](docs/open-in-overleaf.svg)](https://www.overleaf.com/docs?engine=pdflatex&snip_uri=https://raw.githubusercontent.com/The-Latex-Lab/mit-latex-resume-template/main/software.tex) |
| [resume.tex](resume.tex) · [PDF](resume.pdf) | [software.tex](software.tex) · [PDF](software.pdf) |

## Use it

- **On Overleaf:** the buttons above open a copy in your own Overleaf account.
- **On your computer:** with TeX Live, MiKTeX or MacTeX:

  ```bash
  git clone https://github.com/The-Latex-Lab/mit-latex-resume-template.git
  cd mit-latex-resume-template
  pdflatex resume.tex
  ```

- **Without LaTeX:** [fill in a form](https://thelatexlab.com/latex-resume/mit-latex-resume-template/) on our site and download the PDF. What you type stays in your browser.

## Change it

**Your name and contact details.** They are in the `center` block, just below `\begin{document}`. Each contact detail sits in its own `\mbox{...}`.

**Add a job.** Copy this into the Experience section, before its `\end{tllmitsec}`:

```latex
\item[{}]
\tllrow{\textbf{COMPANY}}{\textbf{CITY}}
\tllrow{\textbf{Your role}}{\textit{Jan 2025 -- Present}}
\begin{tllbullets}
  \item What you did, and the result
\end{tllbullets}
```

**Add a section.** Copy this in after any `\end{tllmitsec}`. The name goes in the left column.

```latex
\vspace{9pt}
\begin{tllmitsec}{\tllentrygap}
\item[{\tllmitnameflat{Projects}}]
\tllrow{\textbf{PROJECT NAME}}{\textit{2025}}
\begin{tllbullets}
  \item What it does, and who uses it
\end{tllbullets}
\end{tllmitsec}
```

**Change the left column.** Its width is `\setlength{\tllmitcol}{0.95in}`.

**Fit more, or less, on the page.** Change the margin in `\newgeometry{margin=0.5in}`, and the space between jobs in `\setlength{\tllentrygap}{6pt}`.

**A4 paper.** Replace both `letterpaper` options near the top with `a4paper`.

## Good to know

- Applicant tracking systems (ATS) read the text of your PDF. In this one, each section name comes first, then its entries line by line. There are no tables, text boxes or text drawn as pictures.
- One file and common packages only (`geometry`, `enumitem`, `hyperref`, `lmodern`), so there is no class file to install.
- Compile it with pdfLaTeX. A small install such as TinyTeX may not have the Times font (TeX Gyre Termes). Add it with `tlmgr install tex-gyre`.
- If your resume is longer than a page, it continues on the next one.
- John Doe and the details in the examples are placeholders.

## More templates

- [Harvard resume template](https://github.com/The-Latex-Lab/harvard-latex-resume-template), with centred headings
- [Software engineer resume template](https://github.com/The-Latex-Lab/software-engineer-latex-resume-template) and [data scientist resume template](https://github.com/The-Latex-Lab/data-scientist-latex-resume-template)
- [Academic CV template](https://github.com/The-Latex-Lab/academic-latex-cv-template), for PhD students, postdocs and faculty
- [LaTeX resume builder](https://github.com/The-Latex-Lab/latex-resume-builder): all our templates, with the code of the online editor

## Licence

MIT licence ([LICENSE](LICENSE)). Made by [TheLaTeXLab](https://thelatexlab.com/). The licence doesn't cover our name or logo, or MIT's name ([TRADEMARKS.md](TRADEMARKS.md)).

Found a problem? [Open an issue](https://github.com/The-Latex-Lab/mit-latex-resume-template/issues) with the smallest `.tex` file that shows it, and made-up details.
