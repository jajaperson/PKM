---
date: 2026-08-22
tags:
  - public
---
[[Ring theory MOC]]
# Quotient ring

Given an [[ideal]] $\mathfrak{a} \trianglelefteq R$, the <dfn>quotient ring</dfn> $R / I$ can be constructed as the set of [[coset|cosets]] of $\mathfrak{a}$ #m/def/ring 
$$
\begin{align*}
R / \mathfrak{a} &:= \{ x + \mathfrak{a} :\mid: x \in R \} \\
(xy + \mathfrak{a}) &=: (x + \mathfrak{a})(y + \mathfrak{a})
\end{align*}
$$
with canonical projection
$$
\begin{align*}
\pi : R &\twoheadrightarrow R / \mathfrak{a} \\
x &\mapsto x + \mathfrak{a}
\end{align*}.
$$

## Universal property

The quotient ring with the canonical projection is characterized up to unique isomorphism by the universal property:

$\mathfrak{a} \sube \ker \pi$.
If $\varphi : R \to T$ is a [[ring homomorphism]] with $\mathfrak{a} \sube \ker \varphi$,
then there exists a unique homomorphism $\bar{\varphi} : R / \mathfrak{a} \to T$ such that $\varphi = \bar{\varphi} \pi$.

## See also

- [[Module over a quotient ring]]

#
---
#state/public | #lang/en | #SemBr
