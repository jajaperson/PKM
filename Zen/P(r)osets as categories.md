---
aliases:
  - posets as categories
  - prosets as categories
  - proset-as-category
  - poset-as-category
tags:
  - public
---
[[Things as categories]]
# P(r)osets as categories

A [[proset]] $A$ may be viewed as a [[thin category]] $\underline{A}$ with hom-sets
$$
\begin{align*}
\underline{A}(x,y) = (x \leq y)
\end{align*}
$$
taking the view of [[propositions as some types]]. Then

- identities are given by reflexivity;
- composition is given by transitivity;

The following are equivalent in both set-level and univalent foundations:

1. $A$ is a [[Ordered set]];
2. $A$ is [[Skeletal category|skeletal]];
3. $A$ is [[Posetal category|posetal]];
4. $A$ is [[Univalent category|univalent]];
5. $A$ is [[Gaunt category|gaunt]],

## Other properties

- A [[monotone mapping]] is a [[functor]] of posets-as-categories
- A [[totally ordered set]] is a [[connex category]]
- The [[Ordered set#^sup]] is the [[Products and coproducts|coproduct]]
- The [[Ordered set#^inf]] is the [[Products and coproducts|categorical product]]

#
---
#state/tidy | #lang/en | #SemBr
