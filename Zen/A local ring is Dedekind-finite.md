---
date: 2026-09-13
tags:
  - public
---
[[Local ring]]
# A local ring is Dedekind-finite

Let $R$ be a [[local ring]].
Then $R$ is [[Dedekind-finite]]. #m/thm/ring/cons

> [!check]- Proof
> Suppose $R$ is local.
> Let $x,y \in R$ such that $xy = 1$.
> Then $yx$ is an [[idempotent]] and so is $1 - yx$.
> Moreover,
> $$
> \begin{align*}
> (1 - yx) + yx = 1
> \end{align*}
> $$
> so either $1- yx$ or $yx$ is a unit.
> [[An idempotent unit is 1]], so either $yx = 1$ as required,
> or $1 - yx = 1$ so $yx = 0$.
> But the latter cannot occur if $R$ is nontrivial,
> since then we would have $1 = xy = xyxy = 0$.
> Therefore $x y = 1$ implies $y x = 1$. <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
