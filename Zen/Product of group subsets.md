---
date: 2026-09-19
tags:
  - public
---
[[Group theory MOC]]
# Product of group subsets

Let $G$ be a [[group]] and $A,B \sube G$ be subsets.
Then we may form the product #m/thm/group 
$$
\begin{align*}
AB = \{ xy :\mid: x \in A, y \in B \}.
\end{align*}
$$

## Properties

1. If $A$ and $B$ are finite [[Subgroup|subgroups]] then
   $$
    \begin{align*}
    \abs{AB} = \frac{\abs A \abs B}{\abs{A \cap B}}.
    \end{align*}
    $$
    ^P1
2. If $A$ and $B$ are subgroups then $AB$ is a subgroup iff $AB = BA$,
   in particular if one of them is [[Normal subgroup|normal]]. ^P2

> [!check]- Proof
> Consider the obvious map $f : A \times B \to AB$.
> For $c \in AB$, consider the fibre $f^{-1}(c) \sube A \times B$.
> The group $A \cap B$ has a  [[Regular group action|regular right action]] on $f^{-1}(c)$ by $(a,b)^x = (ax , x^{-1}b)$:
> Freeness is clear, to see transitivity note that $a_{1}b_{1}=a_{2}b_{2}$ implies
> $$
> \begin{align*}
> (a_{1},b_{1})^{b_{1}b_{2}^{-1}} = (a_{1}b_{1}b_{2}^{-1}, b_{2}b_{1}^{-1}b_{1}) = (a_{1},b_{2}).
> \end{align*}
> $$
> Thus by the [[Orbit-stabilizer theorem]], $\abs{f^{-1}(c)} = \abs{A \cap B}$.
> Therefore $\abs{A B} \abs{A \cap B} = \abs{A \times B} = \abs A \abs B$ as claimed, proving [[#^P1]]. 
> 
> Suppose $AB$ is a subgroup.
> Clearly $BA \sube AB$ since $A,B \sube AB$.
> On the other hand $AB \sube BA$:
> For $a_{1} \in A$ and $b_{1} \in B$, we have $(a_{1}b_{1})^{-1} = a_{2}b_{2}$ for some $a_{2} \in A$ and $b_{2} \in B$,
> and thus $a_{1}b_{1} = (a_{2}b_{2})^{-1} = b_{2}^{-1}a_{2}^{-1} \in BA$.
> Conversely, if $AB = BA$, then $A$ acts on $B$ by [[Conjugation by an element|conjugation]].
> Thus for any $a_{1},a_{2} \in A$ and $b_{1},b_{2} \in B$ we have
> $$
> \begin{align*}
> a_{1}b_{1}(a_{2}b_{2})^{-1} = a_{1}b_{1}b_{2}^{-1}a_{2}^{-1}
> = a_{1}a_{2}(b_{1}b_{2}^{-1})^{a_{2}} \in AB
> \end{align*}
> $$
> so $AB$ is a subgroup by the [[Subgroup#One step subgroup test]].
> Therefore $AB$ is a subgroup iff $AB = BA$, proving [[#^P2]]. <span class="QED"/>

## See also

- [[Complementary subgroups]]

#
---
#state/tidy | #lang/en | #SemBr
