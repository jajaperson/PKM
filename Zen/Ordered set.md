---
mathLink-blocks:
  sup: join
  inf: meet
  chain: chain
tags:
  - public
aliases:
  - proset
  - poset
---
[[Order theory MOC]]
# Ordered set

A <dfn>partial ordering</dfn> on a [[collection]] $A$ is a [[relation]]  $(\sqsubseteq)$ which is #m/def/order

1. <dfn>reflexive</dfn> — for all $x : A$, we have $x \sqsubseteq x$;
2. <dfn>transitive</dfn> — if $x \sqsubseteq y$ and $y \sqsubseteq z$ then $x \sqsubseteq z$;

A <dfn>poset</dfn> is a [[set]] equipped with a partial ordering which is

3. <dfn>antisymmetric</dfn> — if $a \sqsubseteq b$ and $b \sqsubseteq a$ then $a = b$.

From the perspective of [[P(r)osets as categories]], the relationship between prosets and posets is the same as that between [[category|(pre)categories]] and [[Univalent category|univalent categories]].
Posets themselves are the objects of [[Category of posets]].

## Limits

Let $A$ be a poset

- A <dfn>minimum</dfn> is an element $\bot : A$ has $\bot \sqsubseteq x$ for all $x : A$. ^maximal
- A <dfn>maximum</dfn> is an element $\top : A$ has $x \sqsubseteq \top$ for all $x : A$. ^minimal
- A <dfn>greatest lower bound</dfn>, <dfn>infimum</dfn>, or <dfn>meet</dfn> of $S : \mathcal{P}(A)$ is an element $\prod S : A$ such that ^inf
    - $\prod S \sqsubseteq x$ for all $x \in S$;
    - if $y \sqsubseteq x$ for all $x \in S$ then $y \sqsubseteq \prod S$.
- A <dfn>least upper bound</dfn>, <dfn>supremum</dfn>, or <dfn>join</dfn> of $S : \mathcal{P}(A)$ is an element $\coprod S : A$ such that ^sup
    - $x \sqsubseteq \coprod S$ for all $x \in S$;
    - if $x \sqsubseteq y$ for all $x \in S$ then $\coprod S \sqsubseteq y$.


These correspond to [[Initial and terminal objects]], [[Products and coproducts]] respectively.

## Other terminology

- A poset for which every pair of elements have a join and meet is called a [[Lattice order]].
- A subset of $P$ that is [[Totally ordered set|total]] is called a **chain** of $P$. ^chain
- If the poset has the additional property of being **total**, i.e. all elements are related in some way, it is a [[Totally ordered set]].

## Properties

- [[Zorn's lemma]], equivalent to the axiom of choice

#
---
#state/tidy | #lang/en | #SemBr

[^1]: 
