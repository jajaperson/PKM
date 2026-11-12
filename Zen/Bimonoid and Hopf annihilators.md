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
mathLink-blocks:
  intersection: intersection formula
---
[[Hopf theory MOC]]
# Bimonoid and Hopf annihilators

Suppose $\mathcal{H}$ is a [[R-bimonoid]] and $V$ is a left $\mathcal{H}$-[[A-module|module]].
The <dfn>bimonoid annihilator</dfn> $\lAnn{\mathcal{H}}^\circ(V)$ is the largest [[biïdeal]] contained in the [[Annihilator ideal|annihilator]] $\lAnn{\mathcal{H}}(V)$,
and we call $V$ <dfn>bimonoid faithful</dfn> iff $\lAnn{\mathcal{H}}^\circ(V)=0$.
When $\mathcal{H}$ is a [[Hopf algebra]] we define <dfn>Hopf annihilator</dfn> and <dfn>Hopf faithful</dfn> similarly.[^1]


> [!warning]
> In many typical cases, [[Hopf ideal#Theorem|a biïdeal is automatically a Hopf ideal]], and thus the distinction between these notion collapses.

## Over a field

In case $\mathcal{H}$ is a [[R-bimonoid]], we have

$$
\begin{align*}
\lAnn{\mathcal{H}}^\circ(V) = \bigcap_{n \in \mathbb{N}} \lAnn{\mathcal{H}}(V^{\otimes n}).
\end{align*}
$$
^intersection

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

## Hopf image

One can also consider the <dfn>Hopf image</dfn> $\mathcal{H}_{V} := \mathcal{H} / \lAnn{\mathcal{H}}^\circ (V)$.
Together with its projection $\pi : \mathcal{H} \twoheadrightarrow \mathcal{H}_{V}$ and its induced action on $V$,
it is characterized by the following universal property:
If $\mathcal{H}'$ is a quotient Hopf algebra of $\mathcal{H}$ with projection $\phi : \mathcal{H} \twoheadrightarrow \mathcal{H}'$
such that $\phi(x)v = xv$ for any $x \in \mathcal{H}$ and $v \in V$, 
we have a Hopf algebra morphism $\pi_{\phi} : \mathcal{H}' \twoheadrightarrow \mathcal{H}_{V}$ such that $\pi = \pi_{\phi}\phi$.

![[hopf-image.svg#invert|c|https://q.uiver.app/#q=WzAsNCxbMCwyLCJcXG1hdGhjYWx7SH0nIl0sWzAsMCwiXFxtYXRoY2Fse0h9Il0sWzIsMCwiXFxtYXRoY2Fse0h9X1YiXSxbMiwyLCJcXEVuZF9cXG1hdGhiYntLfShWKSJdLFsxLDIsIlxccGkiLDAseyJzdHlsZSI6eyJoZWFkIjp7Im5hbWUiOiJlcGkifX19XSxbMiwzXSxbMSwwLCJcXHBoaSIsMix7InN0eWxlIjp7ImhlYWQiOnsibmFtZSI6ImVwaSJ9fX1dLFswLDNdLFswLDIsIiIsMSx7InN0eWxlIjp7ImJvZHkiOnsibmFtZSI6ImRhc2hlZCJ9fX1dXQ==&macro_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjajaperson%2FPKM%2Frefs%2Fheads%2Fmain%2Fpreamble.sty]]


> [!check]- Proof
> Let $\mathcal{H'}$
> Then $\ker \phi$ is a Hopf ideal annihilating $V$, so $\ker \phi \sube \lAnn{\mathcal{H}}^\circ(V)$.
> Therefore there exists a unique Hopf algebra morphism $\pi_{\phi} : \mathcal{H}' \to \mathcal{H}_{V}$ with the required property <span class="QED"/>

## See also

- [[Hopf annihilator of a pointed Hopf algebra]]

#
---
#state/tidy  | #lang/en | #SemBr

[^1]: [[@banicaHopfImagesInner2010|Banica and Bichon]] call the Hopf case _inner faithful_.

[^2]: This is where we use the fact $\mathbb{K}$ is a field.
