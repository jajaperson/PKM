---
date: 2026-09-16
tags:
  - public
---
[[Free module]]
# Free linear map

Let $R$ be a [[ring]], $X, Y$ be [[Set|sets]], and $f : X \to Y$ be a [[function]].
Then we may consider the <dfn>free linear map</dfn> #m/def/module 
$$
\begin{align*}
f_{R}: RX &\to RY \\
\sum_{x \in X} a_{x}x &\mapsto \sum_{x \in X}a_{x} f(x).
\end{align*}
$$

This corresponds to the extension of [[Free module|free modules]] to a functor.

## Properties

1. $\ker f_{R} = \Span_{R}\{ x_{1} - x_{2} :\mid: x_{1},x_{2} \in X.\,f(x_{1}) = f(x_{2}) \}$. ^P1

> [!check]- Proof of 1
> Let $I = \Span_{R}\{ x_{1} - x_{2} :\mid: x_{1},x_{2} \in X.\,f(x_{1}) = f(x_{2}) \}$.
> It is clear that $I \leq_{R} \ker f_{R}$, we show the reverse inclusion.
> Let $a = \sum_{x \in X}a_x x \in \ker f_K$.
> The support of $a$, being finite, meets finitely many fibres of $f$, say the fibres above $y_1, \dots, y_n$.
> Let
> 
> $$
> \begin{align}
> F_i &= f^{-1}(y_i) \cap \operatorname{supp} (a)
> \end{align}
> $$
> so
> $$
> a = \sum_{i = 1}^n \sum_{x \in F_i} a_x x
> $$
> and
> $$
> 0 = f_{K}(a) = \sum_{i=1}^n \sum_{x \in F_i} a_x f_{K}(x_i) = \sum_{i=1}^n \sum_{x \in F_i} a_x y_i.
> $$
> Since the $y_i$ are linearly independent, it follows $\sum_{x \in F_i} a_{x}= 0$ for each $i=1,\dots,n$.
> Choosing an $x_i \in F_i$ for each $i = 1,\dots,n$, we have
> $$
> a = \sum_{i = 1}^n \sum_{x \in F_i} a_x (x - x_i) \in I.
> $$
> Therefore $\ker \epsilon \leq_{R} I$ and so the two are equal, proving [[#^P1]]. <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
