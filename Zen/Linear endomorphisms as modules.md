---
date: 2026-08-27
mathLink: Linear endomorphisms as $\mathbb{K}[x]$-modules
aliases:
  - corresponding $\mathbb{K}[x]$-module
tags:
  - public
---
[[Linear endomorphism]]
# Linear endomorphisms as $\mathbb{K}[x]$-modules

Let $V$ be a $\mathbb{K}$-[[vector space]].
Then there is an [[equivalence of categories|equivalence of groupoids]] between the [[Similarity transformation|groupoid of endomorphisms]] and the [[Core groupoid|core]] of [[Category of left modules|$\lMod{\mathbb{K}[x]}$]], the category of left modules over the [[polynomial ring]] $\mathbb{K}[x]$. #m/thm/linalg 
In particular, we have a functor $\cat{End}_{\mathbb{K}}(V) \to \lMod{\mathbb{K}[x]}$ that maps

1. $\alpha \in \End_{\mathbb{K}}(V)$ to the $\mathbb{K}[x]$-[[Module over an R-monoid|module]] $V_{\alpha}$ with underlying set $V$ and $x v = \alpha(v)$ for $v \in V_{\alpha}$;
2. $S : \alpha \sim \beta$ to the $\mathbb{K}[x]$-morphism with underlying $\mathbb{K}$-morphism $S : V \to V$.

> [!missing]- Proof
> #missing/proof
> Extends [[@romanAdvancedLinearAlgebra2008]] thm 7.2.

#
---
#state/tidy | #lang/en | #SemBr
