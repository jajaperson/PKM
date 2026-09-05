---
date: 2026-08-30
aliases:
  - Casimir invariant of a Hopf $\mathbb{K}$-algebra
tags:
  - public
---
[[Hopf theory MOC]]
# Casimir invariant of a Hopf $\mathbb{K}$-algebra

Let $\mathcal{H}$ be a finite-dimensional [[Hopf algebra|Hopf $\mathbb{K}$-algebra]] equipped with an [[H-invariant bilinear form|invariant bilinear form]] $B$.
Let $\Red \leq_{\mathcal{H}} {}^\mathrm{ad}\mathcal{H}$ be an $\mathcal{H}$-submodule upon which $B$ is [[Self-dual vector space|nondegenerate]], so that $\omega \in \Red \otimes \Red$ is a coëvaluation.
Then the <dfn>Casimir invariant</dfn>
$$
\begin{align*}
\Omega_{\Red,B} = \mu(\omega)
\end{align*}
$$
is in the centre of $\mathcal{H}$.[^1992] #m/thm/hopf 
In terms of string diagrams,  $\Omega_{\Red,B}$ may be written as

![[casimir-string.svg#invert|c]]

[^1992]: 1992\. [[Sources/@linksCasimirInvariantsHopf1992|Casimir invariants for Hopf algebras]]

> [!check]- Proof
> We adopt the [[Einstein summation convention]].
> 
> In light of [[Centre of a Hopf algebra as H-invariants]], it suffices to show $\Omega :=\Omega_{M,B}$ satisfies
> $$
> \begin{align*}
> x \triangleright \Omega = \epsilon(x)\,\Omega
> \end{align*}
> $$
> for all $x \in \mathcal{H}$.
> Suppose $\omega = v_{i} \otimes v^{i}$.
> Applying [[Adjoint action#^P2]] we have
> $$
> \begin{align*}
> x \triangleright \Omega 
> &= x \triangleright (v^i v_{i})
> = \sum_{(x)}  (x_{(1)} \triangleright v_{i}) (x_{(2)} \triangleright v^i)\\
> &= \sum_{(x)} \langle v^j, x_{(1)} \triangleright v_{i} \rangle \langle x_{(2)} \triangleright v^i, v_{k} \rangle v_{j} v^{k}  \\
> &= \sum_{(x)} \langle v^j, x_{(1)} \triangleright v_{i} \rangle \langle v^i, \sigma(x_{(2)}) \triangleright v_{k} \rangle v_{j} v^{k} \\
> &= \sum_{(x)} \langle v^j , x_{(1)} \triangleright \sigma(x_{(2)}) \triangleright v_{k} \rangle v_{j}v^k \\
> &= \sum_{(x)} \langle v^j, x_{(1)}\sigma(x_{(2)}) \triangleright v_{k} \rangle v_{j}v^k \\
> &= \epsilon(x) \,\langle v^j , v_{k}\rangle v_{j}v^k = \epsilon(x) \, \Omega
> \end{align*}
> $$
> as required. <span class="QED"/>

#
---
#state/develop | #lang/en | #SemBr
