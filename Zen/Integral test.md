---
tags:
  - public
---
[[Tests for series divergence]]
# Integral test
The **integral test** exploits the similarities between an infinite sum and an [[Improper integral]].
If $a_n$ is positive decreasing,
it may be possible to extend it to a continuous positive decreasing function $f : [1,\infty) \rightarrowtail \mathbb{R} : n \mapsto a_{n}$.
In this case, the series is convergent _if and only if_ the improper integral is convergent
$$
\begin{align*}
\int_{1}^{\infty} f(x) \, dx 
\end{align*}
$$
This follows from the observation that we can use a proper integral 
to make both underestimates and overestimates of finite partial sums.

> ![[partial sum underestimate.jpeg]]
> Underestimate of a partial sum using an integral[^2022],
> giving
> $s_n \geq \int_{1}^{n} f(x) \, dx$

Since $f$ is positive, the integral forms an increasing function and therefore can only diverge to positive infinity, 
and therefore if it diverges to infinity as $n \to \infty$ then $s_n$ must do the same.

> ![[partial sum overestimate.jpeg]]
> Overestimate of a partial sum using an integral[^2022],
> giving
> $s_n \leq a_{1} + \int_{1}^{n} f(x) \, dx$

In the case where the integral converges, 
the increasing sequence of partial sums $(s_{n})_{n=1}^\infty$ is bounded above 
and therefore must converge.

[^2022]: 2022\. [[Sources/@bassomMATH1012MathematicalTheory2022|MATH1012: Mathematical theory and methods]], p. 123

#
---
#state/tidy | #SemBr
