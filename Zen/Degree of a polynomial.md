---
date: 2026-09-04
tags:
  - public
---
[[Polynomial ring]]
# Degree of a polynomial

Let $f(x) \in R[x]$ be a [[Polynomial ring|polynomial]].
The <dfn>degree</dfn> $\deg f(x)$ is the largest exponent of $x$ with nonzero coëfficient in $f(x)$.
This makes $R[x]$ a $\mathbb{N}_{-\infty}$-[[graded ring]], since
$$
\begin{align*}
\deg (f(x) \cdot g(x)) = (\deg f(x))(\deg g(x)).
\end{align*}
$$

## Properties

1. If $R$ is an [[integral domain]] and $f(x)$ has $n$ distinct solutions, then $\deg f(x) \geq n$. ^P1

> [!check]- Proof of 1
> Let $f(x) \in R[x]$ and suppose $a_{1},\dots,a_{n}$ are distinct solutions of $f(x)$.
> It follows from the [[polynomial factor theorem]] that
> $$
> \begin{align*}
> (x-a_{1}) \cdots (x-a_{n}) \mid f(x)
> \end{align*}
> $$
> whence $f(x)$ has degree at least $n$, proving [[#^P1]], <span class="QED"/>

#
---
#state/develop | #lang/en | #SemBr
