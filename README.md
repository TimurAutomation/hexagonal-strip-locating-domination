# A Joint-State Potential Proof for Locating Domination on Hexagonal Strips

Timur Bakhodirkhodzhaev ([ORCID](https://orcid.org/0009-0009-0068-8582)).

[Read the article (PDF)](reading-edition/Article.en.pdf) · [LaTeX source](reading-edition/Article.en.tex) · [Archived version DOI](https://doi.org/10.5281/zenodo.25166098)

Editorial reading copy: the mathematical text, references and evidence are unchanged; the DOI identifies the original archived files.

Version 1.0.1. Editorial revision of the [first published version (1.0.0)](https://doi.org/10.5281/zenodo.25118745). DOI: [10.5281/zenodo.25166098](https://doi.org/10.5281/zenodo.25166098).

This manuscript develops an alternative computer-assisted lower-bound proof for the known optimal locating-dominating densities of infinite hexagonal strips of widths k=3n+r, n>=4, r=1,2. A separate explicit facial tiling attains the second bound. The numerical results and the cited attaining constructions are credited to [Yasuhito Tsujimura (7 December 2026)](https://doi.org/10.5281/zenodo.24927841).

## Main result

[Theorem 1](Article.en.pdf#page=1): for integer n ≥ 4, the exact minimum locating-domination densities are 1/3 + 1/[3k(k+4)] when k = 3n+1 and 1/3 + 1/[3k(k+2)] when k = 3n+2. Both cases are attained. See the [lower-bound argument](Article.en.pdf#page=2) and the [attainment argument](Article.en.pdf#page=7), including the [separate facial tiling](Article.en.pdf#page=9) for the second family.

## Files
- [Article reader](Article.en.md).
- [Article (PDF)](Article.en.pdf) and [LaTeX source](Article.en.tex).
- [Computational evidence (ZIP)](https://github.com/TimurAutomation/hexagonal-strip-locating-domination/releases/download/v1.0.1/Computational-Evidence.zip) (companion release asset, exact identity in [PROOF-ASSET.json](PROOF-ASSET.json)): numerical witnesses, Python standard-library checkers, and checksums. Extract and follow the enclosed README; do not use Python -O.
- [Citation](CITATION.cff) and [software metadata](codemeta.json).
- [Rights and attribution](LICENSING.md) and [code license](LICENSE-code.txt).

The companion programs check the local physical implications, language transfer, and all 643,977 joint potential inequalities. The analytical argument extends the lower bounds to nonperiodic configurations.

This work was carried out with substantial assistance from GPT-6.2.

The manuscript is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original computational code and witness data are licensed under Apache-2.0, to the extent rights are held; third-party materials retain their own terms.

Prior results: [Tsujimura, December 2026](https://doi.org/10.5281/zenodo.24927841); [Tsujimura, November 2026](https://doi.org/10.5281/zenodo.24136393); [Gomes and Wakabayashi](https://arxiv.org/abs/2608.01574).
