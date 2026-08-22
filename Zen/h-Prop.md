---
aliases:
  - subsingleton
date: 2026-08-06
tags:
  - public
---
[[Type theory MOC]]
# h-Prop

An <dfn>h-prop</dfn> or <dfn>subsingleton</dfn> is a type whose inhabitants are all equal. #m/def/type
That is, a type $\Gamma \vdash X$ is an h-prop iff the fibration
$$
\begin{align*}
\Gamma, x\ y : X \vdash x \equiv y
\end{align*}
$$
has a [[Dependent type theory|section]].
Under [[propositions as some types]], these are the types identified with [[proposition|propositions]].

#
---
#state/develop | #lang/en | #SemBr
