---
date: 2026-09-16
tags:
  - public
---
[[Group ring]]
# Augmentation ideal

Let $G$ be a group and $\mathcal{K}G$ its [[group ring]].
The <dfn>augmentation ideal</dfn> $\mathcal{K}G^+$ is the kernel of the coünit map,
$$
\begin{align*}
\epsilon : \mathcal{ K}G &\to \mathcal{K} \\
\sum_{g \in G}x_{g} g &\mapsto \sum_{g \in G}x_{g}
\end{align*}
$$
and is given by #m/thm/falg 
$$
\begin{align*}
\mathcal{K}G^+ := \ker \epsilon = \Span_{\mathcal{K}}\{ g-1 :\mid: g \in G \}
\end{align*}
$$

> [!check]- Proof
> Let $I = \Span_{\mathcal{K}}\{ g-1 :\mid: g \in G \}$.
> It is clear that $I \leq_{\mathcal{K}} \ker \epsilon$, we show the reverse inclusion.
> Suppose $x = \sum_{g \in G} x_{g}g \in \ker \epsilon$.
> Then
> $$
> \begin{align*}
> x = \sum_{g \in G}x_{g}g - \sum_{g \in G}x_{g} = \sum_{g \in G}x_{g}(g-1) \in I.
> \end{align*}
> $$
> Therefore $\ker \epsilon \leq_{\mathcal{K}} I$ and so the two are equal, as claimed. <span class="QED"/> 

Note $\mathcal{K}G^+$ is automatically a [[Hopf ideal]].

## See also

- [[Quotient group ring]]

#
---
#state/tidy  | #lang/en | #SemBr
