---
date: 2026-08-28
tags:
  - public
---
[[Hopf theory MOC]]
# Adjoint action

Let $\mathcal{H}$ be a [[Hopf algebra|Hopf $\mathcal{K}$-algebra]].
Then $\mathcal{H}$ can be regarded as an $\mathcal{H}$-[[Module over an R-monoid|module]], ocasionally denoted ${}^\mathrm{ad}\mathcal{H}$, under the <dfn>adjoint action</dfn> #m/def/hopf 
$$
\begin{align*}
x \triangleright y = \sum_{(x)} x_{(1)}\,y\,\sigma(x_{(2)}).
\end{align*}
$$
In terms of string diagrams,

![[adjoint-action-string.svg#invert|c]]

where the adjoint action is denoted in red.

> [!check]- Proof of $\mathcal{H}$-module
> Since $1 = \sigma(1)$ is grouplike, $1 \triangleright x = x$ for all $x \in \mathcal{H}$.
> For multiplicativity, note
> 
> ![[adjoint-action-proof-string.svg#invert|c]]
>
> as required. <span class="QED"/>

## Properties

1. $xy = \sum_{(x)}(x_{(1)} \triangleright y) x_{(2)}$. ^P1
2. $\mu : \mathcal{H}^\mathrm{ad} \otimes \mathcal{H}^\mathrm{ad} \to \mathcal{H}^\mathrm{ad}$ is an $\mathcal{H}$-morphism, i,e, $x \triangleright yz = \sum_{(a)}(x_{(1)} \triangleright y)(x_{(2)} \triangleright z)$ ^P2

> [!check]- Proof
> We have
> 
> ![[adjoint-action-1-string.svg#invert|c]]
> 
> proving [[#^P1]].
> 
> We have
> 
> ![[adjoint-action-mult-string.svg#invert|c]]
> 
> proving [[#^P2]].
> <span class="QED"/>

## Further results

- [[Centre of a Hopf algebra as H-invariants]]

#
---
#state/tidy | #lang/en | #SemBr
