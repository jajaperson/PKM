---
date: 2026-08-22
aliases:
  - LEM
tags:
  - public
---
[[Logic MOC]]
# Law of excluded middle

The <dfn>law of excluded middle</dfn> (<dfn>LEM</dfn>) is the statement that for any [[proposition]] $P$, $P \lor \neg P$.
This is accepted in [[classical logic]] but rejected in [[constructive logic]],
although there are also [[intermediate logic|intermediate logics]] which accept a weaker form of LEM.
Moreover, even in neutral logics one can typically show
$$
\begin{align*}
\neg \neg(P \lor \neg P).
\end{align*}
$$

> [!check]- Informal proof
> Let $P$ be a proposition.
> Suppose towards contradiction that $\neg(P \lor \neg P)$.
> Then $\neg P$ holds, for if $P$ held this would contradict $\neg (P \lor \neg P)$.
> Therefore $\neg P$ and $\neg (P \lor \neg P)$, which is absurd.
> Therefore $\neg \neg (P \lor \neg P)$. <span class="QED"/>

## Formal statement

- In [[propositional logic]] we have the axiom schema $P \lor \neg P$.
- Under [[propositions as some types]] in [[type theory]] we have $\forall (P : \mathrm{Prop}) \to P \uplus \neg P$.

## Further terminology

- A proposition for which LEM holds at the individual level is called [[decidable proposition|decidable]]. 
  It follows from above that no proposition can be shown to be undecidable internally.
- [[Double negation elimination|DNE]] is equivalent to LEM, where one direction follows from the above proof.

## Criticisms

One good reason to avoid the LEM is that it tends to destroy the [[computational content of proofs]].
The following [[Brouwerian counterexample]] is taken from [[Sources/@mandelkernConstructiveRealProjective2016|A constructive real projective plane]].

> If, on the plane $\mathbb{R}^2$, we have a proof of the statement 
> “Given any point $P$ and any line $\ell$, either $P$ lies on $\ell$, or $P$ lies outside $\ell$,”
> then we have a method that will either prove the [[Goldbach conjecture]], or construct a counterexample.

> [!check]- Proof
> Define $(a_{n})_{n \geq 2}$ by finite routine to be
> $$
> \begin{align*}
> a_{n} = \begin{cases}
> 0 & \text{$n$ is the sum of two primes}, \\
> 1 & \text{$n$ otherwise}.
> \end{cases}
> \end{align*}
> $$
> Then apply the statement to the point $\left( 0 , \sum_{n=2}^\infty a_{n} / n^2 \right)$ and $\ell$ being the $x$-axis.
> If $P \in \ell$, then we have proved the Goldbach conjecture.
> If $P \notin \ell$, we have constructed a counterexample. <span class="QED"/>


#
---
#state/develop | #lang/en | #SemBr
