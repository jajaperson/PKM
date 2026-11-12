---
tags:
  - public
---
[[q-analogue]]
# Gaußian binomial coëfficient

The **Guaßian binomial coëfficient** is a [[q-analogue]] of the [[Binomial expansion|binomial coëfficient]],
given by #m/def/num 
$$
\begin{align*}
{n \choose d}_{q} = \prod_{i=0}^{d-1} \frac{q^{n-i}-1}{q^{i+1} - 1}
\end{align*}
$$


> [!code] Mathematica
> The Gaußian binomial coëfficient ${n \choose d}_{q}$ may be generated in [[Wolfram Mathematica]] with `QBinomial[n,d,q]`.

## Quantum binomial expansion

Let $\mathcal{A}$ be a [[K-monoid]], and $x,y \in \mathcal{A}$ be such that $yx = qxy$ for some $q \in \mathbb{K}$.
Then
$$
(x+y)^n = \sum_{k=0}^n {n \choose k}_{q} x^{n-k} y^k
$$

> [!missing]- Proof
> #missing/proof 

#
---
#state/develop | #lang/en | #SemBr
