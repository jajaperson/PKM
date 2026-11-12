---
date: 2026-11-03
tags:
  - public
---
[[Category theory MOC]]
# Inverse category

An <dfn>inverse category</dfn> $\cat S$ is a [[gaunt category]] equipped with a [[functor]] $\mathrm{rk} : \cat S \to \op{\underline{\mathbb{N}}}$ reflecting identity. #m/def/cat 
Unpacking this, each object $x \in \cat S_{0}$ is assigned a <dfn>rank</dfn> $\opn{rk}x \in \mathbb{N}$
such that every non-identity morphism strictly decreases rank.
The <dfn>height</dfn> $p$ of an inverse category $\cat S$ is the smallest $p$ such that $\opn{rk}x < p$ for all $x \in \cat S_{0}$.[^2025]

[^2025]: 2025\. [[Sources/@ahrensUnivalencePrinciple2025|The Univalence Principle]], definition 4.5.

> [!remark]
> It may be productive to view $\cat S$ as a [[displayed category]] over $\op{\underline{\mathbb{N}}}$.
> 

#
---
#state/develop | #lang/en | #SemBr
