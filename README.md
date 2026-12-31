# Cayley targets and induced-Sidorenko bigraphs

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 31 December 2026

[Paper](https://ghoulrabbit.github.io/cayley-targets-induced-sidorenko/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/cayley-targets-induced-sidorenko/) · [Version 1.0](https://github.com/GhoulRabbit/cayley-targets-induced-sidorenko/tree/v1.0)

Theorem 1.1 determines which source graphs are distinguished by homomorphism densities into two classes of finite Cayley targets. The second part answers the induced-Sidorenko question in [Coregliano, Section 7](https://arxiv.org/abs/2205.14703v2), classifies bigraphs through cycle rank two and gives a decision procedure at unbounded cycle rank.

## Distinguishing source graphs

On cubelike graphs, two source graphs have identical homomorphism densities exactly when their cycle matroids are isomorphic. The same holds on all generously transitive targets. On Cayley targets on groups of nilpotency class at most two and exponent dividing four, the complete invariant is the edge count and the multiset of cyclic blocks up to isomorphism. The same holds on all vertex-transitive targets. In each case the distinct functions are linearly independent.

[Goodall, Regts and Vena](https://arxiv.org/abs/1512.01507) characterized fixed targets whose normalized counts are invariant under cycle matroid isomorphism. We vary the target and recover the source data. The first coordinate of each group element detects even-degree edge sets. The second records interlacing pairs and recovers the order of edges around every cycle.

## The induced-Sidorenko property

A bigraph is induced-Sidorenko if its homomorphism density into any nonnegative kernel with both marginals one dominates that of every induced subgraph. In Theorem 3.1 this is equivalent to a single step averaging test on all finite regular bipartite targets with equally large parts. Double each vertex into two copies. Keep first copies as singletons and separately average all second copies on each side. The density must never increase.

Theorem 7.1 classifies all connected bigraphs of cycle rank at most two. Trees and unicyclic graphs pass. After removal of pendant trees the rank-two cases are as follows.

- For three internally disjoint paths between two terminals, all even lengths pass. Odd lengths pass exactly when the two longest agree.
- Two cycles meeting in one vertex or joined by a single edge pass. For a joining path of length at least two, the cycles must have equal length and the joining path must be even. These conditions suffice.

Theorems 1.2, 5.1 and 8.1 impose restrictions on rooted bridgeless components, their attachment vertices and the lengths of the joining paths at every threshold.

## Theta graphs and a sharp moment inequality

Theorem 16.1 classifies all theta graphs for which rooting at either common terminal gives pointwise domination of every induced subgraph retaining the root. For two paths all lengths of one parity work. For three paths the two largest lengths must agree. For at least four paths one needs equal lengths or a direct edge and all other lengths equal.

For the integrated comparison, write $P_j$ for the density of an alternating walk of length $j$ under a normalized kernel $P$. Theorems 12.1 and 12.3 show that for positive integers $b$,

$
\int P P_3^b\ge\int P_3^b
\quad\text{for every normalized }P
\quad\Longleftrightarrow\quad b\le4.
$

For $b\ge5$ the reverse ratio is unbounded. For odd $1\le k<L$ the paper also gives positive and negative ranges for the comparison between $\int P_kP_L^b$ and $\int P_L^b$. When $k>1$ this comparison decides the induced-Sidorenko property for one short path and $b$ paths of the larger length. A full classification of those unrooted graphs remains open.

## The decision procedure

At each left vertex of any bigraph forest attach any number of copies of a fixed even cycle. Theorem 10.3 gives a polynomial-size linear program to compare any two such bigraphs for all normalized kernels. Corollary 10.4 decides the induced-Sidorenko property by testing the inherited marked subforests, potentially exponentially many. Theorem 11.1 allows more general attachments made by identifying the leaves of a tree with fixed branching numbers at each level.

The proof extends the entropy method of [Kopparty and Rossman](https://arxiv.org/abs/1004.2485) and [Behague, Crudele, Noel and Simbaqueba](https://arxiv.org/abs/2305.16542) to marked forests with prescribed kernel marginals. It derives sharp restrictions on the weights supplied by the attached graphs and realizes every permitted increase of those weights.

## Random maps and path lengths

Theorem 14.2 and Corollary 14.4 give a criterion for copies of one rooted bridgeless bigraph joined at their roots by paths of even lengths. Suppose the attached graph is induced-Sidorenko and pointwise monotone at its root. One maps the connecting tree at random to each of its subtrees, with prescribed expected preimage sizes and traversal bounds. The test is independent of the common length when all joining paths have equal length. At each distance threshold the surviving components must be isomorphic with their path lengths preserved.

Compile `paper.tex` with XeLaTeX, Times New Roman and XITS Math. Run XeLaTeX until the references stabilize.

## 凯莱靶图与诱导 Sidorenko 二部图

立方型凯莱靶图上的同态密度恰好区分源图的循环拟阵。允许幂零类至多二、指数整除四的群后，同态密度恰好区分边数和含圈的二连通块多重集，其区分能力已经达到全部顶点传递靶图。诱导 Sidorenko 性质有一个只用有限正则二部靶图的等价极值判据。本文完整分类圈秩至多二的二部图，对任意森林在同一侧各顶点挂任意多个等长偶圈的图也给出判定算法。每对指定图的比较只需多项式规模的线性规划。 每组连接长度的判据还可用随机映射的预期顶点原像数与路径通行次数表示。对所有广义 theta 图，本文分类了固定共同端点后的逐点诱导性。三步转移密度的 b 次矩用原核加权后对所有靶都不减，当且仅当正整数 b 至多为 4。

## Citation

Zirun Nie. Cayley targets and induced-Sidorenko bigraphs. Preprint, version 1.0, 31 December 2026. https://github.com/GhoulRabbit/cayley-targets-induced-sidorenko/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@unpublished{Nie2026CayleyInducedSidorenko,
  author = {Nie, Zirun},
  title = {{Cayley targets and induced-Sidorenko bigraphs}},
  year = {2026},
  note = {Preprint, version 1.0, 31 December 2026},
  url = {https://github.com/GhoulRabbit/cayley-targets-induced-sidorenko/tree/v1.0}
}
```
