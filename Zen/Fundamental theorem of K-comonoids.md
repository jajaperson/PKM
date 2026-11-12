---
date: 2026-09-28
mathLink: Fundamental theorem of $\mathbb{K}$-comonoids
tags:
  - public
---
[[Hopf theory MOC]]
# Fundamental theorem of $\mathbb{K}$-comonoids

Let $\mathcal{C}$ be a [[R-comonoid|$\mathbb{K}$-comonoid]]. Then[^1993] #m/thm/hopf 

1. Given any [[C-comodule]] $V$ and finite subset $S \sube V$, there exists a [[Finite-dimensional vector space|finite-dimensional]] [[C-subcomodule]] $U \leq V$ such that $S \sube U$. ^C1
2. Given any finite subset $S \sube \mathcal{C}$, there exists a finite-dimensional [[R-subcomonoid|$\mathbb{K}$-subcomonoid]] $\mathcal{D} \leq \mathcal{C}$ such that $S \sube \mathcal{D}$. ^C2

> [!check]- Proof
> We prove [[#^C1]].
> Since the sum of $\mathcal{C}$-subcomodules is a $\mathcal{C}$-subcomodule,
> it suffices to prove the case where $S = \{ v \}$ is a singleton.
> Let $\gamma : V \to V \otimes \mathcal{C}$ be the coäction, and let
> $$
> \begin{align*}
> \gamma(v) = \sum_{i = 1}^n w_{i} \otimes c_{i}
> \end{align*}
> $$
> for some linearly independent $c_{1}, \dots, c_{n}$.
> Furthermore, let
> $$
> \begin{align*}
> \Delta c_{i} = \sum_{j,k=1}^{m} \alpha_{ijk}c_{j} \otimes c_{k}
> \end{align*}
> $$
> for $i = 1, \dots, n$ and $c_{1}, \dots, c_{n}, \dots, c_{m}$ linearly independent.
> Then
> $$
> \begin{align*}
> \sum_{i=1}^n \gamma(w_{i}) \otimes c_{i} = \sum_{(v)} v_{(0)} \otimes v_{(1)} \otimes v_{(2)} = \sum_{i=1}^n \sum_{j,k=1}^m w_{i} \otimes \alpha_{ijk}c_{j} \otimes c_{k}
> \end{align*}
> $$
> wherefore
> $$
> \begin{align*}
> \gamma(w_{k}) = \sum_{i=1}^n \sum_{j=1}^m w_{i} \otimes \alpha_{ijk} c_{j}
> \end{align*}
> $$
> for $k=1,\dots,n$.
> Thus $\{ v,w_{1}, \dots, w_{n} \}$ span a $\mathcal{C}$-subcomodule,
> which is necessarily finite dimensional and contains $v$, proving [[#^C1]].
> 
> To prove [[#^C2]], we again consider the case $S = \{ v \}$ since the sum of $\mathcal{K}$-submonoids is a $\mathcal{K}$-submonoid.,
> Applying [[#^C1]] to the regular comodule $V = \mathcal{C}$ gives a finite-dimensional subspace $U \leq_{\mathbb{K}} \mathcal{C}$ with $\Delta U \sube U \otimes \mathcal{C}$.
> Let $\{ v_{1}, \dots, v_{n} \}$ be a $\mathbb{K}$-basis for $V$ and suppose
> $$
> \begin{align*}
> \Delta v_{j} = \sum_{i=1}^n v_{i} \otimes c_{ij}.
> \end{align*}
> $$
> Then by comultiplicativity,
> $$
> \begin{align*}
> \Delta c_{ij} = \sum_{k=1}^n c_{ik} \otimes c_{kj}
> \end{align*}
> $$
> Thus
> $$
> \begin{align*}
> \bigcup_{i=1}^n \{ v_{i}, c_{i1}, \dots, c_{i n} \}
> \end{align*}
> $$
> spans a $\mathbb{K}$-submonoid, which is necessarily finite dimensional constructed to contain $v$, proving [[#^C2]]. <span class="QED"/>

[^1993]: 1993\. [[Sources/@montgomeryHopfAlgebrasTheir1993|Hopf algebras and their actions on rings]], §5.1, theorem 5.1.1, p. 56


## Corollaries

- Every [[Cosimple R-comonoid|simple $\mathbb{K}$-comonoid]] is finite-dimensional
- Every [[Simple C-comodule]] is finite-dimensional

#
---
#state/tidy | #lang/en | #SemBr
