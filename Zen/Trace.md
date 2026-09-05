---
tags:
  - public
---
[[Linear algebra MOC]]
# Trace

The **trace** $\Tr T$ of a linear endomorphism $T : V \to V$ is the sum of its [[Eigenvectors, eigenvalues, and eigenspaces|eigenvalues]] counted with (algebraic) multiplicity. #m/def/linalg 
This corresponds to the sum of main diagonal entries in any basis.

## Properties

1. If $\mathbf{A}$ is nilpotent, $\Tr \mathbf{A} = 0$. ^P1
2. The trace of a product is invariant under cyclic permutation of factors, e.g. $\Tr(ABC) = \Tr(BCA)$. ^P2
3. $\Tr \mathbf{T}^{-1}\mathbf{A}\mathbf{T} = \Tr \mathbf{A}$ for invertible $\mathbf{T}$ ^P3

#
---
#state/develop | #lang/en | #SemBr
