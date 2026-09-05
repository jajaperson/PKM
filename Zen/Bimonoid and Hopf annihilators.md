---
date: 2026-05-11
aliases:
  - Hopf faithful
  - bimonoid faithful
  - Hopf annihilator
  - bimonoid annihilator
  - Hopf image
  - bimonoid
tags:
  - public
---
[[Hopf theory MOC]]
# Bimonoid and Hopf annihilators

Suppose $\mathcal{H}$ is a [[R-bimonoid]] and $V$ is a left $\mathcal{H}$-[[Module over an R-monoid|module]].
The <dfn>bimonoid annihilator</dfn> $\lAnn{\mathcal{H}}^\circ(V)$ is the largest [[biïdeal]] contained in the [[Annihilator ideal|annihilator]] $\lAnn{\mathcal{H}}(V)$,
and we call $V$ <dfn>bimonoid faithful</dfn> iff $\lAnn{\mathcal{H}}^\circ(V)=0$.
When $\mathcal{H}$ is a [[Hopf algebra]] we define <dfn>Hopf annihilator</dfn> and <dfn>Hopf faithful</dfn> similarly.[^1]


> [!warning]
> In many typical cases, [[Hopf ideal#Theorem|a biïdeal is automatically a Hopf ideal]], and thus the distinction between these notion collapses.

## Over a field

In case $\mathcal{H}$ is a [[K-bimonoid]], we have
$$
\begin{align*}
\lAnn{\mathcal{H}}^\circ(V) = \bigcap_{i \in \mathbb{N}} \lAnn{\mathcal{H}}(V^{\otimes n}).
\end{align*}
$$

> [!check]- Proof
> Let $I$ denote the right hand side.
> To show that $\lAnn{\mathcal{H}}^\circ(V) = I$
> we must show that $I$ is a [[biïdeal]],
> and that any biïdeal contained in $\lAnn{\mathcal{H}}(V)$ is also contained in $I$.
> 
> First we show the former.
> As the intersection of ideals, $I$ itself is an ideal.
> Since $I \subseteq \lAnn{\mathcal{H}}(V^{\otimes 0}) = \ker (\epsilon)$, we have $\epsilon(I) = 0$.
> To see that $\Delta(I) \subseteq I \otimes \mathcal{H} + \mathcal{H} \otimes I$,
> note that for all $x \in I$ and $n \in \mathbb N$, 
> we have $0 = x \triangleright V^{\otimes 2n} = \sum_{(x)} (x_{(1)} \triangleright V^{\otimes n} ) \otimes (x_{(2)} \triangleright V^{\otimes n})$ and thus $x \in \lAnn{\mathcal{h}}(V^{\otimes n}) \otimes \mathcal{H} + \mathcal{H} \otimes \lAnn{\mathcal{H}}(V^{\otimes n})$.[^2]
> Therefore $I$ is a coïdeal, and hence a biïdeal.
> 
> To show that any biïdeal $J$ contained in $\lAnn{\mathcal{H}}(V)$ is also contained in $I$,
> we prove that any such $J$ annihilates $V^{\otimes n}$ for all $n \in \mathbb N$.
> The $n=1$ case is given, the $n = 0$ case follows from $\epsilon(J) = 0$.
> All other cases follow inductively by [[Annihilating coïdeal]]. <span class="QED"/>

#
---
#state/develop | #lang/en | #SemBr

[^1]: [[@banicaHopfImagesInner2010|Banica and Bichon]] call the Hopf case _inner faithful_.

[^2]: This is where we use the fact $\mathbb{K}$ is a field.
