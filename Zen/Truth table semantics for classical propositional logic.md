---
date: 2026-07-27
tags:
  - public
---
[[Propositional logic]]
# Truth table semantics for classical propositional logic

A _classical_ semantics of the [[Formal language of propositional logic]] is in <dfn>truth tables</dfn>.
Namely, each atomic proposition $p$ is assigned to a truth value in $\Omega = \{ \top, \bot \}$ and then we inductively define the truth value of connectives.
For the unary connective we have

| $\phi$ | $\neg \phi$ |
| ------ | ----------- |
| $\top$ | $\bot$      |
| $\bot$ | $\top$      |

and for the binary connectives we have

| $\phi$ | $\psi$ | $\phi \land \psi$ | $\phi \lor \psi$ | $\phi \Rightarrow \psi$ | $\phi \Leftrightarrow \psi$ |
| ------ | ------ | ----------------- | ---------------- | ----------------------- | --------------------------- |
| $\top$ | $\top$ | $\top$            | $\top$           | $\top$                  | $\top$                      |
| $\top$ | $\bot$ | $\bot$            | $\top$           | $\bot$                  | $\bot$                      |
| $\bot$ | $\top$ | $\bot$            | $\top$           | $\top$                  | $\bot$                      |
| $\bot$ | $\bot$ | $\bot$            | $\bot$           | $\top$                  | $\top$                      |

Since every proposition evaluates to $\top$ or $\bot$, these semantics validate the [[Law of excluded middle]] and are thus classical.

## Classification of propositions

Under truth table semantics, we classify a proposition $\phi$ as a

- <dfn>tautology</dfn> iff it is $\top$ under any assignment of its atomic propositions;
- <dfn>contradiction</dfn> iff it is $\bot$ under any assignment of its atomic propositions;
- <dfn>contingent</dfn> iff there are assignments of its atomic propositions yielding distinct truth values;
- <dfn>satisfiable</dfn> iff it is $\top$ under _some_ assignment of its atomic propositions, i.e. either contingent or a tautology.

#
---
#state/tidy | #lang/en | #SemBr
