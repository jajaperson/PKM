---
date: 2026-07-27
tags:
  - public
---
[[Propositional logic]]
# Propositional calculus à la Hilbert

Classical [[propositional logic]] may be axiomatized as a [[Proof system#à la Hilbert|proof system à la Hilbert]] with the following inference rules[^1]

1. tautology: $\phi \vdash \top$
2. explosion: $\bot \vdash \phi$
3. $\lor$-commutativity: $\phi \lor \psi \dashv \vdash \psi \lor \phi$
4. $\land$-commutativity: $\phi \land \psi \dashv \vdash \psi \land \phi$
5. $\lor$-associativity: $[\phi \lor \psi] \lor \delta \dashv \vdash \phi \lor [\psi \lor \phi]$
6. $\land$-associativity: $[\phi \land \psi] \land \delta \dashv \vdash \phi \land [\psi \land \phi]$
7. De Morgan's laws:
    - $\neg[\phi \lor \psi] \dashv \vdash \neg \phi \land \neg \psi$
    - $\neg \phi \lor \neg \psi \dashv\vdash \neg[\phi \land \psi]$
8. double negation: $\neg \neg \phi \dashv\vdash \phi$
9. [[Law of excluded middle|LEM]]: $\top \vdash \phi \lor \neg \phi$
10. non-contradiction: $\phi \land \neg \phi \vdash \bot$
11. contraposition: $\phi \Rightarrow \psi \dashv\vdash \neg \psi \Rightarrow \neg \phi$
12. $\lor$-absorption
    - $\phi \lor (\phi \land \psi) \dashv\vdash \phi$
    - $\phi \lor \phi \dashv \vdash \phi$
    - $\top \vdash \phi \lor \top$
    - $\phi \lor \bot \dashv\vdash \phi$
13. $\land$-absorption
    - $\phi \land (\phi \lor \psi) \dashv\vdash \phi$
    - $\phi \land \phi \dashv \vdash \phi$
    - $\top \vdash \phi \land \top$
    - $\phi \land \bot \vdash \bot$

All of these are justified by the [[Truth table semantics for classical propositional logic]].

#
---
#state/tidy | #lang/en | #SemBr

[^1]: Of course there are many choices as to which logical equivalences are considered “primary.” Those listed here are those students are allowed to use in [[CITS2211]].
