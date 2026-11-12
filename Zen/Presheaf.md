---
tags:
  - public
---
[[Contravariant functor]]
# Presheaf

A **presheaf** $F$ on a category $\cat C$ is a [[contravariant functor]] $F : \op{\cat C} \to \Set$. #m/def/cat 
More conceptually

1. for every $x \in \cat C_{0}$ we have a [[set]] $Fx$ whose elements are called <dfn>sections</dfn> over $x$;
2. every morphism $f \in \cat C(x',x)$ gives rise to an action “pulling back” sections over $x$ to sections over $x'$.

The corresponding [[functor category]] is called [[Category of presheaves|$\PSh(\cat C)$]]. Note

- Every object of $x \in \cat C$ gives rise to a presheaf $\yo x$ via the [[Yoneda embedding]].
- The sections $Fx$ over $x$ are in natural bijection with natural transformations $\yo x \to F$ by the [[Yoneda lemma]].


#
---
#state/develop | #lang/en | #SemBr
