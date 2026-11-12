---
tags:
  - public
---
[[Group representation theory MOC]]
# The number of conjugacy classes equals the number of non-equivalent irreps of a group

This corollary to [[Orthonormality of irreducible characters]] is central to representation theory.

> [!check]- Proof
> In [[Orthonormality of irreducible characters]] it is shown that the characters of irreps form a basis for $Z(\mathbb{C}[G])$.
> Since $Z(\mathbb{C}[G])$ [[Centre of the group ring|is the algebra of class functions]] into $\mathbb{C}$, another possible basis would be
> $$
> \begin{align*}
> \delta_{[z]} : x \mapsto \begin{cases}
> 1 & x \in [z] \\
> 0 & x \notin [z]
> \end{cases}
> \end{align*}
> $$
> where each $[z]$ is a [[Conjugation by an element|conjugacy class]] in $G$.
> These two bases must contain the same number of elements,
> thus $\abs{\hat{G}} = \dim Z(\mathbb{C}[G]) = \abs{G / {\sim}}$.
> <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
