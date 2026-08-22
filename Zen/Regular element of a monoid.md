---
date: 2026-08-22
tags:
  - public
aliases:
  - regular element
---
[[Monoid]]
# Regular element of a monoid

For a [[ring]] $R$, an element $x \in R$ being _regular_ is a positively defined way of saying $x$ is not a [[zero-divisor]].
Thus it is particularly advantageous when [[Law of excluded middle|LEM]] is not available.
Another advantage is that being regular makes sense for arbitrary [[monoid|monoids]].

Let $M$ be a monoid.
An element $a \in M$ is

- <dfn>left-regular</dfn> iff $a x = a y \implies x = y$ or any $x,y \in M$, i.e. $a$ is [[Monomorphism|monic]] in the [[delooping category]] $\cat B M$;
- <dfn>right-regular</dfn> iff $xa = ya \implies x=y$ for any $x,y \in M$, i.e. $a$ is [[Epimorphism|epic]] in the [[delooping category]] $\cat B M$;
- <dfn>regular</dfn> iff it is left- and right-regular.

Assuming [[Law of excluded middle|LEM]] one can show that an element of a ring is regular iff it is not a [[zero-divisor]].[^2009]

  [^2009]: See e.g. 2009\. [[Sources/@aluffiAlgebraChapter02009|Algebra: Chapter 0]], §III.1.2, ¶1.9, p. 122

#
---
#state/tidy | #lang/en | #SemBr
