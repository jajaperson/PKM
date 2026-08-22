---
aliases:
  - ordered tuple
tags:
  - public
---
[[Set theory MOC]]
# Ordered pair

An **ordered pair** is a construction satisfying the fundamental property #m/def/set
$$
\begin{align*}
(a_{1},b_{1}) = (a_{2},b_{2}) \iff [a_{1}=a_{2}] \land [b_{1}=b_{2}]
\end{align*}
$$
the set of all ordered pairs from a given pair of sets forms the [[cartesian product]].
One may then define an ordered $n$-tuple by $(a,b,c) =((a,b),c)$, &c.
Compare this with the related universal property of the [[Products and coproducts|categorical product]].

## Construction

### Kuratowski
Within [[ZF]] the typical model, due to [[Kazimierz Kuratowski]], is as follows
$$
\begin{align*}
(a,b) =_{K} \{ \{ a \}, \{ a,b \} \}
\end{align*}
$$
which satisfies the fundamental property.

### Type theory

In a [[type theory]], it is more typical to define ordered pairs directly, so that if $a : A$ and $b : B$, we can form $(a,b) : A \times B$,
and moreover if $p : A \times B$, then $\opn{pr}_{1} p : A$ and $\opn{pr}_{2} p : B$.
The interaction of these rules for introduction and elimination are then subject to further [[η-unicity]] and [[β-computation]] rules. 
See [[product type]], or the more general [[Σ-type|dependent pair]].
#
---
#state/develop | #lang/en | #SemBr
