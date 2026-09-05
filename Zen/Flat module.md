---
date: 2026-05-19
tags:
  - public
---
[[Module theory MOC]]
# Flat module

A left $R$-[[module]] $V$ is said to be <dfn>flat</dfn> iff any of the following equivalent conditions hold:

1. $? \otimes_{R} V$ is an [[Exact functor on abelian categories|exact functor]]; ^F1
2. $? \otimes_{R} V$ preserves [[module monomorphism|monomorphisms]]; ^F2

For general $R$ we can take the to be a functor [[Tensor product of modules over a noncommutative ring|$? \otimes_{R} V : \rMod R \to \Ab$]].
For commutative $R = \mathcal{K}$ we can use [[Tensor product of modules over a commutative ring|$? \otimes_{\mathcal{K}} V :  \lMod{\mathcal{K}} \to \lMod{\mathcal{K}}$]] instead.

> [!missing]- Proof
> Suppose [[#^F1]] holds.
> For any [[Module monomorphism|monomorphism]] $f \in \rMod R(A,B)$
> we have a short exact sequence
> $$
> \begin{align*}
> 0 \to A \stackrel f \hookrightarrow B \twoheadrightarrow B / A \to 0
> \end{align*}
> $$
> whence
> $$
> \begin{align*}
> 0 \to A \otimes_{R} V \stackrel{f \otimes_{R} V} \hookrightarrow B \otimes_{R} V / A\twoheadrightarrow B / A \otimes_{R} V \to 0
> \end{align*}
> $$
> so $f \otimes_{R} V$ is also a monomorphism, so [[#^F2]] holds.


#
---
#state/develop | #lang/en | #SemBr
