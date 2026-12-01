---
date: 2026-11-03
tags:
  - public
---
[[Category theory MOC]]
# Indexed inverse category

A (finitely) <dfn>indexed inverse category</dfn> is a [[displayed category]] $\cat L \liesover \op{\underline{\mathbb{N}}}$ with [[discrete category|discrete]] [[Fibre category|fibre categories]]. #m/def/cat 
The objects in a given fibre $\cat L_{n}$ are said to have <dfn>rank</dfn> $n$,
and the definition requires that morphisms in $\cat L$ are strictly rank-decreasing.
An indexed inverse category has <dfn>height</dfn> $p$ the fibre $\cat L(n)$ is empty for $n \leq p$.[^2025]

[^2025]: When one takes the [[Total category of a displayed category|total category]] the resulting notion is the inverse category of 2025\. [[Sources/@ahrensUnivalencePrinciple2025|The Univalence Principle]], definition 4.5.

> [!info] Notation
> Since $\op{\underline{\mathbb{N}}}$ is [[Posetal category|posetal]], we denote the set of morphisms between $A : \cat L_{n}$ and $B : \cat L_{m}$ for $m \leq n$ as $\cat L(A,B)$.

## Further terminology

The <dfn>fanout type</dfn> of $K : \cat L_{n}$ at $m < n$ is
$$
\begin{align*}
\opn{Fanout}_{m}(K) := \sum_{L:\cat L_{m}} \cat L(K,L)
\end{align*}
$$

## Properties

- The resulting [[Total category of a displayed category|total category]] is [[Gaunt category|gaunt]], and the projection $\int\cat L \to \op{\underline{\mathbb{N}}}$ reflects identities.

#
---
#state/develop | #lang/en | #SemBr
