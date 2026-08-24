---
date: 2026-08-23
tags:
  - public
---
[[Module theory MOC]]
# Change of ring

Suppose $\rho : R \to S$ is a [[ring homomorphism]].
For any $S$-module $V$, we have a (left) $R$-module $\rho^{*}V$ by <dfn>restriction of scalars</dfn>. Explicitly, $\rho^{*}V$ is the $R$-module with the same underlying abelian group as $V$
and the $R$-action defined by $x v = \rho(x) v$.
Since any $S$-morphism $V \to W$ becomes an $R$-morphism of $\rho^{*}V \to \rho^{*}W$, we have a “forgetful” [[faithful functor]] $\rho^{*} : \lMod S \to \lMod R$.
In fact, this functor has both left and right [[Adjoint functor|adjoints]], giving us an adjoint triple

![[change-of-rings-adjunction.svg#invert|c|https://q.uiver.app/#q=WzAsMixbMCwwLCJcXGxNb2QgUiJdLFsyLDAsIlxcbE1vZCBUIl0sWzAsMSwiXFxyaG9fISIsMSx7ImN1cnZlIjotNH1dLFswLDEsIlxccmhvXyoiLDEseyJjdXJ2ZSI6NH1dLFsxLDAsIlxccmhvXioiLDFdLFs0LDMsIiIsMCx7ImxldmVsIjoxLCJzdHlsZSI6eyJuYW1lIjoiYWRqdW5jdGlvbiJ9fV0sWzIsNCwiIiwwLHsibGV2ZWwiOjEsInN0eWxlIjp7Im5hbWUiOiJhZGp1bmN0aW9uIn19XV0=&macro_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjajaperson%2FPKM%2Frefs%2Fheads%2Fmain%2Fpreamble.sty]]

where

- $\rho_!$ is [[#Extension of scalars]]
- $\rho_{*}$ is [[#Coëxtension of scalars]]

Note that is some cases $\rho_{*} \cong \rho_{!}$ are [[Natural isomorphism|naturally isomorphic]]:
When $\rho$ is a [[Frobenius extension]].

## Extension of scalars

Let $\rho : R \to S$ be a ring homomorphism,
and let ${}_{S}S_{R}$ denote $S$ regarded as a $(S,R)$-[[bimodule]], where the right action is given by $s \triangleleft r = s \, \rho(r)$.
We define $\rho_!$ from the [[Tensor product of modules over a noncommutative ring#Tensor product of bimodules]] as the functor
$$
\begin{align*}
\rho_{!} := {}_{S}S_{R} \otimes_{R} {?}.
\end{align*}
$$
It follows for an $R$-module $V$, we have the $S$-action
$$
\begin{align*}
s_{1} (s_{2} \otimes v) = s_{1}s_{2} \otimes v
\end{align*}
$$
for $x \in S$, $y \in R$, and $v \in V$.
![[extension-of-scalars-unit.svg#invert|c|https://q.uiver.app/#q=WzAsNSxbMiwwLCJcXHJob14qXFxyaG9fIVYiXSxbNCwwLCJWIl0sWzIsMiwiXFxyaG9eKlciXSxbMCwwLCJcXHJob18hViJdLFswLDIsIlciXSxbMSwwLCJcXGV0YV9WIiwyXSxbMSwyLCJmIl0sWzAsMiwiXFxyaG9eKiBmXlxcc2hhcnAiLDIseyJzdHlsZSI6eyJib2R5Ijp7Im5hbWUiOiJkYXNoZWQifX19XSxbMyw0LCJmXlxcc2hhcnAiLDIseyJzdHlsZSI6eyJib2R5Ijp7Im5hbWUiOiJkYXNoZWQifX19XV0=&macro_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjajaperson%2FPKM%2Frefs%2Fheads%2Fmain%2Fpreamble.sty]]

The unit of the adjunction $\rho_{!} \dashv \rho^*$ is the (not necessarily injective) “inclusion,” with components
$$
\begin{align*}
\eta_{V} : V &\to \rho^{*}\rho_{!}(V) \\
v &\mapsto 1 \otimes v.
\end{align*}
$$

> [!check]- Proof of adjunction
> Suppose $W$ is a $S$-module and $f : V \to \rho^{*}W$ is an $R$-morphism.
> The right diagram says that for $v \in V$,
> $$
> \begin{align*}
> f(1 \otimes v) = f^\sharp \eta_{V}(v) = f(v).
> \end{align*}
> $$
> which by $S$-linearity uniquely defined $f$. <span class="QED"/>

## Coëxtension of scalars

Let $\rho : R \to S$ be a ring homomorphism,
and let ${}_{R}S$ denote $S$ regarded as a left $R$-module via the action $x \triangleright y = \rho(x)y$.

We define the functor $\rho_{*} : \lMod R \to \lMod S$ so that

1. the image $\rho_{*}V$ of an $R$-module $V$ is the $S$-module with underlying abelian group $\lMod{R}({}_{R}S,V)$ and $S$-action $s_{1} \triangleright f = s_{2} \mapsto f(s_{2}s_{1})$.[^1]
2. the image $\rho_{*}f$ of an $R$-morphism $f : V \to W$ is the $S$-morphism with underlying group homomorphism
    $$
    \begin{align*}
    \lMod R({}_{R}S, g) : \lMod R({}_{R}S,V) &\to \lMod R({}_{R}S,W) \\
    f &\mapsto g \circ f.
    \end{align*}
    $$

> [!check]- Proof of $S$-linearity
> To reduce parentheses, the action $\triangleright$ takes precedence over application of functions.
> 
> To see that $\rho_{*}V$ has a valid $S$-action: 
> closure follows from
> $$
> \begin{align*}
> s_{1} \triangleright f(r_{1} \triangleright s_{2} + r_{2} \triangleright s_{3}) 
> &= s_{1} \triangleright f(\rho(r_{1})\, s_{2} + \rho(r_{2})s_{3}) \\
> &= f(\rho(r_{1}) \, s_{2}s_{1} + \rho(r_{2})s_{3}s_{1}) \\
> &= r_{1}f(s_{2}s_{1})+r_{2}f(s_{3}s_{1}) \\
> &=r_{1}(s_{1} \triangleright f)(s_{2}) + r_{2}(s_{1} \triangleright f)(s_{3});
> \end{align*}
> $$
> [[Module#^M4]] follows immediately;
> [[Module#^M5]] follows from
> $$
> \begin{align*}
> s_{1}s_{2} \triangleright f(s_{3}) 
> = f(s_{3}s_{1}s_{2})
> = s_{2} \triangleright f(s_{3}s_{1})
> = s_{1} \triangleright s_{2} \triangleright f(s_{3});
> \end{align*}
> $$
> [[Module#^M6]] follows from
> $$
> \begin{align*}
> s_{1} \triangleright f_{1}+f_{2}(s_{2}) &= (f_{1}+f_{2})(s_{2}s_{1})
> = f_{1}(s_{2}s_{1})+f_{2}(s_{2}s_{1}) \\
> &=  s_{1}\triangleright f_{1}(s_{2}) + s_{1}\triangleright f_{2}(s_{2}) \\
> &= (s_{1} \triangleright f_{1} + s_{1} \triangleright f_{2})(s_{2});
> \end{align*}
> $$
> [[Module#^M7]] follows from
> $$
> \begin{align*}
> (s_{1}+s_{2}) \triangleright f(s_{3})
> &= f(s_{3}(s_{1}+s_{2}))
> = f(s_{2}s_{1}+s_{3}s_{2}) \\
> &= f(s_{2}s_{1}) + f(s_{3}s_{2}) \\
> &= s_{1} \triangleright f(s_{3}) + s_{2} \triangleright f(s_{1}).
> \end{align*}
> $$
> 
> That $\rho_{*}g$ is well-defined and preserved addition follows from the internal-hom of [[Category of abelian groups]].
> To see that $\rho_{*}g$ preserves the $S$-action,
> $$
> \begin{align*}
> \rho_{*}g (s_{1} \triangleright f)(s_{2})
> &= g \circ (s_{1} \triangleright f)(s_{2})
> =  g(f(s_{2}s_{1})) = s_{1} \triangleright (g \circ f)(s_{2})
> \end{align*}
> $$
> as required. <span class="QED"/>


![[coëxtension-of-scalars-coünit.svg#invert|c|https://q.uiver.app/#q=WzAsNSxbMiwwLCJcXHJob14qXFxyaG9fKlYiXSxbMCwwLCJWIl0sWzIsMiwiXFxyaG9eKlciXSxbNCwwLCJcXHJob18qViJdLFs0LDIsIlciXSxbMCwxLCJcXGVwc2lsb25fViIsMl0sWzIsMSwiZiJdLFsyLDAsIlxccmhvXiogZl5cXGZsYXQiLDIseyJzdHlsZSI6eyJib2R5Ijp7Im5hbWUiOiJkYXNoZWQifX19XSxbNCwzLCJmXlxcZmxhdCIsMix7InN0eWxlIjp7ImJvZHkiOnsibmFtZSI6ImRhc2hlZCJ9fX1dXQ==&macro_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjajaperson%2FPKM%2Frefs%2Fheads%2Fmain%2Fpreamble.sty]]

The coünit of the adjunction $\rho^* \dashv \rho_{*}$ is the “projection” with components
$$
\begin{align*}
\epsilon_{V} : \rho^* \rho_{*} V &\to V \\
f &\mapsto f(1)
\end{align*}
$$
> [!check]- Proof of $R$-linearity and adjunction
> To see that $\epsilon_{V}$ is $R$-linear, it suffices to note
> $$
> \begin{align*}
> \epsilon_{V}(\rho(r) \triangleright f_{1})
> &= \rho(r) \triangleright f(1) 
> = f(\rho(r))
> = rf(1) = r_{1}\epsilon_{V}(f)
> \end{align*}
> $$
> by the $R$-linearity of $f$.
> 
> Next we show that $\epsilon_{V}$ is a coünit of adjunction. 
> Suppose that $W$ is a $S$-module and $f : \rho^* W \to V$ is an $R$-morphism.
> The left diagram says that for $w \in W$ we have
> $$
> \begin{align*}
> f^\flat(w)(1) = \epsilon_{V}f^\flat(w) = f(w) \in \rho_{*}V = \lMod R({}_{R}S, V)
> \end{align*}
> $$
> This determines the $f^\flat(w)$ completely, as for any $s \in S$ we have
> $$
> \begin{align*}
> f^\flat(sw)(1) = s \triangleright f^\flat(w)(1) = f^\flat(w)(s)
> \end{align*}
> $$
> by $S$-linearity. <span class="QED"/>


#
---
#state/tidy | #lang/en | #SemBr

[^1]: Crucially, the restricted $R$-action on $\rho^*\rho_{*}V$ will _not_ be the usual $R$-action on $\lMod R({}_{R}T,V)$, but instead $r \triangleright f(t) = r \triangleright f(t \, \rho(r))$.
