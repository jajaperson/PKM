---
date: 2026-05-13
aliases:
  - Hopf monoid
mathLink-blocks:
  antipous: antipous law
tags:
  - public
---
[[Monoidal internalization]]
# Hopf monoid object

A <dfn>Hopf monoid</dfn> $\mathcal{H}$ in a [[symmetric monoidal category]] $\cat C$ is a [[Bimonoid object|bimonoid]] with the additional structure of an <dfn>antipous</dfn>,[^1] 
an endomorphism $\sigma : \mathcal{H} \to \mathcal{H}$ for which #m/def/cat

![[antipodal-string.svg#invert|c]]

^antipous

holds.
The antipous law states precisely that the antipous is the [[Convolution monoid|convolution]]-inverse of the identity map,
whence such a map is unique when it exists.
In a [[cartesian category]] the antipous law is equivalent to the inverse law of a [[group object]], 
so that Hopf monoids are naturally viewed as a generalization of groups.

## See also

- [[Hopf algebra]]

#
---
#state/tidy | #lang/en | #SemBr

[^1]: Antipous (Gk. <em class="ling">ἀντίπους</em>) is the singular of the more common plural _antipodes_ (Gk. <em class="ling">ᾰ̓ντῐ́ποδες</em>), although many authors use the back-formation _antipode_.
