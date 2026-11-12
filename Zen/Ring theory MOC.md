---
tags:
  - public
aliases:
  - "#m/def/ring"
  - "#m/thm/ring"
---
[[Abstract algebra MOC]]
# Ring theory MOC

[[Category of rings]]

## Objects

The graph below is a non-exhaustive classification of rings


```mermaid
graph TD
    NumField[Number field]:::internal-link
    ACField[Algebraically closed field]:::internal-link
    Field:::internal-link
    NumField --> Field
    ACField --> Field

    Division[Division ring]:::internal-link
    Local[Local ring]:::internal-link
    Field --> Division --> Local --> Dfinite --> Ring
    Dfinite[Dedekind-finite]:::internal-link
    
    Semisimple[Semisimple ring]:::internal-link
    Artinian[Artinian ring]:::internal-link
    Noetherian[Noetherian ring]:::internal-link
    Division --> Semisimple --> Artinian --> Noetherian --> Dfinite
    
    Simple[Simple ring]:::internal-link
    PIR[Principal ideal ring]:::internal-link
    Division --> Simple --> PIR --> Noetherian
    
    Cancellative[Cancellative ring]:::internal-link
    Division --> Cancellative --> Dfinite

    EDomain[Euclidean domain]:::internal-link
    PID[Principal ideal domain]:::internal-link
    Field --> EDomain --> PID --> PIR
    
    Dedekind[Dedekind domain]:::internal-link
    Dedekind --> Noetherian
    Dedekind --> IDomain
    PID --> Dedekind

    UFD[Unique factorization domain]:::internal-link
    GCDDomain[GCD domain]:::internal-link
    IDomain[Integral domain]:::internal-link
    Commutative[Commutative ring]:::internal-link
    IDomain --> Cancellative
    PID --> UFD --> GCDDomain --> IDomain --> Commutative --> Dfinite

    Ring:::internal-link
    Rng:::internal-link
    Rig:::internal-link
    Ring --> Rng
    Ring --> Rig
```

### Examples

- [[Modular arithmetic]]

## Morphisms

- [[Rng homomorphism]], [[Ring homomorphism]]

## Internally

- [[Characteristic]]
- [[Krull dimension]]

### Elements

- [[Unit]], [[Zero-divisor]]
- [[Irreducible element]], [[Prime element]], [[Associate elements]]
- [[Algebraic element]], [[Integral element]]
- [[GCD]]

### Ideals

- [[Ideal]]
- [[Maximal ideal]], [[Prime ideal]]

## Externally

- [[Subrng]], [[Subring]], [[Field extension]]
- [[Ideal]], [[Quotient ring]]


## Related

- [[Module theory MOC]]
- [[Field theory MOC]]
- [[Algebraic number theory MOC]]
- [[Constructive ring theory MOC]]


#
---
#MOC | #state/develop | #lang/en | #SemBr