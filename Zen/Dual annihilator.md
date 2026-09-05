---
date: 2026-05-12
tags:
  - public
---
[[Module theory MOC]]
# Dual annihilator submodule

Let $V$ be a (left) $R$-[[module]] and $V^*$ be its [[Dual module]].
Given a subset $S \sube V$, the <dfn>annihilator</dfn> of $S$ in $V^*$ is the set of all linear functionals which annihilate $S$, #m/def/module i.e.
$$
\begin{align*}
\lAnn{V^*}(S) := \{ f \in V^* :\mid: \langle f , S \rangle = 0 \}.
\end{align*}
$$
Clearly this is an $R$-[[submodule]] of $V^*$.
For the remainder of this Zettel (and elsewhere) the annihilator of $S$ is denoted $S^\perp$,
and this concept does in a sense generalize the [[orthogonal complement]].

## Properties

The following hold when $R = \mathbb{K}$ is a [[field]]:

1. For $W \leq_{\mathbb{K}} V$, we have $\langle W^\perp, x \rangle = 0$ iff $x \in W$. ^F1
2. For $X \leq_{\mathbb{K}} V$ and $Y \leq_{\mathbb{K}} W$, we have $(X \otimes Y)^\perp \cong X^\perp \otimes W^* + V \otimes Y^\perp$. ^F2


> [!check]- Proof of 1
> By definition, if $x \in W$ then $\langle W^\perp, x \rangle = 0$.
> For the converse, suppose towards contradiction that $\langle W^\perp , x \rangle = 0$ but $x \notin W$.
> Let $Z$ be a [[complement subspace]] to $W \oplus \mathbb{K} z$,
> and define $f$ so that $f(Z \oplus W) = 0$ and $f(x) = 1$.
> Then $f \in W^\perp$, a contradiction.
> Thus [[#^F1]] is proven. <span class="QED"/>.

> [!missing]- Proof of 2
> Taking duals of the inclusions $\iota_{X} : X \hookrightarrow V$ and $\iota_{Y} : Y \hookrightarrow W$
> gives maps $\iota_{X}^* V^* \twoheadrightarrow X^*$ and $\iota_{Y}^* : W^* \twoheadrightarrow Y^*$,
> where $X^\perp = \ker \iota_{X}^*$ and $Y^\perp = \iota_{Y}^*$.
> The universal property of kernels gives factorizations
> 
> ![[tensor-product-of-dual-annihilators-1.svg#invert|c|https://q.uiver.app/#q=WzAsNixbMCwwLCJWXioiXSxbMiwwLCJYXioiXSxbMSwxLCJWXiogLyBYXlxccGVycCJdLFs0LDAsIldeKiJdLFs1LDEsIldeKi9ZXlxccGVycCJdLFs2LDAsIlleKiJdLFsyLDEsImpfMSIsMix7InN0eWxlIjp7InRhaWwiOnsibmFtZSI6Imhvb2siLCJzaWRlIjoidG9wIn19fV0sWzAsMiwiXFxwaV8xIiwyLHsic3R5bGUiOnsiaGVhZCI6eyJuYW1lIjoiZXBpIn19fV0sWzAsMSwiXFxpb3RhX1heKiIsMCx7InN0eWxlIjp7ImhlYWQiOnsibmFtZSI6ImVwaSJ9fX1dLFszLDUsIlxcaW90YV9ZXioiXSxbMyw0LCJcXHBpXzIiLDJdLFs0LDUsImpfMiIsMix7InN0eWxlIjp7InRhaWwiOnsibmFtZSI6Imhvb2siLCJzaWRlIjoidG9wIn19fV1d]]
> 
> for some monomorphisms $j_{1}, j_{2}$.
> 
> 
> ![[tensor-product-of-dual-annihilators-2.svg#invert|c|https://q.uiver.app/#q=WzAsMyxbMCwwLCJWXiogXFxvdGltZXMgV14qIl0sWzIsMCwiWF4qIFxcb3RpbWVzIFleKiJdLFsxLDEsIihWXiovWF5cXHBlcnApXFxvdGltZXMgKFdeKi9ZXlxccGVycCkiXSxbMCwxLCJcXGlvdGFfe1ggXFxvdGltZXMgV31eKiIsMCx7InN0eWxlIjp7ImhlYWQiOnsibmFtZSI6ImVwaSJ9fX1dLFsyLDEsImpfMSBcXG90aW1lcyBqXzIiLDIseyJzdHlsZSI6eyJ0YWlsIjp7Im5hbWUiOiJob29rIiwic2lkZSI6InRvcCJ9fX1dLFswLDIsIlxccGlfMSBcXG90aW1lcyBcXHBpXzIiLDIseyJzdHlsZSI6eyJoZWFkIjp7Im5hbWUiOiJlcGkifX19XV0=|603]]
> 
#
---
#state/tidy | #lang/en | #SemBr
