---
date: 2026-09-25
tags:
  - public
---
[[Monoidal internalization]]
# Module object

Let $\mathcal{A}$ be a [[monoid object]] in a monoidal category $\cat C$.
A (left) <dfn>$\mathcal{A}$-module</dfn> in $\cat C$ is an object $\Red \in \cat C_{0}$
equipped with an $\mathcal{A}$-action #m/def/cat 
$$
\begin{align*}
\alpha : \mathcal{A} \otimes \Red \to \Red
\end{align*}
$$
compatibile with the unit

![[module-1-string.svg#invert|c]]

and multiplication

![[module-2-string.svg#invert|c]]

As an abuse of notation, we sometime depict the above scenario as a single node with two incoming white lines.

## Examples

- A $R$-module in [[Category of abelian groups]] is an ordinary $R$-[[module]].
- An $\mathcal{A}$-module in [[Category of modules over a commutative ring]] is a $\mathcal{A}$-[[A-module|module]].
- If $G$ is a group, a $G$-module in [[Category of sets]] is a set equipped with a [[group action]], i.e. a $G$-set.

#
---
#state/tidy| #lang/en | #SemBr
