# Count words
$ pdftotext modular_phd_thesis_lipschitz.pdf -|wc -w

# Notes regarding modular design

This thesis template is designed with a modular design method. 

# Chapter folder definition of main.tex
\newcommand{\chapterfolders}{
  Introduction,% <-- must be ended with a %
  LiteratureReview,% <-- must be ended with a %
  %ReviewPerturbationTheory,% <-- must be ended with a %
  SpectralPerturbationAnalysis,% <-- must be ended with a %
  %ReviewDynamicalSystem,% <-- must be ended with a %
  OptimizationInducedDynamics,% <-- must be ended with a %
  LipschitzSpectralBias,% <-- must be ended with a %
  GlobalRobustness,% <-- must be ended with a %
  Conclusions% <-- must be ended with a %
}%

# Chapter
Each chapter is organized in the following structure:
- main.tex -- the entry
- text.tex -- main text
- appendix.tex -- the appendix, if necessary
- references.bib -- biobolography
- plots/  for all pictures
- tikz/   for all tikz source code


# Bibliography search path
back_matter/bibliography.tex

# Search path for \graphics{} & \input{}
thesis_filesearchpath.tex