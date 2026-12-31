# Cayley targets and induced-Sidorenko bigraphs

Zirun Nie · Qiuzhen College, Tsinghua University · Version 3.0, 31 December 2026

[Paper](https://ghoulrabbit.github.io/cayley-targets-induced-sidorenko/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/cayley-targets-induced-sidorenko/) · [Version 3.0](https://github.com/GhoulRabbit/cayley-targets-induced-sidorenko/tree/v3.0) · [Version 2.0](https://github.com/GhoulRabbit/cayley-targets-induced-sidorenko/tree/v2.0) · [Version 1.0](https://github.com/GhoulRabbit/cayley-targets-induced-sidorenko/tree/v1.0)

Cubelike targets distinguish cycle matroids. Vertex-transitive targets distinguish the edge count and cyclic blocks. The paper classifies all generalized theta bigraphs for induced domination, arbitrary subgraph domination and the corresponding pointwise comparisons at a terminal. It also determines every universally valid real power in walk moment comparisons for positive lengths of the same parity and every positive real moment order.

## Problem and results

Which source graphs are distinguished by homomorphism densities into vertex-transitive targets or cubelike graphs? What extremal condition characterizes Coregliano’s induced-Sidorenko property? Which bigraphs of cycle rank two have this property, and how can one decide it for forests with arbitrarily many attached cycles? Which generalized theta graphs are induced-Sidorenko? For positive lengths k and L of the same parity and a real exponent b &gt; 0, when does weighting the b-th moment of the L-step walk density by the k-step density never decrease it? For which real exponents α is this weighted moment at least the α-th power of the unweighted moment? What criterion on random maps governs domination for cycles joined by paths?

Theorem 1.1 classifies source functions on cubelike, generously transitive, class-two Cayley and vertex-transitive targets. The distinct functions in each classification are linearly independent.

Theorem 3.1 answers the induced-Sidorenko part of Coregliano’s Section 7 question by one specified averaging operation on the doubled adjacency matrix of any finite regular bigraph with equal part sizes.

Theorems 1.2, 5.1 and 8.1 give rooted isomorphism constraints on bridgeless components and an equal-size condition at every threshold of the connecting path lengths.

Theorem 7.1 classifies all sources of cycle rank at most two. Three parallel odd paths pass precisely when the two largest lengths agree. Two cycles joined by a path of length at least two pass precisely when the path length is even and the cycles have the same length.

Theorems 10.3 and 11.1 give a polynomial-size linear program for comparing any specified pair of forests carrying copies of a common rooted graph at marked vertices on one side. This includes cycles of any common even length and trees with level-dependent branching and all leaves identified. Testing all inherited marked subforests decides induced domination.

Theorem 6.3 classifies all generalized theta bigraphs. All even lengths pass. For odd lengths either all agree, or exactly one is shorter, of length k, and all b other paths have length L. In this latter case one needs k = 1 or b ≤ L − k + 2. For domination of arbitrary subgraphs the bound applies even at k = 1, since deleting the direct edge while retaining both endpoints is allowed.

Theorems 12.1 and 12.2 determine all real α such that F ≥ G^α for F = ∫ P_k P_L^b and G = ∫ P_L^b over all nonnegative kernels with unit marginals. Here k and L are positive integers of the same parity and b &gt; 0 is real. If 0 &lt; b &lt; 1, one needs α ≥ b/(b−1) for k ≤ L, or α ≥ (1+b)/b for k &gt; L. Every α works for b = 1. If b &gt; 1, the sharp upper bound on α is b/(b−1) for k = L and also for k &lt; L when the lengths are even or b ≤ L−k+2. For k &gt; L with both lengths even and integer b &gt; 1, it is 1. In all remaining cases with b &gt; 1 it is 0. These conditions suffice, and G is always positive.

Theorem 14.2 and Corollary 14.4 give a criterion by random maps from a connecting tree to each of its connected subtrees. Under the rooted hypotheses it characterizes induced domination for copies joined by even paths of arbitrary lengths. Theorem 15.1 recovers isomorphism of marked subtrees at every distance threshold.

Theorem 16.1 and Corollary 16.2 classify domination at a fixed terminal, both for induced subgraphs and for arbitrary subgraphs retaining the root.

## 凯莱靶图与诱导 Sidorenko 二部图

立方型凯莱靶图上的同态密度恰好区分源图的循环拟阵。允许幂零类至多二、指数整除四的群后，同态密度恰好区分边数和含圈的二连通块多重集，其区分能力已经达到全部顶点传递靶图。诱导 Sidorenko 性质有一个只用有限正则二部靶图的等价极值判据。本文完整分类圈秩至多二的二部图，对任意森林在同一侧各顶点挂任意多个等长偶圈的图也给出判定算法。每对指定图的比较只需多项式规模的线性规划。本版完整分类了广义 theta 二部图在全图和固定端点下的诱导子图与任意子图支配，并对所有同奇偶正整数步长 k、L 和实数 b&gt;0，给出 ∫ P_k P_L^b ≥ (∫ P_L^b)^α 成立的全部实数 α。取 α=1 时，奇数 k&lt;L 的精确上界为 b≤L−k+2。k=1 的直边只要保留两端就会保留，故该上界在此时约束删边比较，诱导比较对任意条等长的其余路径均成立。

## Problem sources and related work

- [Coregliano, Left-cut-percolation and induced-Sidorenko bigraphs, Sections 2.3 and 7](https://arxiv.org/abs/2205.14703v2)
- [Goodall, Regts and Vena, Matroid invariants and counting graph homomorphisms, Theorem 1.2](https://arxiv.org/abs/1512.01507)
- [Kopparty and Rossman, The homomorphism domination exponent, Theorems 3.1 and 3.3](https://arxiv.org/abs/1004.2485)
- [Behague, Crudele, Noel and Simbaqueba, Sidorenko-type inequalities for pairs of trees](https://arxiv.org/abs/2305.16542)
- [FitzGerald and Horn, On fractional Hadamard powers of positive definite matrices](https://doi.org/10.1016/0022-247X%2877%2990167-6)

## Verification

Version 3.0 classifies the walk moment inequalities for every pair of positive lengths of the same parity, every positive real moment order and every real comparison exponent. The decision procedure for marked forests uses a polynomial-size linear program per specified pair, with potentially exponentially many induced comparisons. No formal verification is included.

## Search terms

- Cayley vertex transitive targets homomorphism densities distinguish source graphs cyclic blocks
- cubelike targets homomorphism profiles cycle matroid generously transitive
- induced Sidorenko bigraphs extremal interpretation Coregliano bicyclic theta graphs
- marked forests domination normalized kernel linear program equal cycles
- 凯莱图 顶点传递 同态密度 循环拟阵 诱导 Sidorenko 二部图 圈秩
- theta graphs domination odd walk lengths moment inequality real powers same parity
- sharp exponent normalized walk kernels real powers alternating Markov transitions moment domination
- 转移密度 广义 theta 图 实数幂支配 最优指数 同奇偶步长

## Citation

Zirun Nie. Cayley targets and induced-Sidorenko bigraphs. Preprint, version 3.0, 31 December 2026. https://github.com/GhoulRabbit/cayley-targets-induced-sidorenko/tree/v3.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@misc{Nie2026CayleyTargetsInducedSidorenko,
  author = {Nie, Zirun},
  title = {{Cayley targets and induced-Sidorenko bigraphs}},
  year = {2026},
  note = {Preprint, version 3.0},
  url = {https://github.com/GhoulRabbit/cayley-targets-induced-sidorenko/tree/v3.0}
}
```
