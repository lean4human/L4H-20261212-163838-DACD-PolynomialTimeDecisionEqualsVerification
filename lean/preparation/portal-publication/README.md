# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    The P versus NP Problem

## Original statement

    Does every language with a deterministic polynomial-time verifier and polynomially bounded certificates also have a deterministic polynomial-time decider? In Cook's notation, does $\mathsf{P}=\mathsf{NP}$?

## Source or original work

    Stephen Cook, The P versus NP Problem, Clay Mathematics Institute official problem description, Section 1, printed p. 2 in the Clay PDF. Published in The Millennium Prize Problems, Clay Mathematics Institute and American Mathematical Society, 2006.

## Definitions and assumptions

    Use finite strings over a binary alphabet. Cook's question is independent of the choice of finite input alphabet with at least two symbols. A language belongs to $\mathsf{P}$ if a deterministic Turing machine decides membership and halts on every input of length $n$ within $n^k+k$ steps for some fixed $k\in\mathbb{N}$.
    
    A language $L$ belongs to $\mathsf{NP}$ if there are a fixed $d\in\mathbb{N}$ and a checking relation $R$ such that a deterministic Turing machine decides the checking language of strings $w\#y$ in polynomial time and, for every input $w$,
    $$
    w\in L \iff \exists y\;\bigl(|y|\le |w|^d \land R(w,y)\bigr).
    $$
    Here $y$ is a binary certificate, $\#$ is a separate delimiter, and the checking language contains $w\#y$ exactly when $R(w,y)$ holds.
