---
tags:
  - public
aliases:
  - set-as-category
  - sets-as-categories
---
[[Types of Category]]
# Discrete category

A **discrete category** is a [[gaunt category|gaunt]] [[groupoid]], #m/def/cat
i.e. a category with only identity morphisms.

## Sets as categories

Discrete categories correspond exactly to [[set|sets]]:
For a given set $X$, we may form the <dfn>set-as-category</dfn> $\underline X$ where

- $\underline{X}_{0} = X$;
- $\underline X(a,b) = (a \equiv_{X} b)$.

Moreover, if $f : X \to Y$ is a [[function]] then $\underline f : \underline X \to \underline Y$ is a [[functor]] defined so that for $x \in X$, $\underline f_{0}(x) = f(x)$
and for $\underline f_{1}(p) = f(p)$.


---
#state/tidy | #lang/en | #SemBr 
