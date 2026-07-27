---
tags:
  - public
---
[[Propositional logic]]
# Formal language of propositional logic

In these notes, we will use the following symbols for the propositional calculus.
Note some of these might not exist, depending on the logic used.

| Precedence | Natural language | Name                | Symbol                |
| ---------- | ---------------- | ------------------- | --------------------- |
| 1          | not $p$          | negation            | $\neg p$              |
| 2          | $p$ and $q$      | conjunction         | $p \land q$           |
| 3          | $p$ or $q$       | disjunction         | $p \lor q$            |
| 4          | $p$ implies $q$  | implication         | $p \Rightarrow q$     |
| 5          | $p$ iff $q$      | logical equivalence | $p \Leftrightarrow q$ |
| -          | tautology        | tautology           | $\top$                |
| -          | falsum           | falsum              | $\bot$                |

These form a [[Formal language]], with [[Backus-Naur form]]
$$
\begin{align*}
\phi ::= p \mid \neg \phi \mid \top \mid \bot \mid \phi \land \psi \mid \phi \lor \psi \mid \phi \Rightarrow \psi \mid \phi \Leftrightarrow \psi
\end{align*}
$$

We typically use square brackets $[-]$ as delimiters of propositions.

#
---
#state/tidy | #lang/en | #SemBr
