---
date: 2026-08-28
mathLink: $\mathcal{H}$-invariant bilinear form
tags:
  - public
---
[[H-invariant]]
# $\mathcal{H}$-invariant bilinear form

Let $\mathcal{H}$ be a [[Hopf algebra|Hopf $\mathcal{K}$-algebra]] and $V$ be an $\mathcal{H}$-[[Module over an R-monoid|module]].
A [[bilinear form]] $b : V \otimes V \to \mathcal{K}$ is called <dfn>$\mathcal{H}$-invariant</dfn> under the following equivalent conditions #m/def/hopf

1. $\sum_{(x)} b(x_{(1)} v, x_{(2)}w) = \epsilon(x)\,b(v,w)$; ^B1
2. $b(xv,w) = b(v,\sigma(x)w)$. ^B2


> [!check]- Proof
> To see that [[#^B1]] implies [[#^B2]], note
> 
> ![[invariant-bilinear-form-1-string.svg#invert|c]]
> 
> That [[#^B2]] implies [[#^B1]] is obvious. <span class="QED"/>

In particular, an invariant bilinear form $\langle ?,? \rangle : \mathcal{H} \otimes \mathcal{H} \to \mathcal{K}$ _on_ $\mathcal{H}$ is an $\mathcal{H}$-invariant form under the [[adjoint action]], in which case [[#^B2]] says
$$
\begin{align*}
\langle x \triangleright y , z \rangle =
\sum_{(x)} \langle x_{(1)}\,y \, \sigma(x_{(2)}) , z \rangle
= \sum_{(x)} \langle y, \sigma(x_{(2)}) \,z \, \sigma^2(x_{(1)}) \rangle 
= \langle y, \sigma(x) \triangleright z \rangle 
\end{align*}
$$
## Terminology

If $\mathcal{H}$ is [[Autonomous Hopf monoid|autonomous]], this is equivalent to saying $b$ is an [[H-invariant]] of [[Dual H-module|$(V \otimes V)^*$]], i.e. under the action $(x b)(v,w) = \sum_{(x)} b(\sigma(x_{(2)})v , \sigma(x_{(1)})w)$.

> [!check]- Proof
> If $b$ is an $\mathcal{H}$-invariant of $(V \otimes V)^*$, then
> $$
> \begin{align*}
> \sum_{(x)} b(x_{(1)}, x_{(2)}) = (\sigma^{-1}(x)b)(v,w) = \epsilon(\sigma^{-1}(x)) \, b(v,w) = \epsilon(x) \, b(v,w)
> \end{align*}
> $$
> so [[#^B1]] holds.
> Conversely if [[#^B1]] holds, then
> $$
> \begin{align*}
> \sum_{(x)}b(\sigma(x_{(2)})v , \sigma(x_{(1)})w) = \epsilon(\sigma(x)) \, b(v,w) = \epsilon(x)\,b(v,w)
> \end{align*}
> $$
> so $b$ is an $\mathcal{H}$-invariant of $(V \otimes V)^*$. <span class="QED"/>


## Properties

1. An $\mathcal{H}$-invariant bilinear form $b : V \otimes V \to \mathcal{K}$ induces an $\mathcal{H}$-morphism $b^\flat : V \to V^*$ by currying. 

#
---
#state/tidy | #lang/en | #SemBr
