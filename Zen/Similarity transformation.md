---
categoryName: groupoid of linear endomorphisms
symbol: $\cat{End}_{\mathbb K}(V)$
object: $\mathbb{K}$-[[linear endomorphism]] on $V$
morphism: "[[Similarity transformation]]"
tags:
  - category
  - public
date: 2026-08-27
aliases:
  - groupoid of endomorphisms
---
[[Linear endomorphism]]
# Similarity transformation

Let $V$ be a $\mathbb{K}$-[[vector space]] and $\alpha,\beta \in \End_{\mathbb{K}}(V)$ be [[linear endomorphism|linear endomorphisms]].
A <dfn>similarity</dfn> $S : \alpha \sim \beta$ is an [[General linear group|automorphism]] $S \in \opn{GL}(V)$ such that #m/def/linalg 
$$
\begin{align*}
S\alpha = \beta S.
\end{align*}
$$
The endomorphisms $\alpha$ and $\beta$ are thus called <dfn>similar</dfn>.

## Groupoid of linear endomorphisms

The <dfn>groupoid of linear endomorphisms</dfn>, denoted $\cat{End}_{\mathbb K}(V)$, is a [[groupoid]] where
an object is a $\mathbb{K}$-[[linear endomorphism]] on $V$
and a morphism $\alpha \sim \beta$ is a [[similarity transformation]].
To see that this is a groupoid, note:

1. $1 : \alpha \sim \alpha$. ^P1
2. If $S : \alpha \sim \beta$ and $T : \beta \sim \gamma$ then $T S : \alpha \sim \gamma$. ^P2
3. If $S : \alpha \sim \beta$ then $S^{-1} : \beta \sim \alpha$. ^P3

> [!check]- Proof
> [[#^P1]] is trivial, 
> [[#^P2]] follows from $TS\alpha  = T \beta S = \gamma TS$,
> and [[#^P3]] follows from $S^{-1} \beta = S^{-1} \beta S S^{-1} = S^{-1}S \alpha S^{-1} =  \alpha S^{-1}$. <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
