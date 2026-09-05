---
mathLink: Module over a $\mathcal{K}$-monoid
tags:
  - public
aliases:
  - A module inherits linear structure from the underlying ring
---
[[Algebra theory MOC]]
# Module over a $\mathcal{K}$-monoid

Let $A$ be a [[R-monoid]] over $\mathbb{K}$.
A (left) $A$-[[module]] is a $\mathcal{K}$-[[module]] $V$ equipped with a [[Multilinear map|bilinear]] map
$$
\begin{align*}
A \times V &\to V \\
(a,v) &\mapsto a \cdot v
\end{align*}
$$
such that

1. $1 \cdot v = v$ for $v \in V$
2. $(ab)\cdot v = a \cdot(b \cdot v)$ for $a,b \in A$, $v \in V$

which is a curried version of a [[Algebra homomorphism|unital algebra homomorphism]]
$$
\begin{align*}
A \to \End_{\mathcal{K}}(V).
\end{align*}
$$
We also call this a **representation** of $A$ carried by $V$.

## Properties and further terminology

- $V$ automatically carries a [[Lie algebra representation]] of the [[commutator]] algebra of $A$ and any [[Lie subalgebra]].
- A [[submodule]] of $V$ is an [[invariant subspace]] under the action of $A$.
- A module is [[Simple module|irreducible]] iff it has no proper nontrivial submodules.
- A module is [[Indecomposable module|indecomposable]] iff it cannot be decomposed into the [[Direct sum of modules|direct sum]] of two nonzero submodules.
- The [[regular representation]] shows that $A$ is a module over itself.

## Explanation

Since a [[R-monoid]] $A$ is itself a ring,
it is possible to form a [[module]] $V$ over $A$.
The action of $\mathbb{K}$ on $A$ and $A$ on $V$ induces an action of $\mathcal{K}$ on $V$,
thus the module $V$ inherits the $\mathcal{K}$-linear structure of the underlying ring $A$.
Therefore $V$ is a $\mathcal{K}$-[[module]]. 

> [!check]- Proof
> Let $\mathbb{1} \in A$ be the identity element of the associative algebra $A$.
> Then a distributive and linear field action is given by
> $$
> \begin{align*}
> (\cdot) : \mathcal{K} \times V &\to V \\
> (\lambda, v) &\mapsto \lambda \mathbb{1} v
> \end{align*}
> $$
> since for any $u,v \in V$ and $\mu,\lambda \in \mathbb{K}$:
> $$
> \begin{align*}
> 1\mathbb{1}v  = v
> \end{align*}
> $$
> satisfying [[Module#^M4]]; 
> $$
> \begin{align*}
> (\mu\lambda) \mathbb{1} v = \mu \mathbb{1} (\lambda \mathbb{1} v)
> \end{align*}
> $$
> satisfying [[Module#^M5]]; 
> $$
> \begin{align*}
> \lambda \mathbb{1} (u + v) = \lambda \mathbb{1} u + \lambda \mathbb{1}v
> \end{align*}
> $$
> satisfying [[Module#^M6]]; and
> $$
> \begin{align*}
> (\mu+\lambda)\mathbb{1} v = \mu \mathbb{1} v + \lambda \mathbb{1}v
> \end{align*}
> $$
> satisfying [[Module#^M7]].
> <span class="QED"/>


## See also

- [[Module over a Lie algebra]]
- [[Module over a group]]

#
---
#state/tidy | #lang/en | #SemBr
