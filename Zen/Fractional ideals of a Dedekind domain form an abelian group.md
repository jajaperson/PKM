---
aliases:
  - group of fractional ideals
tags:
  - public
---
[[Dedekind domain]]
# Fractional ideals of a Dedekind domain form an abelian group

Let $R$ be a [[Dedekind domain]] and $I(R)$ be the set of all [[Fractional ideal|fractional ideals]] of $R$.
Then $I(R)$ is an [[abelian group]] under the [[Product ideal|product of ideals]]. #m/thm/ring 
The inverse is given by the [[Fractional ideal#^inverse]].

> [!check]- Proof
> Identity is given by $(1) = R$.
> For inverses, let $J$ be a nonzero fractional ideal, and suppose $0 \neq a \in R$ is an element such that $I = aJ \triangleleft R$.
> Then $a I^{-1}$ is a fractional ideal, and
> $$
> \begin{align*}
> (J aI^{-1}) = (aJ I^{-1}) = (I I^{-1}) = (1)
> \end{align*}
> $$
> as required. <span class="QED"/>

The quotient $I(R) / P(R)$ where $P(R)$ is the set of [[Principal ideal|principal ideals]] is called the [[Ideal class group]] $\opn{Cl}(R)$.


#
---
#state/tidy | #lang/en | #SemBr
