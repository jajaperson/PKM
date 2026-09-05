---
date: 2026-09-04
tags:
  - public
aliases:
  - Lagrange polynomial
---
[[Ring theory MOC]]
# Lagrange interpolation

Let $S = \{ x_{i} \}_{i=1}^n \sube \mathbb{K}$ be a finite indexed set.
The <dfn>Lagrange polynomials</dfn>
$$
\begin{align*}
L_{i}(x) = \prod_{\substack{1 \leq j \leq n \\ j \neq i}} \frac{x-x_{j}}{x_{i} - x_{j}}
\end{align*}
$$
and have the the property that
$$
\begin{align*}
L_{i}(x_{j}) = \delta_{ij}
\end{align*}
$$
for $1 \leq i,j \leq n$.

> [!check]- Proof
> On the one hand
> $$
> \begin{align*}
> L_{i}(x_{i}) = \prod_{\substack{1 \leq j \leq n \\ j \neq i}} \frac{x_{i} - x_{j}}{x_{i} - x_{j}} = 1.
> \end{align*}
> $$
> On the other hand, if $k \neq i$ then
> $$
> \begin{align*}
> \frac{x_{k}- x_{j}}{x_{i}- x_{j}} = 0
> \end{align*}
> $$
> for $k = j \neq i$, so $L_{i}(x_{k}) = 0$. <span class="QED"/>

More generally, we can define a polynomial evaluating $x_{i} \mapsto y_{i}$ for $y_{i} \in \mathbb{K}$ by
$$
\begin{align*}
f(x) = \sum_{i=1}^ny_{i}L_{i}(x).
\end{align*}
$$

## Properties

1. $\sum_{i=1}^n L_{i}(x) = 1$. ^P1

> [!check]- Proof of 1
> First note that each $L_{i}(x)$ has order $n - 1$, and therefore so does $f(x) := \sum_{i=1}^n L_{i}(x)$.
> Since $f(x_{i}) - 1 = 0$ for $n$ distinct $i$, it follows from [[Degree of a polynomial#^P1]] that $f(x) - 1= 0$, 
> wherefore $f(x) = 1.$ <span class="QED"/>

## Corollaries

1. If $\mathbb{K}$ is a [[Galois field]] then evaluation gives a surjection $\mathbb{K}[x] \twoheadrightarrow \mathbb{K}^\mathbb{K}$.
2. If $V$ is a [[finite-dimensional vector space]] and $A \in \End_{\mathbb{K}}(V)$ is [[Diagonalization|diagonalizable]] with eigenvalues $\lambda_{i}$, then $L_{i}(A)$ gives a [[projection operator]] onto the [[Eigenvectors, eigenvalues, and eigenspaces|eigenspace]] $\mathrm{E}_{\lambda_{i}}$.

#
---
#state/tidy | #lang/en | #SemBr
