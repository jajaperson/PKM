---
date: 2026-09-19
mathLink: $p$-element
tags:
  - public
aliases:
  - $p$-regular
  - $p$-singular
---
[[Group theory MOC]]
# $p$-element

Let $G$ be a [[group]].
Given a [[prime number]] $p$,
an element $x \in G$ is called #m/def/group 

- a <dfn>$p$-element</dfn>, or <dfn>$p$-singular</dfn>, iff $\abs x$ is a power of $p$;
- <dfn>$p$-regular</dfn> iff $p \not\mid \abs x$.

The same terminology may be applied to a [[Conjugation by an element|conjugacy class]].
The sets of $p$-regular and $p$-singular elements are denoted $G_{p}$ and $G_{- p}$. 
Note that if $G$ is a [[finite group]], then by [[Sylow's theorem#^S2]] we have
$$
\begin{align*}
G_{p} = \bigcap_{P \in \opn{Syl}_{p}(G)} P.
\end{align*}
$$

## Jordan decomposition

For every $x \in G$ of finite order,
$$
\begin{align*}
x = x_{p}x_{-p} = x_{p}x_{-p}
\end{align*}
$$
for a unique $x_{p} \in G_{p}$ and $x_{-p} \in G_{-p}$, called the <dfn>$p$-singular</dfn> and <dfn>$p$-regular</dfn> part respectively.

> [!check]- Proof
> Let $x \in G$ be an element of order $p^k r$ where $p \not\mid r$.
> Then [[GCD is a linear combination|Bézout's lemma]] implies $1 = ap^k + br$ for $a b \in \mathbb{Z}$, so that
> $$
> \begin{align*}
> x = x^{ap^k}x^{br},
> \end{align*}
> $$
> where $x^{ap^k}$ is $p$-regular and $x^{br}$ is $p$-singular.
> It is clear these elements commute,
> it only remains to show that this representation is unique.
> Indeed, if $x = x_{p}x_{-p} = x_{p}x_{-p}$ for $x_{p} \in G_{p}$ and $x_{-p}$ in $G_{-p}$, then
> $$
> \begin{align*}
> x \in\langle x_{p}, x_{-p} \rangle  = \langle x_{p} \rangle \times \langle x_{-p} \rangle,
> \end{align*}
> $$
> but since $\abs x = \abs{x_{p}} \abs{x_{-p}}$, it follows $x$ generates this whole group.
> From this it follows follows $x_{-p} = x^{ap^k}$ and $x_{p} = x^{br}$. <span class="QED"/>

## Further terminology

- [[p-regular section]]

## Further results

1. [[Normal subgroup acting on p-regular sections]]

#
---
#state/tidy | #lang/en | #SemBr

[^1]: Note that the identity is always a $p$-element.
