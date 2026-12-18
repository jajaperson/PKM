---
tags:
  - public
---
[[Mathematics MOC]]
# Relation

A <dfn>relation</dfn> $P$ between [[collection|collections]] $A$ and $B$ is a binary [[predicate]] on elements of $A$ and elements of $B$:
$$
\begin{align*}
a \in A, b \in B \vdash P(a,b) \ \mathrm{prop}.
\end{align*}
$$
A relation between $A$ and itself is also called a relation _on_ $A$.

## Encodings
### Type theory

In [[dependent type theory]], under the paradigm of [[propositions as some types]], a relation $P$ beween types $A$ and $B$ is a [[Dependent type theory|fibration]]
$$
\begin{align*}
a : A , b : B \vdash P(a,b)
\end{align*}
$$
such that for all $a : A, b : B$, $P(a,b)$ is an [[h-Prop]].

### Material set theory

To talk about relations _internal_ to material set theory,
we must encode relations as sets.
Following the approach of type theory, one might be tempted to define a relation as a [[function]] $A \times B \to \Omega$, where $\Omega$ is the set of truth values (classically $\Omega = \{ \top, \bot \}$).
But in material set theory, functions themselves are encoded as relations.
Thus in [[ZF]] one more typically define a relation  is identified with the following subset of the cartesian product 
$$
\begin{align*}
R = \left\{ (a, b) \in A \times B : a \mathrel{R} b \right\}
\end{align*}
$$

See also [[Relation class]].

## Classification

- [[Equivalence relation]], [[Apartness relation]]
- [[Proset]], [[Ordered set]], [[Lattice order]]

#
---
#state/tidy | #SemBr  | #lang/en