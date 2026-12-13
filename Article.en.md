# A Joint-State Potential Proof for Locating Domination on Hexagonal Strips

## Abstract

We develop an alternative computer-assisted proof approach for the known optimal locating-dominating densities $1/3+1/[3k(k+c)]$ of infinite hexagonal strips, where $k=3n+r$, $n\ge4$, and $c=4$ for $r=1$ or $c=2$ for $r=2$. Typed defect sources, cyclic arc covers, a joint finite-state graph, and integer potentials yield the sharp global lower estimate; collars extend it to arbitrary infinite codes. We also give a separate facial tiling attaining the second bound. The numerical results are credited to Tsujimura. The finite certificates are reproducible using the accompanying integer data and Python code. A kernel-verified formalization is not claimed.

## Main results

### 1. Optimal locating-domination densities of infinite hexagonal strips

For integers $n\ge4$ and $k=3n+r$ with $r\in\{1,2\}$, the minimum attainable graph-ball limsup density of a locating-dominating set is

$$
\rho_k=\begin{cases}
\frac13+\frac{1}{3k(k+4)},&r=1,\\
\frac13+\frac{1}{3k(k+2)},&r=2.
\end{cases}
$$

The result applies to arbitrary locating-dominating sets, including nonperiodic sets, and does not assume that a density limit exists. Both bounds are attained. The exact numerical values and previously established matching constructions are credited to [Yasuhito Tsujimura (7 December 2026)](https://doi.org/10.5281/zenodo.24927841). The contribution is an alternative lower-bound proof and a separate facial tiling attaining the second bound.

[Theorem 1 in the article](Article.en.pdf#page=1).

#### Proof and attainment

On an even period $P$ with $m$ selected vertices, the nonnegative defect sum satisfies $Q=6m-2kP$. Typed ancestor cones propagate zero-charge and one-unit language conditions (Lemma 2). The joint central graph and integer potentials bound the central event cost; cyclic arc covers charge exterior sources without double counting. Two balanced cuts give $P\le (k+c)Q/2$, with $c=4$ or $2$ according to the residue. Substitution yields the stated lower bounds. All-selected collars extend the periodic estimate to uniform long-interval bounds and hence arbitrary infinite configurations in the graph-ball model.

[Defect identity](Article.en.pdf#page=2) · [Typed source propagation](Article.en.pdf#page=3) · [Joint central graph and potentials](Article.en.pdf#page=4) · [Arc costs](Article.en.pdf#page=5) · [Balanced cuts and infinite configurations](Article.en.pdf#page=6) · [Attainment and reproducibility](Article.en.pdf#page=7) · [Local finite checks](Article.en.pdf#page=8) · [Facial tiling for residue two](Article.en.pdf#page=9).

The finite checks require the companion computational archive. The proof does not claim a new numerical optimum, a stronger local window inequality, a result for the smaller widths or residue zero, or kernel-level formalization.

## Scope

The brick-wall strip $H_k$ has vertices $(x,y)\in\mathbb Z\times\{0,\ldots,k-1\}$, horizontal edges to $(x\pm1,y)$ and a vertical edge to $(x,y+(-1)^{x+y})$ when that vertex lies in the strip. A locating-dominating set has nonempty, pairwise distinct open-neighborhood signatures for all unselected vertices. Its density is the graph-ball $\limsup$ of the selected fraction. The minimum over all such sets is $\rho_k$.

The article and the companion integer witnesses contain the full argument and necessary computational material.

## Keywords

locating domination, locating-dominating sets, hexagonal strips, hexagonal lattices, domination in graphs, graph theory, infinite graphs, optimal density, finite-state methods, integer potentials, defect counting, computer-assisted proofs.

MSC2020: 05C69, 05C85.
