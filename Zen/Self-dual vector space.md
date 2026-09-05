---
tags:
  - public
aliases:
  - nondegenerate bilinear form
---
[[Bilinear form]]
# Self-dual vector space

A <dfn>self-dual vector space</dfn> is a [[Finite-dimensional vector space|finite-dimensional]] $\mathbb{K}$-[[vector space]] $V$ equipped with a [[bilinear form]] $\langle ?,? \rangle : V \times V \to \mathbb{K}$
and a distinguished element $\omega = \sum_{i} v_{i} \otimes v^i \in V \otimes V$ such that these data are the evaluation and coëvaluation respectively of a [[Duality in a monoidal category|duality]] $V \dashv V$. #m/def/linalg 
Explicitly,

$$
\begin{align*}
\sum_{i} v^i\langle x,v_{i} \rangle = x = \sum_{i}\langle v^i,x \rangle v_{i}
\end{align*}
$$

for any $x \in V$.

## Equivalent characterization

Suppose $V$ is a [[finite-dimensional vector space]] and $\langle ?,? \rangle : V \otimes V \to \mathbb{K}$ is a bilinear form.
Then there exists an $\omega$ making $V$ a self-dual vector space iff $\langle ?,? \rangle$ is [[Bilinear form#^nondegenerate]],
moreover such a $\omega$ is unique.

> [!check]- Proof
> We adopt the [[Einstein summation convention]].
> 
> First suppose there is some $\omega =  v_{i} \otimes v^i$ making $V$ a self-dual vector space.
> Then if $\langle x,V \rangle = 0$ then $x =\langle x,v_{i} \rangle v^i = 0$, so $\langle ?,? \rangle$ is nondegenerate.
> 
> Conversely, suppose $\langle ?,? \rangle$ is nondegenerate.
> Since $V$ is finite-dimensional, there exists a basis $\{ v_{i} \}$,
> which has a [[reciprocal basis]] $\{ v^i \}$ so that $\langle v^i,v_{j} \rangle = \delta^i_{j}$.
> We claim that $\omega = v_{i} \otimes v^i$ makes $V$ self-dual.
> Indeed, for any $x = x^iv_{i} = x_{i}v^i \in V$ we have
> $$
> \begin{align*}
> \langle x,v_{i} \rangle v^i = x_{j} \langle v^j , v_{i} \rangle v^i =  x_{i}v^i = x=x^iv_{i} = x^j \langle v^i, v_{j} \rangle v_{i} = \langle v^i,x \rangle v_{i}
> \end{align*}
> $$
> as required.
> Uniqueness follows from [[Duality in a monoidal category#^uniqueness]]. <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
