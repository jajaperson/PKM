---
tags:
  - public
---
[[Cyclotomic field]]
# Prime power cyclotomic field

Consider the [[cyclotomic field]] $K_{m} := \mathbb{Q}(\zeta_{m})$ where $m = p^k$ is a prime power.
Then #m/thm/field 

1. $[K_{m} : \mathbb{Q}] = \phi(m) = p^n - p^{n-1}$. ^P1
2. The [[Discriminant of a number field|discriminant]] $\Delta_{K_{m}:\mathbb{Q}}$ is a power of $p$. ^P2
3. The [[Algebraic integer|ring of integers]] is $\mathcal{O}_{K_{m}} = \mathbb{Z} [\zeta_{m}]$. ^P3
4. $p$ [[Splitting of prime ideals in a number field|totally ramifies]] with $\langle p \rangle = \langle 1-\zeta_{m} \rangle^{\phi(m)}$, and all other primes are inert.

> [!check]- Proof of 1–3.
> [[#^P1]] is just a restatement of [[Euler totient function#^P1]].
> 
> [[#^P2]] follows from [[Cyclotomic field#^P1]] and [[Discriminant of a number field#^EQ1]].
> 
> [[#^P3]] follows from the fact that $\Phi(x+1)$ is [[Eisenstein's criterion|Eisenstein]] at $p$,
> so by [[Annoying index#^P2]], $p$ does not divide the annoying index[^1] and therefore the annoying index must be unity. <span class="QED"/>

See also [[Cyclotomic polynomial#Cyclotomic polynomial for a prime power]].
Many of these results should be considered lemmata which can be generalized, see [[Cyclotomic field#Properties|properties of general cyclotomic fields]].

%%93%%

#
---
#state/develop | #lang/en | #SemBr

[^1]: Note that the annoying index for $\{(\zeta_{m} - 1)^i\}_{i=0}^{\phi(m)}$ is the same as that for $\{\zeta_{m}^i \}_{i=0}^{\phi(m)}$, since these span the same lattice.
