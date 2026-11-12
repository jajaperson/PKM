---
date: 2026-09-01
tags:
  - public
---
[[Drinfel'd element]]
# Trace form on a Hopf algebra of trace type

$\mathcal{H}$ be a [[Hopf algebra|Hopf $\mathbb{K}$-algebra]], $u \in \mathcal{H}$ be a [[Drinfel'd element]], and $V$ be a finite-dimensional $\mathcal{H}$-[[A-module|module]] affording the representation $\pi : \mathcal{H} \to \End_{\mathbb{K}}V$.
Then the <dfn>$u$-trace form</dfn> on $\mathcal{H}$
$$
\begin{align*}
\langle x,y \rangle_{u,V} = \Tr_{V}(uxy) = \Tr\pi(uxy)
\end{align*}
$$
is an [[H-invariant bilinear form]].[^1992] #m/thm/hopf 

> [!check]- Proof
> Using [[Trace#^P2]] we have
> $$
> \begin{align*}
> \langle x \triangleright y,z \rangle 
> &= \sum_{(x)} \Tr_{V}(ux_{(1)}yx_{(2)}z)
> = \sum_{(x)} \Tr_{V}(\sigma^2(x_{(1)})uy\sigma(x_{(2)})z) \\
> &= \sum_{(x)} \Tr_{V}(uy \sigma(x_{(2)})z \sigma^2(x_{(1)}))
> = \langle y, \sigma(x) \triangleright z \rangle 
> \end{align*}
> $$
> as required. <span class="QED"/>

[^1992]: 1992\. [[Sources/@linksCasimirInvariantsHopf1992|Casimir invariants for Hopf algebras]], p. 97

## Properties

1. $\langle x,y \rangle = \langle y,\sigma^2(x) \rangle$. ^P1

> [!check]- Proof
> Applying [[Trace#^P2]]
> $$
> \begin{align*}
> \langle x,y \rangle  = \Tr_{V}(uxy) = \Tr_{V}(\sigma^2(x)uy) = \Tr_{V}(yu\sigma^2(x)) = \langle y,\sigma^2(x) \rangle 
> \end{align*}
> $$
> proving [[#^P1]]. <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
