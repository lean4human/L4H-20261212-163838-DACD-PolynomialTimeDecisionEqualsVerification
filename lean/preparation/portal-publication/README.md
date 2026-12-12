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

## Source attribution

Authors: Stephen Cook

Location: The P versus NP Problem, Section 1, Problem Statement and adjacent definitions, Clay PDF printed pp. 1–2. The question appears on printed p. 2. The Turing machine model is defined in the appendix, printed pp. 9–10.

Stephen Cook authored the official Clay problem description. It credits Cook, Karp, and Levin for distinct early developments in NP-completeness and universal search problems. The Formal Conjectures authors provide a reference formalization of the class-separation direction.

Previous manuscript commit: `547d3a26a22157a271c45449059d76fac59b8a3a`

## 中文题名

P 与 NP 问题

## 中文题面

对每个语言，若它有确定性多项式时间验证器，且证书长度有关于输入长度的多项式上界，它是否也有确定性多项式时间判定器？用 Cook 的记法，是否有 $\mathsf{P}=\mathsf{NP}$？

## 中文假设

采用二元字母表上的有限字符串。对任意包含至少两个符号的有限输入字母表，Cook 所问的结论相同。若某台确定性图灵机判定一个语言的成员关系，并且在每个长度为 $n$ 的输入上都于 $n^k+k$ 步内停机，其中 $k\in\mathbb{N}$ 固定，则该语言属于 $\mathsf{P}$。

语言 $L$ 属于 $\mathsf{NP}$，当且仅当存在固定的 $d\in\mathbb{N}$ 和检验关系 $R$，使得某台确定性图灵机能在多项式时间内判定相应的检验语言，并且对每个输入 $w$，
$$
w\in L \iff \exists y\;\bigl(|y|\le |w|^d \land R(w,y)\bigr).
$$
其中 $y$ 是二元证书，$\#$ 是独立的分隔符，检验语言恰好包含所有使 $R(w,y)$ 成立的字符串 $w\#y$。

## 中文来源说明

Stephen Cook，《The P versus NP Problem》，克雷数学研究所官方题文，第 1 节，Clay PDF 印刷第 2 页。收入克雷数学研究所与美国数学会 2006 年出版的《The Millennium Prize Problems》。
