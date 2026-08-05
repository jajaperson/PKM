---
date: 2026-08-05
tags:
  - public
---
[[Ring]]
# Peirce decomposition

In a ring $R$, let $e$ be an [[idempotent]] and $f = (1-e)$ its complement.
Then #m/thm/ring 

1. $R = Re \oplus Rf$ as left [[ideal|ideals]] ^D1
2. $R = eR \oplus fR$ as right ideals; ^D2
3. $R = eRe \oplus eRf \oplus fRe \oplus fRf$ as [[Abelian group|abelian groups]]. ^D3

In [[#^D3]], we have that $eRe$ and $fRf$ are in fact [[subring|subrings]],
called the <dfn>corner rings</dfn>, where
$$
\begin{align*}
eRe &= \{ r \in R :\mid: er = r = re \}
& fRf = \{ r \in R :\mid: fr = r = rf \}.
\end{align*}
$$
These are named after the case where $e = \diag(1, \dots, 1, 0, \dots , 0)$ in a [[Matrix algebra over a ring|matrix ring]], since then
$$
\begin{align*}
eRe &= \left\{ \begin{bmatrix}
* & 0 \\
0 & 0
\end{bmatrix} \right\},
&
eRf &= \left\{ \begin{bmatrix}
0 & * \\
0 & 0
\end{bmatrix} \right\}
\\ \\
fRe &= \left\{ \begin{bmatrix}
0 & 0 \\
* & 0
\end{bmatrix} \right\}
&
fRf &= \left\{ \begin{bmatrix}
0 & 0 \\
0 & *
\end{bmatrix} \right\}
\end{align*}
$$

## Properties

1. $e$ is [[Centre of a rng|central]] iff $eRf = fRe = 0$. ^P1

> [!check]- Proof
> For a given $r \in R$,
> $$
> \begin{align*}
> erf &= er(1-e) = er -ere, \\
> fre &= (1-e)re = re - ere,
> \end{align*}
> $$
> so both are zero iff $er = ere = re$, proving [[#^P1]]. <span class="QED"/>



#
---
#state/develop | #lang/en | #SemBr
