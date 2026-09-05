---
tags:
  - public
---
[[Symplectic vector space]]
# Standard symplectic space

Let $V = \mathbb{K}^{2n}$ with basis $(x_{1},\dots,x_{n},y_{1},\dots,y_{n})$.
The $2n$-dimensional **standard symplectic space** is $V$ with the [[Symplectic vector space|symplectic form]] $\omega$ defined by #m/def/geoalg 
$$
\begin{align*}
\omega(x_{i},y_{i}) = -\omega(y_{i},x_{i}) &= \delta_{ij} \\
\omega(x_{i},x_{j}) = \omega(y_{i},y_{j}) &= 0
\end{align*}
$$
or in terms of matrices
$$
\begin{align*}
\omega(x, y) = \tp x \begin{bmatrix}
0 & 1_{n} \\
-1_{n} & 0
\end{bmatrix}
y
\end{align*}
$$
Every finite-dimensional symplectic space has a [[Darboux basis]] satisfying the above relations,
hence every finite-dimensional symplectic space is equivalent to $\mathbb{K}^{2n}$.
In the case $n=1$, we get the [[Determinant form]].

#
---
#state/develop | #lang/en | #SemBr
