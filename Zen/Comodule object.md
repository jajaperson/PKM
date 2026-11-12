---
date: 2026-09-25
tags:
  - public
---
[[Monoidal internalization]]
# Comodule object

Let $\cat C$ be a [[monoidal category]] and $\mathcal{A}$ be a [[Comonoid object|comonoid]].
A (right) $\mathcal{A}$-<dfn>comodule</dfn> is a $\mathcal{A}$-[[Module object|module]] in the [[opposite category]] $\op{\cat C}$, #m/def/cat 
consisting of the data
$$
\begin{align*}
\Red \xrightarrow{\gamma} \Red \otimes \mathcal{A}
\end{align*}
$$
where $\gamma$ is called the <dfn>coäction</dfn>,
compatible with coünitality

![[comodule-1-string.svg#invert|c]]

and comultiplication

![[comodule-2-string.svg#invert|c]]

## Higher coäctions

We define higher coäctions by

$$
\begin{align*}
\gamma_{n} := (1 \otimes \Delta_{n}) \circ \gamma : \Red \to \Red \otimes \mathcal{A}^{\otimes n}
\end{align*}
$$

where $\Delta_{n}$ denotes [[Comonoid object#Higher comultiplications|higher comultiplication]].

#
---
#state/develop | #lang/en | #SemBr
