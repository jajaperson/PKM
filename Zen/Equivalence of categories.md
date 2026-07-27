---
tags:
  - public
aliases:
  - equivalent categories
---
[[Category theory MOC]]
# Equivalence of categories

**Equivalence** of categories is a weakening of [[isomorphism of categories]] which is not [[Principle of equivalence|evil]].
Equivalent categories are “almost” the same in that their categorical properties coïncide.[^1]
We say a functor $F : \cat D \to C$ is an <dfn>(adjoint) equivalence</dfn> iff there is an [[Adjoint functor|adjunction]] $F \dashv F^{-1}$ whose unit and coünit are [[natural isomorphism|natural isomorphisms]], #m/def/cat 
thus
$$
\begin{align*}
\eta : 1 &\cong F^{-1} F, &  \epsilon : F F^{-1} \cong 1.
\end{align*}
$$

This is reminiscent of [[Homotopy equivalence]].
We also see equivalence of categories is a special case of an [[Adjoint functor|adjunction of functors]] for which the unit and coünit are isomorphisms. 

## Notes on the definition

As higher-dimensional structures, equivalences of categories suffers from the same problem as [[homotopy equivalence]] and [[typal equivalence]].
If we naïvely define $F : \cat D \to \cat C$ being an equivalence as there existing an $F^{-1} : \cat C \to \cat D$ and natural isomorphisms
$$
\begin{align*}
\eta : 1 &\cong F^{-1} F, &  \epsilon : F F^{-1} \cong 1;
\end{align*}
$$
i.e. _without_ the adjointness condition, then $\eta$ and $\epsilon$ are not uniquely determined.
However, these data can always be improved to a full _adjoint_ equivalence.

## Results

- [[Assuming choice, categories are equivalent iff they have isomorphic skeleta]]

#
---
#state/tidy | #lang/en | #SemBr

[^1]: This is somewhat circular, since what we typically mean by “categorical property” is a property invariant under equivalence of categories.
