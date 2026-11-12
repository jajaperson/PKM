---
tags:
  - public
---
[[Ring]]
# Idempotent

An **idempotent** $e \in R$ of a ring $R$ is an element satisfying $(e)^2 = e$. #m/def/ring

## Further terminology

- $1$ and $0$ are idempotents, called <dfn>trivial</dfn>.
- For any such $e$, we automatically have
    $$
    \begin{align*}
    (1-e)^2 = 1 - 2e + e^2 = 1 - e.
    \end{align*}
    $$
    We call $1-e$ the <dfn>complementary idempotent</dfn> of $e$.
- Idempotents $e,f$ are called <dfn>orthogonal</dfn> iff $ef = 0$.
    Thus, in particular, $e$ and $1-e$ are orthogonal idempotents.
    As a result, nontrivial idempotents are [[Zero-divisor|zero-divisors]].

## Effect on modules

Let $e \in R$ be an idempotent.
Then if $f : V \to W$ is a (left) $R$-[[module homomorphism|morphism]], then $f(eV) \sube eW$.
Thus left multiplication by $e$ forms an [[Functor|endofunctor]] on [[Category of left modules]], equipped with [[Natural transformation|natural transformations]] from and to the identity endofunctor for projection and inclusion.

![[idempotent-module-endofunctor.svg#invert|c|https://q.uiver.app/#q=WzAsNixbMCwwLCJWIl0sWzAsMiwiVyJdLFsyLDAsImVWIl0sWzIsMiwiZVciXSxbNCwwLCJWIl0sWzQsMiwiVyJdLFswLDEsImYiLDJdLFsyLDMsImYiLDFdLFsxLDMsImV7P30iLDIseyJzdHlsZSI6eyJoZWFkIjp7Im5hbWUiOiJlcGkifX19XSxbMCwyLCJlez99IiwwLHsic3R5bGUiOnsiaGVhZCI6eyJuYW1lIjoiZXBpIn19fV0sWzMsNSwiIiwxLHsic3R5bGUiOnsidGFpbCI6eyJuYW1lIjoiaG9vayIsInNpZGUiOiJ0b3AifX19XSxbMiw0LCIiLDEseyJzdHlsZSI6eyJ0YWlsIjp7Im5hbWUiOiJob29rIiwic2lkZSI6InRvcCJ9fX1dLFs0LDUsImYiXV0=]]

Moreover in [[Category of abelian groups]] we have a [[natural isomorphism]]

![[idempotent-hom-iso.svg#invert|c|https://q.uiver.app/#q=WzAsNCxbMCwwLCJcXGxNb2R7Un0oUmUsVikiXSxbMCwyLCJcXGxNb2R7Un0oUmUsVykiXSxbMiwwLCJlViJdLFsyLDIsImVXIl0sWzAsMiwiXFxsYW1iZGFfViIsMCx7Im9mZnNldCI6LTF9XSxbMSwzLCJcXGxhbWJkYV9XIiwwLHsib2Zmc2V0IjotMX1dLFsyLDMsImYiXSxbMCwxLCJmXyoiLDJdLFsyLDAsIiIsMSx7Im9mZnNldCI6LTF9XSxbMywxLCIiLDAseyJvZmZzZXQiOi0xfV1d]]

where for $g \in \lMod R(Re,V)$ we have $\lambda_{V}(g) = g(e)$.

> [!check]- Proof
> The functoriality follows from $f(eV) = ef(V) \sube eW$, and the first diagram commutes by the fact $V$ and $W$ are left $R$-modules.
> 
> To see that $\lambda_{V}$ has the correct codomain, note that for $g : Re \to eV$ we have $eg(e) = g(e^2) = g(e)$.
> Clearly $\lambda_{V}$ is a [[group homomorphism]].
> Also, $\lambda_{V}$ is a [[group monomorphism]], because if $g(e) = g'(e)$ then $g(re) = rg(e) = rg'(e) = g'(re)$ for any $r \in R$.
> To see that it is a [[group epimorphism]], let $ev \in eV$.
> Then we can define $g : Re \to V : re \mapsto rev$, wherefore $\lambda_{V}(g) = g(e) = e^2 v = ev$.
> 
> Finally, naturality follows from the fact $f \lambda_{V}(g) = fg(e)  = \lambda_{W}f_{*}g$. <span class="QED"/>


The case when $V = Re$ gives a ring antiïsomorphism
$$
\begin{align*}
\lambda_{Re} : \op{\End_{R}(Re)} \cong eRe
\end{align*}
$$

> [!check]- Proof
> To see that $\lambda_{Re}$ is a ring antiïsomorphism, let $g, h \in \End_{R}(Re)$.
> Then
> $$
> \begin{align*}
> \lambda_{Re}(gh) = gh(e) = gh(e^2) = g(h(e)e)= h(e)g(e) = \lambda_{Re}(h)\lambda_{Re}(g)
> \end{align*}
> $$
> as required. <span class="QED"/>


## Properties

- [[An idempotent unit is 1]]

## See also

- [[Peirce decomposition]]

#
---
#state/tidy | #lang/en | #SemBr
