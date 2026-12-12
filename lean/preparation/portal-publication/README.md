# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Hägele’s refined Bessis–Moussa–Villani exponential trace lower bound

## Original statement

    Let $d\ge1$ and $n,m\ge0$ be integers, and let $\alpha,\beta\in M_d(\mathbb C)$ be Hermitian. Let $\mathcal W_{n,m}$ be all ordered words with $n$ first letters and $m$ second letters, and write $w(X,Y)$ for their ordered matrix product. Put
    $$
    A_{n,m}(X,Y)=\binom{n+m}{m}^{-1}\sum_{w\in\mathcal W_{n,m}}\operatorname{Tr}(w(X,Y))
    $$
    Does the following inequality hold for every such choice?
    $$
    A_{n,m}(e^\alpha,e^\beta)\ge\operatorname{Tr}e^{n\alpha+m\beta}
    $$
    Here $e^X$ is the matrix exponential. A missing letter is allowed, and the empty word is the identity matrix.
    
    The trace is the ordinary, unnormalized matrix trace. Reversing a word takes the adjoint of its product and permutes the set of words. Thus the average trace is real, as is the trace of the exponential of the Hermitian matrix $n\alpha+m\beta$.
    
    Hägele proposed the refinement recorded as Problem 40 in the Open Quantum Problems collection. Its exponential lower bound recovers the Golden–Thompson inequality at $n=m=1$ and gives a quantitative lower bound on the normalized coefficients of the Bessis–Moussa–Villani trace polynomial. The paper proves the bound when $\min(n,m)\le 2$ in any dimension, when $d\le 2$ for all multiplicities, and when $d=3$ and $n+m\le 7$. A proof for the full range or a counterexample would settle the question.

## Source or original work

    Daniel Hägele, On the lower bound of the refined Bessis–Moussa–Villani conjecture, arXiv:2611.00129v1, 29 October 2026. Page 2, Section One, the left side of Equation One and the separately displayed exponential lower bound.

## Definitions and assumptions

    The dimension is a positive integer. Both multiplicities are nonnegative integers. Both matrices are complex Hermitian and have the same size.
