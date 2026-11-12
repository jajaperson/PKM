---
date: 2026-08-27
mathLink: $g$-primitive element
tags:
  - public
---
[[Hopf theory MOC]]
# $g$-primitive element

Let $\mathcal{A}$ be a [[R-comonoid]]
and $g,h \in \opn{Gr} \mathcal{A}$ be a [[grouplike]]. An element $x \in \mathcal{A}$ is said to be $(g,h)$-<dfn>primitive</dfn> iff #m/def/hopf 
$$
\Delta x = g \otimes x + x \otimes h.
$$
The set of all $(g,h)$-primitive elements is denoted $\mathcal{P}_{g,h}(\mathcal{H})$.
In particular, a $(g,g)$-primitive element is called $g$-primitive.

## Properties

Let $x$ be $(g,h)$-primitive.

1. $\epsilon(x) = 0$. ^P1
2. $\sigma(x) = -g^{-1}xh^{-1}$. ^P2

> [!check]- Proof
> Applying [[Grouplike#^B2]],
> $$
> \begin{align*}
> 2 \epsilon(x) 
> = \epsilon(g)\epsilon(x) + \epsilon(x)\epsilon(h)
> = \sum_{(x)} \epsilon(x_{(1)}) \epsilon(x_{(2)}) = \epsilon(x)
> \end{align*}
> $$
> and hence $\epsilon(x) = 0$, proving [[#^P1]]. Note that this still holds true in characteristic 2.
> 
> Since
> $$
> \begin{align*}
> 0=\epsilon(x) &= \sum_{(x)} \sigma(x_{(1)})x_{(2)} = \sigma(g) x + \sigma(x)h = g^{-1}x + \sigma (x)h
> \end{align*}
> $$
> so $\sigma(x)h = -g^{-1}x$ and thus $\sigma(x) = -g^{-1}xh^{-1}$, proving [[#^P2]]. <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
