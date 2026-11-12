---
date: 2026-09-25
mathLink: $\mathcal{C}$-comodule
tags:
  - public
---
[[Hopf theory MOC]]
# $\mathcal{C}$-comodule

Let $\mathcal{C}$ be [[R-comonoid]].
A (right) $\mathcal{C}$-<dfn>comodule</dfn> $\Red$ is a [[Comodule object|comodule]] in [[Category of modules over a commutative ring]], #m/def/hopf 
and thus consists of the data
$$
\begin{align*}
\Red \xrightarrow{\gamma} \Red \otimes_{\mathcal{K}} \mathcal{C}
\end{align*}
$$
compatibile with coünitality

![[comodule-1-string.svg#invert|c]]

and comultiplication

![[comodule-2-string.svg#invert|c]]

We can thus use a variant of [[R-comonoid#Sweedler notation]] where
$$
\begin{align*}
\gamma(v) = \sum_{(v)} v_{(0)} \otimes v_{(1)}
\end{align*}
$$
This extends to [[Comodule object#Higher coäctions|higher coäctions]], so that
$$
\begin{align*}
\gamma_{n}(v) = \sum_{(v)}v_{(0)} \otimes v_{(1)} \otimes \dots \otimes v_{(n)}.
\end{align*}
$$
In a sense a comodule generalizes a [[graded vector space]],
since a [[Free R-comonoid|$\mathbb K S$]]-comodule is equivalent to an $S$-graded vector space.

## Results

- [[Fundamental theorem of K-comonoids]]

## See also

- [[C-subcomodule]]

#
---
#state/develop | #lang/en | #SemBr
