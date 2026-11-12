---
date: 2026-05-03
tags:
  - public
---
[[R-comonoid]]
# Grouplike in a $\mathcal{K}$-monoid

In a [[R-comonoid]] $\mathcal{A}$, the comultiplication can almost never be the diagonal map, since this is not linear.
It can however act diagonally on a subset of elements.
A <dfn>grouplike</dfn> of $\mathcal{A}$ is a _nonzero_ element $x \in \mathcal{A}$ such that $\Delta x = x \otimes x$. #m/def/hopf 

![[grouplike-string.svg#invert|c]]

The set of all grouplikes in $\mathcal{A}$ is denoted $\opn{Gr}\mathcal{A}$.

## Properties

1. Grouplikes are preserved by [[Comonoid morphism|comonoid morphisms]]. ^P1

> [!check]- Proof
> Let $f : \mathcal{A} \to \mathcal{B}$ be a comonoid morphism,
> i.e. $(f \otimes f) \Delta x = \Delta f(x)$.
> It immediately follows that if $\Delta x = x \otimes x$ then $\Delta f(x) = f(x) \otimes f(x)$, which is precisely what [[#^P1]] claims. <span class="QED"/>

If $\mathcal{A}$ is a [[R-bimonoid]], then

1. $\opn{Gr} \mathcal{A}$ is a [[monoid]] under multiplication ^B1
2. $\epsilon(\opn{Gr}\mathcal{A}) = \{ 1 \}$. ^B2
3. The span of $\opn{Gr} \mathcal{A}$ is a subbimonoid isomorphic to the [[monoid ring]] of $\opn{Gr} \mathcal{A}$. ^B3

> [!check]- Proof
> Let $g, h \in \opn{Gr} \mathcal{A}$.
> Then
> $$
> \begin{align*}
> \Delta(gh) = (\Delta g) (\Delta h) = gh \otimes gh
> \end{align*}
> $$
> and clearly $1 \in \opn{Gr} \mathcal{A}$.
> Hence $\opn{Gr}\mathcal{A}$ is a multiplicative submonoid of $\mathcal{A}$, proving [[#^B1]].
> 
> Let $g \in \opn{Gr}\mathcal{A}$.
> Then
> $$
> \begin{align*}
> \epsilon(g)^2 = \sum_{(g)}\epsilon(g_{(1)})\epsilon(g_{(2)}) = \epsilon(g)
> \end{align*}
> $$
> so $\epsilon(g) = 1$, proving [[#^B2]]. 
> 
> [[#^B3]] follows from the above and the [[Monoid ring#Universal property|universal property of the monoid ring]]. <span class="QED"/>

If $\mathcal{A}$ is a [[Hopf algebra]], then

1. $\opn{Gr} \mathcal{A}$ is a [[group]] under multiplication with $g^{-1} = \sigma(g)$. ^H1
2. The span of $\opn{Gr} \mathcal{A}$ is a Hopf subalgebra isomorphic to the [[group ring]], called the [[group subalgebra]]. ^H2

> [!check]- Proof
> Let $g \in \opn{Gr}\mathcal{A}$.
> Then applying [[#^B2]]
> $$
> \begin{align*}
> g \sigma(g) = \sum_{(g)}g_{(1)}\sigma(g_{(2)}) = \epsilon(g) = 1
> \end{align*}
> $$
> and similarly $\sigma(g)g = 1$.
> Together with [[#^B1]] this proves [[#^H1]]. 
> 
> [[#^H2]] follows from [[#^B3]]. <span class="QED"/>

#
---
#state/tidy | #lang/en | #SemBr
