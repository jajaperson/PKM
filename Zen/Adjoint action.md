---
date: 2026-08-28
tags:
  - public
---
[[Hopf theory MOC]]
# Adjoint action

Let $\mathcal{H}$ be a [[Hopf algebra|Hopf $\mathcal{K}$-algebra]].
Then $\mathcal{H}$ can be regarded as a left $\mathcal{H}$-[[A-module|module]], ocasionally denoted ${}^\mathrm{ad}\mathcal{H}$, under the left <dfn>adjoint action</dfn> #m/def/hopf 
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

One can similarly define the right adjoint action
$$
\begin{align*}
y \triangleleft x = \sum_{(x)} \sigma(x_{(1)})\,y \, x_{(2)}.
\end{align*}
$$
where the resulting right $\mathcal{H}$-module is denoted $\mathcal{H}^\mathrm{ad}$.
A [[Hopf subalgebra]] which is a [[subbimodule]] of ${}^\mathrm{ad}\mathcal{H}^\mathrm{ad}$ is called a [[Normal Hopf subalgebra]].



## Properties

1. $xy = \sum_{(x)}(x_{(1)} \triangleright y) x_{(2)}$. ^P1
2. $\mu : {}^\mathrm{ad}\mathcal{H} \otimes {}^\mathrm{ad}\mathcal{H}^\mathrm{ad} \to {}^\mathrm{ad}\mathcal{H}$ is an $\mathcal{H}$-morphism, i.e, $x \triangleright yz = \sum_{(a)}(x_{(1)} \triangleright y)(x_{(2)} \triangleright z)$ ^P2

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
