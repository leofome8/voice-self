# Self-supervised speech representations capture perceived vocal age beyond chronological age

Code, manuscript and results for the paper submitted to the *Journal of Voice*.

Authors: Leonardo A. Forero Mendoza (corresponding author, Department of Electrical Engineering, Universidade do Estado do Rio de Janeiro), Edson Cataldo, Marco Aurélio C. Pacheco and Luiz Alberto Santos da Silva.

## Contents

| Folder | What it holds |
|---|---|
| `manuscript/` | LaTeX source (`manuscript.tex`, elsarticle class), compiled PDF and figures (Figs. 1 to 4, S1, S2) |
| `code/` | Notebooks for feature extraction (WavLM Base+, layer 6), the age classifier, the perceptual analyses, the mediation analyses and the pathology comparisons |
| `results/` | Trained age classifier and individual age-related scores for JESS, SVD and the Italian Parkinson's corpus |

## Method in brief

Utterances are embedded with WavLM Base+ (layer 6, mean pooled), reduced to 20 principal components and passed to a logistic regression (C = 0.1) trained to separate young (18 to 25 years) from older (60 to 81 years) speakers. The log odds of the older class is the age-related score. Scores are standardized as described in the Methods section of the manuscript, and evaluated against perceived age (JESS), voice pathology (SVD) and Parkinson's disease (Italian corpus, NeuroVoz v1.0.0, PC-GITA).

## Data

The original recordings are not redistributed here. They are available from their distributors under their own terms:

- JESS: see the reference in the manuscript
- Saarbruecken Voice Database: https://stimmdb.coli.uni-saarland.de/
- Italian Parkinson's Voice and Speech corpus: see the reference in the manuscript
- NeuroVoz v1.0.0: https://doi.org/10.5281/zenodo.10777657
- PC-GITA: available on request from the authors (Orozco-Arroyave et al., LREC 2014)

Individual data from NeuroVoz and PC-GITA are not included, in accordance with their data use agreements. Speaker identifiers from the Italian corpus were replaced by hashed codes.

## Compiling the manuscript

```
cd manuscript
pdflatex manuscript.tex
pdflatex manuscript.tex
```

The elsarticle class is in TeX Live's `texlive-publishers` package.
