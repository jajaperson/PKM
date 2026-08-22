---
tags:
  - public
---
[[Well ordering principle]]
# Mathematical induction
**Mathematical induction** is a technique for proving that a predicate is true for all elements of a countable set.
In its simplest form, we have a predicate $p$ on $\mathbb{N}$.
Mathematical induction is therefore simply the statement that

$$
\begin{align*}
{p(0) \qquad \qquad p(n) \implies p(n+1)}
\over
{\forall n \in \mathbb{N} \to p(n)}
\end{align*}
$$
This formulation is sometimes called the **first principle of mathematical induction**.[^2017]
In order to extend this property to predicates on other countable sets,
we can simply factorise this predicate $p = q \circ f$,
where $q$ is a predicate on $S$
and $s:  \mathbb{N} \twoheadrightarrow S$ is an exhaustive sequence of $S$ (which is required to exist by the countability requirement).

Mathematical induction bears striking structural similarities with the [[Inductive argument]], but unlike an inductive argument mathematical induction is rigorous and forms a sound argument.

[^2017]: 2017\. [[Sources/@gallianContemporaryAbstractAlgebra2017|Contemporary abstract algebra]], p. 15

#
---
#state/develop | #lang/en | #SemBr
