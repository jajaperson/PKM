---
date: 2026-08-29
mathLink: Centre of a Hopf algebra as $\mathcal{H}$-invariants
tags:
  - public
---
[[H-invariant]]
# Centre of a Hopf algebra as $\mathcal{H}$-invariants

Let $\mathcal{H}$ be a [[Hopf algebra|Hopf $\mathcal{K}$-algebra]], regarded as a left $\mathcal{H}$-module under the [[adjoint action]] which we denote $x \triangleright y$.
Then the space $\mathcal{H}^\mathcal{H}$ of [[H-invariant|$\mathcal{H}$-invariants]] under this action is precisely the [[Centre of a rng|centre]] $\opn Z(\mathcal{H})$ of $\mathcal{H}$.[^1992] #m/thm/hopf 

[^1992]: 1992\. [[Sources/@linksCasimirInvariantsHopf1992|Casimir invariants for Hopf algebras]], Lemma 1

> [!check]- Proof
> If $x \in \mathcal{H}^\mathcal{H}$ then for any $y \in \mathcal{H}$,
> $$
> \begin{align*}
> yx = \sum_{(y)}(y_{(1)} \triangleright x)y_{(2)} = \sum_{(y)} \epsilon(y_{(1)}) x y_{(2)} = xy
> \end{align*}
> $$
> by [[Adjoint action#^P1]], so $x \in \opn Z(\mathcal{H})$.
> Conversely, if $x \in \opn Z(\mathcal{H})$ then for any $y \in \mathcal{H}$,
> $$
> \begin{align*}
> y \triangleright x = \sum_{(y)}y_{(1)} x \sigma(y_{(2)}) = xy_{(1)}\sigma(y_{(2)}) = \epsilon(y) x
> \end{align*}
> $$
> so $x \in \opn Z(\mathcal{H})$. <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
