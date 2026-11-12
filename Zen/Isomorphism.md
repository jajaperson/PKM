---
aliases:
  - iso
tags:
  - public
mathLink-blocks:
  P1: 2-out-of-3 property
---
[[Morphism]]
# Isomorphism

An **isomorphism** is a **fully invertible morphism**,
i.e. in a category $\cat C$,  $f \in \cat C(X,Y)$ is an isomorphism iff there exists $f^{-1} \in \cat C(Y,X)$ such that #m/def/cat
$$
\begin{align*}
\id_{X} &= f^{-1} \circ f \\
\id_{Y} &= f \circ f^{-1}
\end{align*}
$$
It is important to note that the inverse must exist in the same category, and hence 
```mermaid
graph LR;
  bijection["bijection (concrete)"]
  mopic["monic and epic"]
  isomorphism ==>|implies| bijection ==>|implies| mopic
```
Consider, for example, a bijective [[Continuity|continuous map]] that is not a [[homeomorphism]].

## Properties

1. <dfn>2-out-of-3 property</dfn>:  If two of $\{f,g,gf\}$ are isomorphisms, then all three are isomorphisms ^P1

> [!check]- Proof
> The [[#^P1]] is obvious when the given isomorphisms are $f,g$.
> In case $f$ and $gf$ are isomorphisms then $g$ is split epic by $gf(gf)^{-1} = 1$,
> and split monic by $f(fg)^{-1}g = f(gf)^{-1} gf f^{-1} = ff^{-1} = 1$.
> The third case is symmetric.
> This completes the proof of the [[#^P1]]. <span class="QED"/>


#
---
#state/tidy | #lang/en | #SemBr
