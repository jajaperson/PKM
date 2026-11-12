---
tags:
  - public
---
[[Ring theory MOC]]
# Wedderburn's little theorem

Suppose $R$ is a [[finite ring]].
Then the following are equivalent: #m/thm/ring 

1. $R$ is an [[cancellative ring]];
2. $R$ is a [[Galois field]];
3. $R$ is an [[integral domain]];
4. $R$ is a [[division ring]];

> [!missing]- Proof
> Let $a$ be a nonzero, non-unity element of $D$ (if it is unity it is trivially a unit).
> Since $D$ is finite, there must exist some $i+1 < j$ such that $a^i = a^j$.
> By cancellation it follows $a^{i-j} = 1$ and hence $a a^{i-j-1} = 1$ so $a$ is a unit.

It follows that $\mathbb{Z}_{p}$ is a field.

#
---
#state/tidy | #lang/en | #SemBr
