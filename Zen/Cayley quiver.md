---
date: 2026-11-04
tags:
  - public
---
[[Graph theory MOC]]
# Cayley quiver

Let $M$ be a [[magma]] and $J \sube M$ be a subset.
The (right) <dfn>Cayley quiver</dfn> $\Gamma_{M}(J)$ of $S$ with joining set $J$ is a [[quiver]] such that #m/def/graph 

- the vertices of $\Gamma_{M}(J)$ are the elements of $M$;
- the edges $x \to y$ are $\{ z \in J :\mid: y = xz \}$.

Note that we get a $J$-colouring of $\Gamma_{M}(J)$ by considering the inclusion of edge sets back into $J$.

- If $S$ is a [[quasigroup]], then $\Gamma_{M}(J)$ is a [[Graph|digraph]] (i.e. a thin quiver).
- If $S$ is a [[group]] and $J = J^{-1}$ is closed under inversion, then $\Gamma_{M}(J)$ is a [[graph]].

#
---
#state/develop | #lang/en | #SemBr
