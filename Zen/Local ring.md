---
date: 2026-08-12
tags:
  - public
---
[[Constructive ring theory MOC]]
# Local ring

A ring $R$ is <dfn>local</dfn>[^1] iff it is [[Zero ring|nontrivial]] and it has the property that for all $a, b \in R$ such that $a + b = 1$, either $a$ or $b$ is a [[unit]]. #m/def/ring/cons
It follows that we have an [[apartness relation]] defined by
$$
\begin{align*}
a \apt b = \text{$a - b$ is a unit}.
\end{align*}
$$

> [!check]- Proof
> Since $R$ is nontrivial, $0$ is not a unit, giving [[Apartness relation#^irrefl]].
> 
> Let $x , y , z : R$, and suppose $x - z$ is a unit.
> Then $(x - y) + (y - z)$ is a unit, let $a$ be its unique inverse.
> Then $(x-y)a + (y-z)a = 1$ so either $(x-y)a$ or $(x-y)a$ is a unit.
> If $(x-y)a$ is a unit, with inverse say $b$, then
> $$
> \begin{align*}
> (x-y) a b = 1 = ab(x-y)
> \end{align*}
> $$
> so $x-y$ is a unit.
> The other case gives that $y-z$ is a unit.
> This proves [[Apartness relation#^cotrans]].
> 
> Finally, note that if $a-b$ is a unit, then so too is $b-a=-(a-b)$, as the product of units.
> Thus [[Apartness relation#^sym]] also holds. <span class="QED"/>

## Properties

- [[A local ring is Dedekind-finite]]

#
---
#state/tidy | #lang/en | #SemBr

[^1]: One would be justified to use the term “approximate [[division ring]].”
