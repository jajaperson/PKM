---
date: 2026-09-04
tags:
  - public
---
[[Module theory MOC]]
# Cyclic module

Let $R$ be a ring. 
A (left) module $V$ over $R$ is <dfn>cyclic</dfn> iff it is [[finitely generated module|finitely generated]] by a single generator $v \in V$, i.e. #m/def/module 
$$
\begin{align*}
V = \langle v \rangle
\end{align*}
$$
for some $v \in V$. 
As an immediate consequence, the multiplication map
$$
\begin{align*}
\lambda : R &\twoheadrightarrow V \\
r &\mapsto rv
\end{align*}
$$
is an $R$-[[Module epimorphism|epimorphism]] with kernel [[Annihilator ideal|$\lAnn R V$]],
so $V$ by the [[Module isomorphism theorems#First isomorphism theorem]], $V$ is isomorphic to a quotient module of $R$.


#
---
#state/tidy | #lang/en | #SemBr
