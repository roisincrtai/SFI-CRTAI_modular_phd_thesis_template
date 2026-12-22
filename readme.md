# SFI-CRTAI PhD thesis templates

Both versions start with **Introduction** and **Literature Review** and use the same chapter folders, front matter and bibliography.

| Version | Main file | Chapter loading | Preview |
| --- | --- | --- | --- |
| Modular | [modular/thesis_main.tex](modular/thesis_main.tex) | `\subfile` from the `subfiles` package | [PDF](output/main.pdf) |
| Monograph | [monograph/thesis_main.tex](monograph/thesis_main.tex) | Standard LaTeX `\input` | [PDF](output/monograph.pdf) |

## Edit the template

Choose one folder. Set the title, author and date in `thesis_main.tex` and the supervisors in `front_matter/title_page.tex`. The PDF author is in `thesis_packages.tex`. Check the declaration, publication records and authorship statement for further name placeholders.

The `\chapterfolders` list in `thesis_main.tex` controls chapter order. Each folder under `main_matter/chapters/` contains a chapter entry point (`main.tex`), its text (`text.tex`) and its references (`references.bib`). Some chapters also include `appendix.tex`.

## Build

Run these commands from the repository root with a full TeX Live or MacTeX installation and Ghostscript. For the monograph, change the first line to `cd monograph` and the last destination to `../output/monograph.pdf`.

```sh
cd modular
pdflatex -halt-on-error -jobname=main thesis_main.tex
bibtex main
makeindex main.nlo -s nomencl.ist -o main.nls
pdflatex -halt-on-error -jobname=main thesis_main.tex
pdflatex -halt-on-error -jobname=main thesis_main.tex
pdflatex -halt-on-error -jobname=main thesis_main.tex
mkdir -p ../output
cp main.pdf ../output/main.pdf
```

The example text cites seven works with no matching BibTeX entry and refers to a chapter labelled `chapter:interpreting_global_robustness` that is absent from the source archive. These references appear as question marks in the previews.
