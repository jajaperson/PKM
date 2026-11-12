---
date: 2026-08-30
tags:
  - public
aliases:
  - duality
  - pivotal
  - rigid
  - autonomous
mathLink-blocks:
  uniqueness: uniqueness of duals
---
[[Monoidal category]]
# Duality in a monoidal category

Let $X$ and $Y$ be objects in a [[monoidal category]] $\cat C$.
A <dfn>duality</dfn> $Y \dashv X$ consists of morphisms
$$
\begin{align*}
\mathrm{ev} &: Y \otimes X \to \mathbb{1} \\
\mathrm{coëv} &: \mathbb{1} \to X \otimes Y
\end{align*}
$$
called <dfn>evaluation</dfn> and <dfn>coëvaluation</dfn>
satisfying the <dfn>zigzag identities</dfn>
$$
\begin{align*}
(Y \otimes \mathrm{coëv}) \circ \alpha^{-1} _{YXY} \circ (\mathrm{ev} \otimes Y) 
&= \rho_{Y} \circ \lambda^{-1}_{Y} \\
(\mathrm{coëv} \otimes X) \circ \alpha_{XYX} \circ (X \otimes \mathrm{ev}) &= \lambda_{X} \circ \rho_{X}^{-1}
\end{align*}
$$

> [!tip]- String diagrams
> Representing $X$ as strings going upwards, $Y$ as strings going dowards, 
> evaluation as a cap and coëvaluation as a cup,
> the zigzag identities become
> 
> ![[zigzag-1-string.svg#invert|c]]
> 
> and
> 
> ![[zigzag-2-string.svg#invert|c]]
> 
> hence the name

$Y$ is thence called a <dfn>left dual</dfn> of $X$ and $X$ a <dfn>right dual</dfn> of $Y$.[^1]
An object with a left or right dual is called dualizable.
Left and right duals are unique up to unique isomorphism, thus one sometimes speak of _the_ left dual $X^* = Y$ or _the_ right dual ${}^*Y = X$. ^uniqueness


> [!check]- Proof of uniqueness
> We prove the left case, the left case is symmetrical.
> Suppose $Y \dashv X$ with the string diagrammatic notation given above but also $\Red \dashv X$
> so that
> 
> ![[zigzag-1-alt-string.svg#invert|c]]
> 
> and
> 
> ![[zigzag-2-alt-string.svg#invert|c]]
> 
> Letting
> 
> ![[unique-dual-proof-1.svg#invert|c]]
> 
> and
> 
> ![[unique-dual-proof-2.svg#invert|c]]
> 
> we have
> 
> ![[unique-dual-proof-3.svg#invert|c]]
> 
> i.e. $\psi\varphi = 1_{\Red}$. 
> A symmetric argument shows $\varphi \psi = 1_{Y}$,
> whence $\varphi$ is an isomorphism.
> Moreover, $\varphi$ is uniquely determined by the compatibility conditions
> 
> ![[unique-dual-proof-5.svg#invert|c]]
> 
> and
> 
> ![[unique-dual-proof-6.svg#invert|c]]
> 
> since the zigzag identities give precisely $\varphi' = \psi^{-1}$ and thus by uniqueness of inverses $\varphi = \varphi'$. <span class="QED"/>

One also calles an object _a_ left or right dual if it has a right or left dual respectively.
A monoidal category $\cat C$ is called

- <dfn>left rigid</dfn> iff every object $X$ has a canonical left dual $X^*$;
- <dfn>right rigid</dfn> iff every object $X$ has a canonical right dual ${}^*X$;
- <dfn>autonomous</dfn> iff it is both left and right rigid;
- <dfn>pivotal</dfn> iff there is a [[natural isomorphism]] $?^* \simeq {}^*?$, with the functorial action [[#Functoriality|defined below]].

## Functoriality

If $\Red$ and $\Blue$ are right duals, and $f : \Red \to \Blue$ is a morphism,
we can define the left dual $f^* : \Blue ^* \to \Red^*$.

![[adjoint-map-string.svg|c]]

Moreover if $\cat C$, the left dual of $\Red \otimes \Blue$ is naturally isomorphic to $\Blue^* \otimes \Red^*$,
where evaluation and coëvaluation are

![[tensor-cap-cup-string.svg#invert|c]]

respectively.

## See also

- [[Adjunction]] in a 2-category, which generalizes this phenomenon.

#
---
#state/tidy | #lang/en | #SemBr

[^1]: Caveat emptor, the conventions for notation and terminology vary a lot here.
    We have chosen our left and right duals to be consistent with left and right adjoints,
    and the asterisk is placed to be on the inside of evaluation $X^* \otimes X \to \mathbb{1}$ and outside of coëvaluation $\mathbb{1} \to X \otimes X^*$.
