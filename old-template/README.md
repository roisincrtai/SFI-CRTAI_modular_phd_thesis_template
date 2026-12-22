# NUIG Thesis Template for LaTeX

This repository contains a Thesis template for LaTeX, intended for submission to the National University of Ireland, Galway (NUIG).

This template is based on the `arsclassica` LaTeX [package][arsclassica].

**Warning:** please note that this template **is not official**, however it has been used in the past for successful submissions.

The content in this template is purely and merely for illustrative purposes.
You should create your own chapters and sections according to your research work.

[arsclassica]: https://ctan.org/pkg/arsclassica

## Document Margins

This template uses **3cm** for **all** sides of the document margins.

The university [guidelines][] (*Format and Layout* section) suggest to use **4cm** for the **right-hand margin** for the purpose of binding.
However, the university is also moving forward to electronic versions of theses, where this extra margin is not relevant.

The final decision about the margins to be used is entirely up to you.

[guidelines]: http://www.nuigalway.ie/media/graduatestudies/files/university_guidelines_for_research_degree_programmes.pdf

## Build

Run the following commands inside `old-template/` with a full TeX Live or MacTeX installation and Ghostscript. The final document is `main.pdf`.

```sh
pdflatex -halt-on-error main.tex
bibtex main
makeindex main.nlo -s nomencl.ist -o main.nls
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
```

## Edit the thesis

Set the title, author and date in `main.tex`. Edit the supervisors in `front_matter/titlepage.tex` and the examiners in `front_matter/examiners.tex`. The title page uses the modular template's two logos in `logo/` and its 12 pt Times settings. The body retains the original 10 pt layout.

The front matter, chapters and references are local copies of the modular example. This folder can be compiled independently.

- Select and order chapters with `\include` in `main.tex`.
- Edit the chapter files in `main_matter/`. The literature review starts in `background.tex` and loads `related-work.tex`.
- Add BibTeX entries to `references.bib`. All chapters use the same database.
- Edit the list of symbols in `main_matter/nomenclatures.tex`.
- Store illustrations in `figures/` and use paths relative to `main.tex`.

## Recommended File Formats

It is **highly** recommended that you use vector format for figures and bitmap format for photos or screenshots.

The recommended format for vector graphics is `PDF` and for bitmaps is `PNG`.

These formats are the easiest to use and provide the highest quality for your thesis document.

## Contributors

* Hugo Hromic (@hughro) - current maintainer
* Erik Aumayr (@eaumayr) - original template initiator, title page
