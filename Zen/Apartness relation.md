---
date: 2026-08-06
mathLink-blocks:
  irrefl: irreflexivity
  sym: symmetry
  cotrans: cotransitivity
  tight: tightness
tags:
  - public
---
[[Relation]]
# Apartness relation

Let $X$ be a [[collection]].
An <dfn>apartness relation</dfn> $(\apt)$ on $X$ is a [[relation]] satisfying laws complementary to that of an [[equivalence relation]] #m/def/set 

1. <dfn>irreflexivity</dfn> $\neg (x\apt x)$ ^irrefl
2. <dfn>symmetry</dfn> $x \apt y \to y \apt x$ ^sym
3. <dfn>cotransitivity</dfn> $x \apt z \to (x \apt y) \lor (y \apt z)$ ^cotrans

An apartness relation on a fibrant type is <dfn>tight</dfn> iff it additionally satisfies

4. <dfn>tightness</dfn> $\neg(x \apt y) \to x=y$ ^tight

A type equipped with a tight apartness relation is called an <dfn>aset</dfn>. 
Every aset has [[DN-stable]] equality, and thus is in particular, an [[h-set]] by [[Hedberg’s theorem]].

> [!check]- Proof
> Suppose $\neg \neg (x = y)$.
> Then it is not the case that $x \apt y$, 
> for if it were then we would have $\neg(x=y)$ by irreflexivity.
> Hence by tightness we have $x = y$. <span class="QED"/>

Classically asets are boring, and apartness relations are precisely the complements of equivalence relations.

#
---
#state/develop | #lang/en | #SemBr
