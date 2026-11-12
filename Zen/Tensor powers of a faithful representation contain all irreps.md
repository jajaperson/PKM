---
tags:
  - public
---
[[Faithful representation]]
# Tensor powers of a faithful representation contain all irreps

Let $\Gamma : G \hookrightarrow \Vect_{\mathbb{C}}$ be a [[faithful representation]].
Then every [[irrep]] $\Gamma^{(\mu)}$ is contained in the direct sum decomposition of $\Gamma^{\otimes n}$ for some $n \in \mathbb{N}$. #m/thm/rep


> [!check]- Proof
> Let $\psi \in \opn Z(\mathbb{C}[G])$ be the character afforded by $\Gamma$.
> Let $\{ \chi^{(\mu)} \}_{\mu=1}^r$ be the [[Group character|irreducible characters]] of $G$ over $\mathbb{C}$, and let
> $$
> \begin{align*}
> \gamma_{n,\mu} = (\chi^{(\mu)} | \psi^n) = \frac{1}{\abs G} \sum_{g \in G} \overline{\chi^{(\mu)}(g)} \psi(g)^n
> \end{align*}
> $$
> where by [[orthonormality of irreducible characters]] we have
> $$
> \begin{align*}
> \psi(g)^n = \sum_{\mu=1}^r \gamma_{n,\mu} \chi^{(\mu)}(g).
> \end{align*}
> $$
> Thus if $\psi^n$ does not contain some $\chi^{(\mu)}$ for any $n \in \mathbb{N}_{0}$, we have
> $$
> \begin{align*}
> 0 = \sum_{n=1}^\infty \abs G \gamma_{n,\mu}x^n =\sum_{g \in G} \overline{\chi^{(\mu)}(g)} \sum_{n=1}^\infty (\psi(g)x)^n.
> \end{align*}
> $$
> For sufficiently small $\abs x \ll 1$, the geometric series on the right converges so
> $$
> \begin{align*}
> 0 = \sum_{g \in G} \frac{\overline{\chi^{(\mu)}(g)}}{1-\psi(g)x} = \sum_{g \in G} \frac{\overline{\chi^{(\mu)}(g)} \psi(g)^{-1}}{\psi(g)^{-1} - x}
> \end{align*}
> $$
> Now since $\Gamma$ is faithful, it follows that $\psi(g) = \psi(1)$ iff $g = 1$,
> whence $1 / (\psi(1)^{-1} -x)$ is linearly independent from $1 / (\psi(g)^{-1} -x)$ for $g \neq 1$ (see [[Lower bound on the dimension of the field of rational functions]])
> a contradiction.
> Therefore for every irrep $\Gamma^{(\mu)}$,
> $\gamma_{n,\mu} \neq 0$ for some $n$.


#
---
#state/develop | #lang/en | #SemBr
