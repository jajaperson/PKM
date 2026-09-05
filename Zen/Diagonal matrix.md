---
date: 2026-08-24
tags:
  - public
---
[[Types of square matrix]]
# Diagonal matrix

Let $R$ be a [[ring]] and $n \in \mathbb{Z}^+$. 
A <dfn>diagonal matrix</dfn> $D \in \opn M_{n}(R)$ is a matrix with no off-diagonal coëfficients. #m/def/linalg 
$$
\begin{align*}
D = \begin{bmatrix}
1 & 0 & 0 & 0 & 0 \\
0 & 2 & 0 & 0 & 0 \\
0 & 0 & -1 & 0 & 0 \\
0 & 0 & 0 & -3 & 0 \\
0 & 0 & 0 & 0 & 3
\end{bmatrix}
\end{align*}
$$
The diagonal subalgebra $\opn D_{n}(R) \leq \opn M_{n}(R)$ is the subalgebra containing all such matrices.

## Properties

1. Let $D \in \opn D_{n}(R)$. Then $D$ and scalar matrices $R I_{n}$ generate the whole of $\opn D_{n}(R)$ as a [[rng]] if<sub>f</sub> the diagonal coëfficients of $D$ are pairwise distinct. ^P1

> [!check]- Proof
> It suffices to show that we can generate $\{ E_{ii} \}_{i=1}^n$, where
> $$
> \begin{align*}
> (E_{ij})_{k\ell} = [i = k \land j = \ell]
> \end{align*}
> $$
> Let $\lambda_{i} = D_{ii}$.
> Then for each $i$ we have
> $$
> \begin{align*}
> E_{i i} = \prod_{i\neq j} \frac{D - \lambda_{j}}{\lambda_{i} - \lambda_{j}},
> \end{align*}
> $$
> as required. <span class="QED"/>



#
---
#state/develop | #lang/en | #SemBr
