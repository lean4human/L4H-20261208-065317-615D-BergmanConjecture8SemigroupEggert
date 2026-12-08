# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Semigroup version of Eggert’s Conjecture (Bergman, Conjecture 8)

## Original statement

    Let \(S\) be a finite nilpotent commutative semigroup with absorbing zero. For each positive integer \(n\), set
    \[
    P_n(S)=\{x^n\mid x\in S,\ x^n\ne 0\}.
    \]
    Prove or disprove that every such \(S\) and every positive integer \(n\) satisfy
    \[
    \left|S\setminus\{0\}\right|\ge n\,\left|P_n(S)\right|.
    \]

## Source or original work

    George M. Bergman posed the conjecture in the first arXiv version of Thoughts on Eggert’s Conjecture (1 June 2012). The statement here is taken from §3 of arXiv:1206.0326v2 (2 January 2013). The paper appeared in Contemporary Mathematics 609 (2014), pp. 1–17, DOI 10.1090/conm/609/12101.

## Definitions and assumptions

    The multiplication is associative and commutative, and \(0s=s0=0\) for every \(s\in S\). Nilpotence means that some integer \(d\ge 1\) satisfies \(s_1s_2\cdots s_d=0\) for all \(s_1,\ldots,s_d\in S\). The power \(x^n\) is the product of \(n\) copies of \(x\), with \(n\ge 1\). The cardinality of \(P_n(S)\) counts each distinct nonzero value once.
