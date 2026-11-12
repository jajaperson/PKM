---
tags:
  - public
mathLink-blocks:
  M4: unitality
  M5: multiplicativity
  M6: scalar distributivity
  M7: vector distributivity
---
[[Module theory MOC]]
# Module

A <dfn>left-module</dfn> $V$ over a [[ring]] $R$ is an [[abelian group]] $V$ together with an action of $R$ on $V$ that is distributive and $R$-linear. #m/def/module 
Unfurling this definition, being abelian group implies the following for $v,u,w \in V$

1. $(v+u)+w = v+(u+w)$ ^M1
2. $v+0 = v$ ^M2
3. $u+v = v+u$ ^M3

while $R$-linearity gives the following for $v,u \in V$ and $\lambda,\mu \in R$

4. $1v = v$ ^M4
5. $(\mu\lambda)v = \mu(\lambda v)$ ^M5
6. $\lambda(u+v) = \lambda u + \lambda v$ ^M6
7. $(\mu+\lambda)v = \mu v + \lambda v$ ^M7

A **right-module** satisfies these properties mutatis mutandis with scalar multiplication written on the right.[^lr]
Thus a module is a generalization of a [[vector space]],
which is just a module over a field.
This small change has far-reaching implications,
for example the existence of [[Torsion]].

[^lr]: If $R$ is a [[commutative ring]] the concepts of left- and right-modules coïncide, but otherwise there is a distinction between left- and right-scalar multiplication.
A module is precisely a [[Module object]] in [[Category of abelian groups]].

## Further terminology

- [[Finitely generated module]]

## Properties

- [[A-module#Explanation|A module inherits linear structure from the underlying ring]]

## Examples

- [[Vector space]]
- Let $I \trianglelefteq R$ be an [[ideal]]. Then $I$ is an $R$-submodule of $R$.
- Let $T:R$ be a [[ring extension]]. Then $T$ is an $R$-module.

## See also

- [[Module object]]
- [[Comodule object]]

#
---
#state/tidy | #lang/en | #SemBr 