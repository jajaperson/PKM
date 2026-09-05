---
date: 2026-08-28
mathLink: $\mathcal{H}$-invariant
tags:
  - public
---
[[Hopf theory MOC]]
# $\mathcal{H}$-invariant

Let $\mathcal{H}$ be a [[R-bimonoid]]
and $V$ be an $\mathcal{H}$-[[Module over an R-monoid|module]].
An <dfn>$\mathcal{H}$-invariant</dfn> is an element $v \in V$ for which
$$
\begin{align*}
x v = \epsilon(x)v
\end{align*}
$$
for all $x \in \mathcal{H}$, #m/def/hopf 
i.e. $v$ transforms under the trivial action.
The set of invariants
$$
\begin{align*}
V^{\mathcal{H}} := \{ v \in V :\mid: \forall x \in \mathcal{H}.\, xv = \epsilon(x)v \}
\end{align*}
$$
is then a trivial $\mathcal{H}$-[[submodule]].

> [!check]- Proof
> Since $V^\mathcal{H}$ is clearly a $\mathcal{K}$-submodule,
> and the action of $\mathcal{H}$ factors through the action of $\mathcal{K}$. <span class="QED"/>

## Special cases

- [[H-invariant bilinear form]]
- [[H-invariant R-morphisms are H-morphisms]]
- [[Centre of a Hopf algebra as H-invariants]]

#
---
#state/tidy | #lang/en | #SemBr
