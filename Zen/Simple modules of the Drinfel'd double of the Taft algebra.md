---
date: 2026-09-03
tags:
  - public
mathLink: Simple modules of $\mathcal{D}_n(q)$
---
[[Drinfel'd double of the Taft algebra]]
# Simple modules of $\mathcal{D}_n(q)$

Let $\mathcal{D}_{n}(q)$ be the [[Drinfel'd double of the Taft algebra]].
The non-isomorphic [[Simple module|simple modules]] $V(\ell, r)$ for $\mathcal{D}_{n}(q)$ are indexed by pairs $(\ell,r)$ where $1 \leq \ell \leq n$ is an integer and $r \in \mathbb{Z} / n \mathbb{Z}$.
Here, $V(\ell, r)$ is an $\ell$-dimensional $\mathbb{K}$-space with basis $\{ v_{0}, \dots, v_{\ell-1} \}$
and $\mathcal{D}_{n}$-action defined by[^2000] #m/thm/hopf 
$$
\begin{align*}
a v_{i} &= v_{i+1},
&
d v_{i} &= \alpha_{i}(\ell)v_{i-1} 
,
\\
bv_{i} &= q^{r + i}v_{i},
&
cv_{i} &= q^{1+i-r-\ell}v_{i}
\end{align*}
$$
for $i = 0, \dots, \ell - 1$, where $v_{-1}= v_{\ell} = 0$ and[^1]
$$
\begin{align*}
\alpha_{i}(\ell)
&= (i)_{q} (1-q^{i-\ell}) = \frac{(q^i-1)(1-q^{i-\ell})}{q-1}.
\end{align*}
$$

[^1]: See [[q-analogue]].

[^2000]: 2000\. [[Sources/@chenIrreducibleRepresentationsClass2000|Irreducible representations of a class of quantum doubles]]. 

## Tensor products

The [[Tensor product H-module|tensor product]] $V(\ell,r) \otimes V(\ell',r')$ is completely reducible iff $\ell + \ell' \leq n - 1$, in which case it has decomposition^[Ibid., theorem 3.1]
$$
\begin{align*}
\bigoplus_{i=0}^{\min\{\ell,\ell'\}-1} V(\ell + \ell' -1  - 2i, r + r' + i).
\end{align*}
$$

Let $P(\ell,r)$ denote the [[Projective indecomposable modules of the Drinfel'd double of the Taft algebra|projective indecomposable cover]] of $V(\ell,r)$.
When $\ell +j \ell' \geq n$, the tensor product $V(\ell,r) \otimes V(\ell',r')$ has [[Krull-Remak-Schmidt theorem|Remak decomposition]] decomposition[^2017]
$$
\begin{align*}
\bigoplus_{i=\left\lfloor  \frac{\ell+\ell'-n}{2}  \right\rfloor}^{\ell+\ell'-n-1} P(\ell+\ell'-1-2i, r + r' + i)
\oplus
\bigoplus_{i=\ell+\ell'-n}^{\min\{\ell,\ell'\}-1} V(\ell+\ell'-1-2i, r+r'+i)
\end{align*}
$$

[^2017]: 2017\. [[Sources/@chenIndecomposableDecompositionTensor2017|Indecomposable decomposition of tensor products of modules over Drinfeld doubles of Taft algebras]]

If instead we care about the [[Jordan-Hölder theorem|Jordan-Hölder decomposition]], we can use the fact
$$
\begin{align*}
[P(\ell,r)] = 2[V(\ell,r)] + 2[V(n-\ell, r + \ell )] \in \mathrm{G}_{0}\mathcal{D}_{n}(q)
\end{align*}
$$
to get
$$
\begin{align*}
2\left( \sum_{i=0}^{\left\lfloor  \frac{\ell+\ell'-n-1}{2}  \right\rfloor} [V(\ell+\ell' -n-1-2i, r + r' + i)] + \sum_{i= \left\lfloor  \frac{\ell+\ell'-n}{2} \right\rfloor}^{\ell + \ell' - n - 1} [V(\ell+\ell'-1-2i, r+r'+i)]  \right)
\\
+ \sum_{i=\ell+\ell'-n}^{\min \{ \ell,\ell' \}-1} [V(\ell+\ell'-1-2i,r+r'+i)]
\end{align*}
$$

> [!check]- Proof of Jordan-Hölder decomposition
> The projective part has Jordan-Hölder decomposition
> $$
> \begin{align*}
> 2 \sum_{i=\left\lfloor  \frac{\ell+\ell'-n}{2}  \right\rfloor}^{\ell+\ell'-n-1} [V(\ell+\ell'-1-2i,r+r'+i)]
> + 2 \sum_{i=\left\lfloor  \frac{\ell+\ell'-n}{2}  \right\rfloor}^{\ell+\ell'-n-1}  [V(n-\ell-\ell'+1+2i,\ell+\ell' -1 + r+r'-i)] 
> \end{align*}
> $$
> Next we reïndex the second sum by $i \leftarrow \ell + \ell - n - 1 - i$.
> The lower bound becomes $0$, the upper bound becomes
> $$
> \begin{align*}
> \ell + \ell' - n -1 - \left\lfloor \frac{\ell+\ell'-n}{2} \right\rfloor
> &= \begin{cases}
> \frac{\ell + \ell' - n}{2} - 1 & \ell+\ell'-n \equiv_{2} 0 \\
> \frac{\ell+\ell'-n-1}{2} & \ell+\ell'-n \equiv_{2} 1
> \end{cases}
> = \left\lfloor \frac{\ell+\ell'-n-1}{2} \right\rfloor
> \end{align*}
> $$
> and the terms become
> $$
> \begin{align*}
> P(\ell +\ell'-n-2i, r+r'+i)
> \end{align*}
> $$
> giving the above sum. <span class="QED"/>



## Central character

Consider the [[Drinfel'd double of the Taft algebra#Central elements|central elements]]  $z, \Omega \in \opn Z (\mathcal{D_{n}}(q))$. 
We have

$$
\begin{align*}
z_{V(\ell,r)} &= q^{2r + \ell - 1} ; 
&
\Omega_{V(\ell,r)} &=  \frac{q^{-r}+q^{-r-\ell}}{q-1}.
\end{align*}
$$

> [!check]- Calculation
> For a basis vector $v_{i}$ we have
> $$
> \begin{align*}
> zv_{i} = bc^{-1}v_{i} = q^{r+\ell-i-1}bv_{i} = q^{2r+\ell-1}
> \end{align*}
> $$
> and
> $$
> \begin{align*}
> \Omega v_{i} 
> &= b^{-1}adv_{i} + \frac{b^{-1}}{q-1}v_{i} + \frac{q^{-1}c}{q-1}v_{i} \\
> &= \alpha_{i}(\ell)b^{-1}av_{i-1} + \frac{q^{-r-i} + q^{i-r-\ell}}{q-1}v_{i} \\
> &= \alpha_{i}(\ell)b^{-1}v_{i} + \frac{q^{-r-i} + q^{i-r-\ell}}{q-1}v_{i} \\
> &= \frac{(q^i-1)(1-q^{i-\ell})q^{-r-i} + q^{-r-i} + q^{i-r-\ell}}{q-1}v_{i} \\
> &= \frac{q^{-r} - \cancel{ q^{i-r-\ell}  }- \cancel{ q^{-r-i} } + q^{-r-\ell} + \cancel{ q^{-r-i} } + \cancel{ q^{i-r-\ell} }}{q-1}v_{i} \\
> &= \frac{q^{-r}(1+q^{-\ell})}{q-1}v_{i}
> \end{align*}
> $$
> as claimed. <span class="QED"/>

Note $V(\ell,r)$ and $V(n-\ell, \ell+r)$ are acted upon the same by $z$ and the same by $\Omega$, since
$$
\begin{align*}
z_{V(n-\ell, \ell+r)} = q^{2(\ell+r)+n-\ell-1} &= q^{2r+\ell-1} = z_{V(\ell,r)}, \\
\Omega_{V(n-\ell,\ell+r)} = \frac{q^{-\ell-r} + q^{-\ell-r-n+\ell}}{q-1} &= \frac{q^{-r} + q^{-r-\ell}}{q-1} = \Omega_{V(\ell,r)}.
\end{align*}
$$

## Annihilator

Let $P_{\ell,r}(x)$ be the [[characteristic polynomial]] of $b_{V(\ell,r)} \in \End_{\mathbb{K}}V(\ell,r)$, so
$$
\begin{align*}
P_{\ell,r}(x) = \prod_{i=0}^{\ell - 1}(x-q^{r+i}).
\end{align*}
$$
Since the eigenvalues of $b_{V(\ell,r)}$ are pairwise distinct, this is in fact the [[Algebraic element|minimal polynomial]] of $b_{V(\ell ,r)}$.
Then the ideal with presentation
$$
\begin{align*}
I_{\ell,r} = \left\langle P_{\ell,r}(b), z - q^{2r+\ell-1}, \Omega - \frac{q^{-r}+q^{-r-\ell}}{q-1} \right\rangle 
\end{align*}
$$
is the [[annihilator ideal]] of $V(\ell,r)$, and in fact
$$
\begin{align*}
\mathcal{D}_{n}(q) / I_{\ell,r} \cong \End_{\mathbb{K}}V(\ell,r)
\end{align*}
$$
as [[K-monoid|$\mathbb{K}$-monoids]].

> [!check]- Proof
> Let $\mathcal{A} = \mathcal{D}_{n}(q) / I_{\ell,r}$, 
> denote the corresponding [[congruence relation]] on $\mathcal{D}_{n}(q)$ by $(\equiv)$
> and denote the congruence class of $x \in \mathcal{D}_{n}(q)$ as $[x] = x + I_{\ell,r} \in \mathcal{A}$.
> Since $\mathbb{K}$ is a [[splitting field]] for $\mathcal{D}_{n}(q)$, the representation $\mathcal{D}_{n}(q) \to \End_{\mathbb{K}} V(\ell,r)$ afforded by $V(\ell,r)$ is surjective.
> By the [[Rank-nullity theorem]], it therefore suffices to show that $\dim_{\mathbb{K}} \mathcal{A} \leq \ell^2$.
> 
> Consider the [[Lagrange interpolation|Lagrange polynomials]] 
> $$
> \begin{align*}
> L_{i}(x) &= \prod_{\substack{0\leq k<\ell \\ k \neq i}} \frac{x-q^{r+k}}{q^{r+i} - q^{r+k}} \in \mathbb{K}[x], 
> & i = 0,\dots,\ell-1
> \end{align*}
> $$
> for the eigenvalues of $b_{V}$, and let $e_{i} := L_{i}(b)$.
> Then $L_{i}(x)^2 - L_{i}(x)$ annihilates all the eigenvalues of $b_{V}$, since
> $$
> \begin{align*}
> L_{i}(q^{r+j})^2 - L_{i}(q^{r+j}) = \delta_{ij}^2 - \delta_{ij} = 0,
> \end{align*}
> $$
> so $P_{\ell,r}(x) \mid L_{i}(x)^2 - L_{i}(x)$ and thus $e_{i}^2 \equiv e_{i}$.
> By [[Lagrange interpolation#^P1]] we have $\sum_{i = 0}^\ell e_{i} = 1$, and clearly $e_{i}e_{j} \equiv \delta_{ij}$.
> Therefore $e_{0},\dots,e_{\ell-1}$ form a complete system of orthogonal [[Idempotent|idempotents]] in $\mathcal{A}$.
> Now on the one hand, $be_{i} \equiv q^{r+i}e_{i}$ since $(b-q^{r+i})e_{i} \propto P_{\ell,r}(b)$,
> and on the other hand, if $x \in \mathcal{D}_{n}(q)$ such that $bx \equiv q^{r+i}x$, then $b e_{i}x \equiv bx$ and thus $x \equiv e_{i}x$.
> Thus we have
> $$
> \begin{align*}
> \mathcal{A} &= \bigoplus _{i=0}^{\ell-1} e_{i} \mathcal{A},
> &
> e_{i}\mathcal{A} &= \{ x \in \mathcal{A} :\mid: b x = q^{r+i}x \}.
> \end{align*}
> $$
> From this characterization, it is clear that $ae_{i} \equiv e_{i+j}ae_{i}$ and $de_{i} = e_{i-1}de_{i}$ where we let $e_{-1} = e_{\ell} = 0$.
> In fact,
> $$
> \begin{align*}
> \mathcal{A} = \langle [e_{i}], [ae_{i}], [de_{i}] \rangle_{i=0}^\ell 
> \end{align*}
> $$
> as a [[K-monoid]], since
> $$
> \begin{align*}
> a &= \sum_{i=0}^{\ell-1} a e_{i}, &
> b &\equiv \sum_{i=0}^{\ell-1} q^{r+i}e_{i}, \\
> d &= \sum_{i=0}^{\ell-1} de_{i}, &
> c &\equiv q^{1-2r-\ell}b.
> \end{align*}
> $$
> Thus $\mathcal{A}$ has a presentation as a [[quiver with relations]], where the quiver is
> 
> ![[quiver-with-relations-0.svg#invert|c|https://q.uiver.app/#q=WzAsNCxbMCwwLCIwIl0sWzIsMCwiMSJdLFs0LDAsIlxcZWxsLTIiXSxbNiwwLCJcXGVsbC0xIl0sWzAsMSwiYWVfMCIsMCx7Im9mZnNldCI6LTF9XSxbMSwyLCIiLDAseyJzdHlsZSI6eyJib2R5Ijp7Im5hbWUiOiJkb3R0ZWQifSwiaGVhZCI6eyJuYW1lIjoibm9uZSJ9fX1dLFsyLDMsImFlX3tcXGVsbC0yfSIsMCx7Im9mZnNldCI6LTF9XSxbMywyLCJkZV97XFxlbGwtMX0iLDAseyJvZmZzZXQiOi0xfV0sWzEsMCwiZGVfMSIsMCx7Im9mZnNldCI6LTF9XV0=]]
> 
> Applying the relation involving $\Omega$ gives $[de_{i+1}ae_{i}] \propto  [e_{i}]$ and $[ae_{i-1}de_{i}] \propto [e_{i}]$.
> Thus any path from $i$ to $j$ in the above quiver yields the same element of $\mathcal{A}$ up to scaling,
> which is to say $e_{i}\mathcal{A}e_{j}$ has dimension at most one for each $i,j = 0, \dots, \ell-1$.
> Therefore $\dim_{\mathbb{K}} \mathcal{A} \leq \ell^2$, which was to be shown. <span class="QED"/>


#
---
#state/tidy  | #lang/en | #SemBr
