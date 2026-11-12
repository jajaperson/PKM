---
date: 2026-07-20
mathLink: Restricted dual of a $\mathcal{K}$-monoid
tags:
  - public
---
[[Hopf theory MOC]]
# Restricted dual of a $\mathcal{K}$-monoid

Let $\mathcal{A}$ be a [[R-monoid]] with multiplication $\mu : \mathcal{A} \otimes \mathcal{A} \to \mathcal{A}$ and unit $\eta : \mathcal{K} \to \mathcal{A}$.
Since the canonical inclusion
$$
\begin{align*}
\iota: \mathcal{A}^* \otimes \mathcal{A}^* &\hookrightarrow (\mathcal{A} \otimes \mathcal{A})^* \\
f \otimes g &\mapsto x \otimes y \mapsto (fx)(gy)
\end{align*}
$$
may not be [[Linear epimorphism|epic]],
we cannot in general treat $\mu^* : \mathcal{A}^* \to (\mathcal{A} \otimes \mathcal{A})^*$ as a [[Comonoid object|comultiplication]] on $\mathcal{A}^*$.
To remedy this situation, we can construct the <dfn>restricted dual</dfn> as the [[Image and preïmage|preïmage]] #m/def/hopf 
$$
\begin{align*}
\mathcal{A}^o = (\mu^*)^{-1} \iota (\mathcal{A}^* \otimes \mathcal{A}^*)
\end{align*}
$$
which is canonically a [[R-comonoid]] with comultiplication and coünit
$$
\begin{align*}
\mu^o &:= \mu^* \restriction \mathcal{A}^o,
& \eta^o := \eta^* \restriction \mathcal{A}^o
\end{align*}
$$
respectively.

> [!missing]- Proof of $\mathcal{K}$-comonoid
> #missing/proof 

When $\mathcal{A}$ is a finite-dimensional $\mathbb{K}$-monoid, $\iota$ is an isomorphism and we call $\mathcal{A}^o = \mathcal{A}^*$ the <dfn>dual</dfn>.

## Over a field


Over a field $\mathbb{K}$, the restricted dual is exactly the $\mathbb{K}$-vector space of [[Representative form|representative forms]]. #m/thm/hopf 

> [!missing]- Proof
> #missing/proof

#
---
#state/develop | #lang/en | #SemBr
