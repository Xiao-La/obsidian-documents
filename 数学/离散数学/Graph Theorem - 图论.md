
图包括顶点（Vertices）的集合 $V$，边（Edges）的集合 $E$。每个边关联了 1 或 2 个端点（Endpoints），记作 $G=(V,E)$。区分这两个概念：
- 点和边相连的关系，叫做关联（Incident）。（An edge is incident to / connects its endpoints）
- 点与点之间的关系，叫做相邻（Adjacent）。

有重边叫做重图（Multigraph），有环边叫做伪图（Pseudograph）。都没有叫做简单图（Simple graph）。
完全图：每两个点之间都有边。

**无向图（Undirected Graph）**：两个节点叫做相邻/邻居（Adjacent/Neighbors），如果有一条边关联它们。

图 $G=(V,E)$ 中，顶点 $v$ 的所有邻居的集合记作 $N(v)$（neighborhood of $v$）。对于 $V$ 的子集 $A$，记 $N(A)$ 为所有至少与 $A$ 中的一个顶点相邻的顶点的集合。

定义无向图中一个顶点的 **度（Degree）：** 与这个顶点关联的边的数量（环边贡献两个），记作 $\mathrm{deg}(v)$。

**握手定理（Handshaking theorem）：** 对于无向图 $G=(V,E)$，边的条数为 $m$，那么
$$
2m= \sum _{v\in V} \mathrm{deg}(v)
$$
**正则图（Regular Graph）：** 所有顶点的度相同，那么由握手定理，有 $\mathrm{deg}(v)= \frac{2\lvert E \rvert}{\lvert V \rvert}$。
**推论：** 无向图中，奇度数的顶点个数为偶数。$2m=\sum _{v\in V_{\text{odd}}}\mathrm{deg}(v)+\sum _{v\in V_{\text{even}}}\mathrm{deg}(v)$，由此得知。

**有向图（Directed Graph）：** 每个边是一个顶点的有序对 $(u,v)$。这条边从 $u$ 出发（start at $u$），从 $v$ 终止（end at $v$）。我们说 $u$ 是 initial vertex of the edge，说 $u$ is adjacent to $v$；说 $v$ 是 terminal vertex of this edge，说 $v$ is adjacent from $u$。

有向图的顶点就有入度（in-degree）$\mathrm{deg}^{-}(v)$ 和出度（out-degree）$\mathrm{deg}^{+}(v)$ 的区别。

定理：$\sum _{v\in V}\mathrm{deg}^{-}(v)=\sum _{v\in V}\mathrm{deg}^{+}(v)=\lvert E \rvert$。

**完全图（Complete Graph） $K_{n}$：**  一个简单图，每一对不同顶点之间都有连边。
（图中是完全图的子图叫 Clique）![[Graph Theorem - 图论-2.png]]
环图（Cycle）$C_{n}$：$\{ v_{1},v_{2} \},\{ v_{2},v_{3} \},\{ v_{3},v_{4} \}, \dots, \{ v_{n},v_{1} \}$。
![[Graph Theorem - 图论-1.png|570]]
轮图（Wheel）$W_{n}$：环图加上一个额外的顶点。![[Graph Theorem - 图论.png|573]]$n$ 立方体 $Q_{n}$ (n-dimensional hypercube, or n-cube)：相邻顶点之间有一位不同。是一个正则图，$\lvert V \rvert=2^{n},\lvert E \rvert=n\cdot2^{n-1}$。![[Graph Theorem - 图论-3.png|576]]

类似于集合，图也有子图（subgraph），真子图（proper subgraph），图的并（union of graph）。

## 二分图（Bipartite Graph） 与匹配

顶点可以划分为 $V_{1},V_{2}$ 两个集合，每条边在 $V_{1}$ 和 $V_{2}$ 的顶点之间连。
另一种定义：可以做二染色（用两种颜色染色顶点，使得相邻的顶点必须染不同的颜色）。![[Graph Theorem - 图论-4.png|598]]性质：回路长度（girth）都是偶数且大于等于 4。判定二分图可以试着染色，或者用一些性质，比如找到一个三角形，就不可能是二分图。

- $C_{n}$ 在 $n$ 是偶数的时候是二分图。
- $Q_{n}$ 是二分图。（用比特串中 1 的个数的奇偶性来划分）

**完全二分图（Complete Bipartite Graph）：** $K_{m,n}$，$\lvert V_{1} \rvert=m,\lvert V_{2} \rvert=n$，每一对 $V_{1},V_{2}$ 的顶点都有连边。
![[Graph Theorem - 图论-5.png|597]]
一些拓展
- LDPC Code
- Ramsey number $R(3,3)=6$ ：六个人，要么有三个人互相认识，要么有三个人互相不认识。$R(m,n)$ 就是最少需要几个人使得要么 $m$ 个人互相认识，要么有 $n$ 个人互相不认识。这个特例的证明考虑用红边表示认识，蓝边表示不认识，在 $K_{6}$ 中去看同颜色边必然围成三角形。
- 极值组合问题（Extremal Combinatorics）： Ramsey / Turan 型

**匹配（match）：** 一个边的子集 $M$，使得没有两条边关联了相同的顶点。
![[Graph Theorem - 图论-6.png|473]]
**最大匹配（Maximum matching）：** 一个边数最多的匹配。
从 $V_{1}$ 到 $V_{2}$ 的 **二分图的完全匹配（Complete matching in a bipartite）：** 每个 $V_{1}$ 中的顶点都是一个匹配中的边的端点，也就是说 $\lvert M \rvert=\lvert V_{1} \rvert$。
Hall's marriage theorem（Philip Hall, 1935）（教材 P.659–661）
- 二分图 $G = (V, E)$ 分为 $(V_1, V_2)$ 有一个 $V_1$ 到 $V_2$ 的完全匹配，当且仅当 $|N(A)| \ge |A|$ 对任何 $V_1$ 的子集 $A$。
- 证明 only if 是容易的，有完全匹配，那么每个 $V_1$ 中的顶点都有一条边连到 $V_2$ 中的一个（互不相同的）顶点，自然有 $|N(A)| \ge |A|$。
- 证明 if 需要对 $V_1$ 中的顶点个数做强归纳法。
  - Base Case：$|V_1| = 1$（唯一顶点至少有 1 个邻居，取该边即可）。
  - I.H.：对 $|V_1| = j \le k$，“$|N(A)| \ge |A|, \forall A \subseteq V_1 \to$ 存在完全匹配”成立。
  - I.S.：对于二分图 $H = (W, F)$，划分 $(W_1, W_2)$ 且 $|W_1| = k + 1$，分两种情况讨论：
    - **Case (i)**：对所有 $1 \le j \le k$，$W_1$ 中任意 $j$ 个顶点组成的子集在 $W_2$ 中都至少有 $j + 1$ 个邻居。
      - 任取 $v \in W_1$ 及其一个邻居 $w \in W_2$，删去 $v, w$ 及其关联边得到子图 $(W_1 - \{v\}, W_2 - \{w\})$（删去 $w$ 后每个 $j$-子集仍至少有 $j$ 个邻居）。
      - 由 I.H.，$(W_1 - \{v\}, W_2 - \{w\})$ 存在完全匹配；再并上边 $\{v, w\}$ 即得 $W_1$ 到 $W_2$ 的完全匹配。
    - **Case (ii)**：存在某个 $1 \le j \le k$ 和 $W_1$ 的子集 $W_1'$（$|W_1'| = j$），它在 $W_2$ 中恰好有 $j$ 个邻居，记邻居集为 $W_2'$。
      - 由 I.H.，存在 $W_1'$ 到 $W_2'$ 的完全匹配。
      - 考虑剩余子图 $K = (W_1 - W_1', W_2 - W_2')$，可反证其满足 $|N_K(A)| \ge |A|$：若不然，存在 $t$ 个点（$1 \le t \le k + 1 - j$）的子集 $B \subseteq W_1 - W_1'$ 满足 $|N_K(B)| < t$，则 $W_1' \cup B$ 共 $j + t$ 个点在 $W_2$ 中的邻居数少于 $j + t$，与假设矛盾。
      - 由 I.H.，$K$ 也存在完全匹配；将两个完全匹配合并，即得 $W_1$ 到 $W_2$ 的完全匹配。（教材 P.660–661）

扩展
- 匈牙利算法 / Edmonds Algorithm 求最大匹配
- Kuhn & Munkres：边有权重，求 OPT matching
- Tutte theorem

## 图的表示

**邻接表（Adjacency list）：** 存每个顶点的邻居。适合稀疏图，有向图。不好表示重边。
![[Graph Theorem - 图论-7-graph.png|200]]

| Vertex | Adjacent Vertices |
| --- | --- |
| $a$ | $b,c,e$ |
| $b$ | $a$ |
| $c$ | $a,d,e$ |
| $d$ | $c,e$ |
| $e$ | $a,c,d$ |

![[Graph Theorem - 图论-8-graph.png|240]]

| Initial Vertex | Terminal Vertices |
| --- | --- |
| $a$ | $b,c,d,e$ |
| $b$ | $b,d$ |
| $c$ | $a,c,e$ |
| $d$ |  |
| $e$ | $b,c,d$ |

**邻接矩阵（Adjacency Matrices）：** 有边 $(i,j)$ 则 $a_{ij}=1$，否则为 $0$。若有重边可以用对应位置的数字表示重边的条数。矩阵的大小为 $n^{2}$。
![[Graph Theorem - 图论-9-graph.png|150]]
$$
\begin{bmatrix}
0 & 1 & 1 & 1 \\
1 & 0 & 1 & 0 \\
1 & 1 & 0 & 0 \\
1 & 0 & 0 & 0
\end{bmatrix}
$$
![[Graph Theorem - 图论-10-graph.png|200]]
$$
\begin{bmatrix}
0 & 3 & 0 & 2 \\
3 & 0 & 1 & 1 \\
0 & 1 & 1 & 2 \\
2 & 1 & 2 & 0
\end{bmatrix}
$$
**关联矩阵（Incidence matrices）** 有边 $e_{j}$ 关联 $v_{i}$ 则 $m_{ij}=1$，否则为 $0$。矩阵大小为 $n\cdot m$。
![[Graph Theorem - 图论-11-graph.png|300]]
$$
\begin{bmatrix}
1 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 1 & 0 & 1 \\
0 & 0 & 0 & 0 & 1 & 1 \\
1 & 0 & 1 & 0 & 0 & 0 \\
0 & 1 & 0 & 1 & 1 & 0
\end{bmatrix}
$$
![[Graph Theorem - 图论-12-graph.png|300]]
$$
\begin{bmatrix}
1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 1 & 1 & 0 \\
0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 \\
0 & 0 & 0 & 0 & 1 & 1 & 0 & 0
\end{bmatrix}
$$
## 路径与连通性

路径（path）这里指一个边的序列，从 $u$ 一直连到 $v$。回路（circuit）就是 $u=v$。简单路径（simple path）一般指的是没有重复顶点的路径。

连通性（connectivity）：无向图中，两个点之间连通就是有路径。（有路径就有简单路径，删掉环路）。所有顶点之间连通就叫连通图。那么连通无向图中任意两个顶点之间都有简单路径。
连通分量（Connected component）：$G$ 的极大连通子图。
有向图：
- 强连通（Strong connected）：对两个顶点，有 $a$ 到 $b$ 的简单路径，也有从 $b$ 到 $a$ 的简单路径。
- 弱连通（Weak connected）：对应的无向图是连通图。

Cut Vertices：删掉之后图就不连通的点。
Cut Edges：删掉之后图就不连通的边。
一个边集合 $E'$ 是 edge cut，若 $G-E'$ 不连通。边连通度 edge connectivity $\lambda(G)$ 就是最小的 edge cut 的大小。

长度为 $r$ 的从 $v_{i}$ 到 $v_{j}$ 的路径的数量，等于邻接矩阵的幂 $A^{r}$ 的 $(i,j)$ 分量。（用归纳法证明）
## 图的同构（Isomorphism）

$G_{1}=(V_{1},E_{1}),G_{2}=(V_{2},E_{2})$，那么如果存在双射 $f:V_{1}\to V_{2}$，且
$$
u\sim v \leftrightarrow f(u)\sim f(v)
$$
其中 $\sim$ 表示顶点之间相邻。那么说 $G_{1},G_{2}$ 同构（Isomorphic），这个映射就叫 isomorphism。这相当于保持了顶点之间的连通性。不变量：
- $\lvert V \rvert$
- $\lvert E \rvert$
- degree sequence
- 特定长度的 path / circuit 的存在性和数量
- ...
如果这些量不同，那么不可能同构。
如果这些不变量一样，可以尝试通过路径 / degree sequence 来构建双射。
图同构的判定问题是困难的，目前不清楚是不是 NPC，不过主流观点认为不是。

## 欧拉回路（Euler Circuit）

图论的起始：1736 年欧拉研究 Konigsberg seven-bridge problem。

欧拉路径（Euler Path）：一个简单路径，包含图中所有边。
欧拉回路（Euler Circuit）：一个简单回路，包含图中所有边。
这里的 "Simple" 可以包含重复的顶点。

有欧拉回路 $\Leftrightarrow$ 图连通，每个顶点的度数都是偶数。
- $\Rightarrow$：回路每经过一个顶点，都会给这个顶点贡献度数 2；由于起点和终点一样，也会给这个顶点贡献度数 2。
- $\Leftarrow$：若满足条件，有这样一个找欧拉回路的算法：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Euler}{$G$: connected multigraph with all vertices of even degree}
    \State $\mathit{circuit} :=$ a circuit in $G$ beginning at an arbitrarily chosen vertex with edges successively added to form a path that returns to this vertex
    \State $H :=$ $G$ with the edges of this circuit removed
    \While{$H$ has edges}
      \State $\mathit{subcircuit} :=$ a circuit in $H$ beginning at a vertex in $H$ that also is an endpoint of an edge in $\mathit{circuit}$
      \State $H :=$ $H$ with edges of $\mathit{subcircuit}$ and all isolated vertices removed
      \State $\mathit{circuit} :=$ $\mathit{circuit}$ with $\mathit{subcircuit}$ inserted at the appropriate vertex
    \EndWhile
    \Return $\mathit{circuit}$ \Comment{$\mathit{circuit}$ is an Euler circuit}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```
有欧拉路径 $\Leftrightarrow$ 图连通，有且仅有两个顶点的度数是奇数。
- $\Rightarrow$：路径每经过一个中间顶点，都会给这个顶点贡献度数 2；起点和终点各额外贡献 1。
- $\Leftarrow$：和上面的算法类似。

相关问题：(k-Postman) Chinese Postman Problem

## 哈密顿回路（Hamilton Circuit）

哈密顿回路（Hamilton Circuit）：一个回路，经过每个顶点恰好一次。
哈密顿路径（Hamilton Path）：一个路径，经过每个顶点恰好一次。

没有什么简单的充要条件可以判定哈密顿回路的存在性。
一些充分条件（条件太强了，没那么好用）：
- **Dirac's Theorem：** 如果 $G$ 是一个 $n\geq3$ 个顶点的简单图，每个顶点的度数 $\geq n / 2$，那么 $G$ 有哈密顿回路。
- **Ore's Theorem：** $\mathrm{deg}(u)+\mathrm{deg}(v)\geq n$ 对于每一对不相邻的顶点。
哈密顿路径的存在性是 NPC 问题。

习题：证明 $Q_{n}(n\geq2)$ 有哈密顿回路。

相关问题：
TSP（判定性版本是 NPC 的）
在 $6\times6$ 棋盘中 Knight 遍历所有格子并回到起点。（$5\times5$ 不行）

## 最短路问题（Shortest Path Problems）

带权图（Weighted Graph）：$G^{\alpha}$，其中有一个权重函数（weight function）$\alpha:E\to \mathbb{R}$。一个路径的权重是 $\alpha(P)=\sum _{i=1}^{k}\alpha(e_{i})$，其中 $P=e_{1}e_{2} \dots e_{k}$。最小带权距离就是两点之间最小的路径权重。

单源最短路（The Single-Source Shortest Paths, SSSP），对于非负权重的边，有 Dijkstra's Algorithm：
- 令 $d(v_{0})=0$（起点），其他的 $d(v)=\infty$，令 $S=\varnothing$。
- 不断引入不在 $S$ 中且 $d(v)$ 最小的新的节点 $v$，用它来更新所有相邻的顶点 $u$：$d(u)\leftarrow \min \{ d(u),d(v)+\alpha(u,v) \}$，再把 $v$ 加进 $S$ 中，直到 $S=V$。
复杂度：
- 用数组每次找最小的 $v$，需要 $O(n^{2})$。
- 斐波那契堆优化，需要 $O(m+n\log n)$。
对于有负权重的边的图，有 Bellman-Ford algorithm $O(nm)$。

单源最短路，2025 Duan Ran 等人改进到 $O(m\log ^{2 / 3}n)$。
## 平面图（Planar Graphs）

如果一个图可以被画在一个平面上，使得没有交叉的边，那么它就叫平面图（Planar Graph），这个画法就是这个图的平面表示（Planar representation）。
例如 $K_{4}$ 就是平面图。要证明是平面图，找到一种画法就好。
要证明不是平面图，需要用到一些平面图的**必要条件**，或用 Kuratowski's Theorem。

**欧拉公式（Euler's Formula）**：如果 $G$ 是一个连通的平面图，那么 $r=e-v+2$，其中 $r$ 是平面表示中被图分成的区域个数（面数），$e$ 是边数，$v$ 是顶点数。
- 证明：对边的条数做数学归纳法。
- Base Case：$e=1,v=2,r=1$，满足等式。
- I.H.：$r_{k}=e_{k}-v_{k}+2$ 对 $G_{k}$。
- I.S.：比 $G_{k}$ 多一条边。
  - Case 1：顶点个数不变。这时候 $r_{k+1}=r_{k}+1,e_{k+1}=e_{k}+1,v_{k+1}=v_{k}$，等式仍然成立。
  - Case 2：顶点个数多 1。这时候 $r_{k+1}=r_{k},e_{k+1}=e_{k}+1,v_{k+1}=v_{k}+1$，等式仍然成立。

定义区域的度（degree of a region）：这个区域边界的边数。如果一条边在边界出现了两次，就给度贡献 2。这里也有握手定理： $2e=\sum _{R}\mathrm{deg}(R)$。

**推论 1：** 若 $G$ 是一个连通的简单平面图，且 $v\geq3$，那么 $e\leq3v-6$。
- 每个区域的度至少是 3，那么 $2e=\sum _{R}\mathrm{deg}(R)\geq 3r=3(e-v+2)\implies  e\leq3v-6$。

**推论 2：** 若 $G$ 是一个连通的简单平面图，那么 $G$ 有一个度数不超过 5 的顶点。
- 假设所有顶点的度数都 $\geq6$，那么 $2e=\sum _{v}\mathrm{deg}(v)\geq6v\implies e\geq3v>3v-6$，与推论 1 矛盾。

**推论 3：** 在一个连通的简单平面图中，如果 $v\geq3$ 且**没有长度为 3 的回路**，那么 $e\leq2v-4$。
- 这是因为此时 $\mathrm{deg}(R)\geq4$，于是 $2e=\sum _{R}\mathrm{deg}(R)\geq4r=4(e-v+2)\implies e\leq2v-4$。

$K_{5}$ 不是平面图，可以由推论 1 看出。$K_{3,3}$ 不是平面图，可以由推论 3 看出。

**推论：** 柏拉图多面体（Platonic Solid） / 正凸多面体 只有 5 种，面数分别为 $4,6,8,12,20$。
- 两个握手定理得到 $pr=qv=2e$，
- 欧拉公式得到 $r=e-v+2$。
- 这几个式子推出 $\frac{1}{p}+ \frac{1}{q}= \frac{1}{2}+\frac{1}{e}$。
- 这里 $p,q\geq3$ 为正整数，要让 $\frac{1}{p}+\frac{1}{q}> \frac{1}{2}$，$p$ 和 $q$ 的取值就只有 $(3,3),(3,4),(4,3),(3,5),(5,3)$ 这五组，对应五种正多面体。
![[Graph Theorem - 图论-14.png]]凸多面体可以做平面嵌入，也就是说，选定一个面无限扩大，让其他顶点向上面做投影。所以它们是平面图，适用于欧拉公式。

**Kuratowski's Theorem：** 一个图是非平面图，**当且仅当**它有一个同胚于 $K_{3,3}$ 或 $K_{5}$ 的子图。
- 同胚（Homeomorphic）：如果一个图是平面图，那么对它做一次 elementary subdivision，也就是把一条边 $\{ u,v \}$ 换成 $\{ u,w \},\{ w,v \}$，其中 $w$ 是一个新顶点，那么得到的图也是平面图。两个图如果都可以从同一个图经过一系列这样的操作得到，那么说它们同胚。


应用：集成电路设计，路网设计

## 图染色（Graph Coloring）

**四色定理（Four-color theorem）：** 任意一个地图可以用 4 个颜色染色，使得相邻的地区颜色不同。（1976, the first computer-aided proof）

定义一个简单图的 **染色（coloring）：** 对每一个顶点赋一个颜色，使得相邻的顶点颜色不同。
定义 **染色数（chromatic number）：** 染色一个图至少需要的颜色种类数，记为 $\chi(G)$.

那么四色定理指出：任何平面图的染色数不大于 4。
四色定理的证明十分复杂。

六色定理的证明：
- 不失一般性，假设图是连通的。
- 对顶点个数做归纳法。
- Base Case：对于一个顶点，用任意颜色染色即可。
- I.H.： $\leq k$ 个顶点的平面图可以做 6-染色。
- I.S.：对于 $k+1$ 个顶点的平面图，由上面对平面图的推论，存在一个顶点 $v$ 使得 $\mathrm{deg}(v)\leq5$，那么删掉这个顶点和关联的边，剩下的 $k$ 个顶点可以 6-染色，加回这个顶点，因为它只和 5 个颜色相邻，它还有一个颜色可以选，所以这个图也可以 6-染色。

五色定理的证明：
- 前面与六色定理一样，还是选取那个 $\mathrm{deg}(v)\leq5$ 的顶点 $v$，剩下的 $k$ 个顶点可以 5-染色，加回这个顶点，接下来对这个顶点进行分类讨论。
- 如果这个顶点度数 $\leq4$，那么它还有颜色可以选。
- 如果这个顶点度数恰是 5，但相邻的顶点没有用尽 5 种颜色，那也还有颜色可以选。
- 如果这个顶点度数恰是 5，但相邻的顶点用尽了 5 种颜色，这种情况就没得选了。考虑只用颜色1 或颜色 3 染色的顶点构成的子图。一种情况是，与 $v$ 相连的染颜色 1 和 颜色 3 的那两个点在子图中不连通，那么我们可以没有冲突地把其中一边的 1, 3 进行互换，这样就省出了一种颜色：
![[Graph Theorem - 图论-15.png|625]]
- 另一种情况是，那两个点形成了回路，那么我们考虑颜色 2 和颜色 4 染色的子图，那么与 $v$ 相连的染颜色 2 和颜色 4 的两个点之间不会有回路（否则图就不是平面图，因为被 1 和 3 的回路围住了）。那对 2 和 4 的其中一个路径上顶点颜色交换一下就省出来了。图会长这样：
![[Graph Theorem - 图论-16.png]]一些特殊图的染色数：
- $\chi(K_{n})=n$
- $\chi(K_{m,n})=2$（二分图）
- $\chi(C_{2k})=2$（二分图）
- $\chi(C_{2k+1})=3$

应用：考试时间安排，信道分配

判定性图染色（判定 $\chi(G)\leq k$，$k\geq 3$）是 NPC 问题。

## 树

树（tree）是一个**连通且无环**的无向图。
**定理：** 一个无向图是树，当且仅当任意两个顶点之间都有唯一的简单路径。
有根树（rooted tree）：选定一个顶点作为根。
在有根树中，就定义 parent, child, sibling, ancestor, descendant, leaf, internal vertex, subtree 这些概念。

$m$ 叉树（$m$-ary tree）：每个 internal vertex 的 children 不超过 $m$ 个。
满 $m$ 叉树（full $m$-ary tree）：每个 internal vertex 的 children 恰好是 $m$ 个。
一个有 $i$ 个内部节点的满 $m$ 叉树的顶点个数 $n=im+1$。另外有 $n=i+l$，其中 $l$ 为叶子节点个数。于是 $n,i,l$ 之间可以二推一。

定义有根树中顶点的 level：它到根的路径长度。
height $h$：所有顶点 level 的最大值。
对于 $m$ 叉树，定义 balanced：所有叶子节点的 level 为 $h$ 或 $h-1$。
定理：$m$ 叉树最多有 $m^{h}$ 个叶子节点。（归纳证明）
推论：对于 $m$ 叉树，$h\geq \lceil \log _{m}l \rceil$。若 full & balanced，则取等。

树有三种遍历方式：前序遍历，中序遍历，后序遍历（preorder, inorder, postorder traversal）
可以通过递归定义。这也等价于：画一个包裹线，前序就是在第一次碰到某个点就访问，中序就是第二次，后序就是最后一次。
![[Graph Theorem - 图论-17.png|426]]表达式树：一个二叉树，叶子节点是操作数，内部节点是运算符。那么根据对树的遍历方式不同，就会有表达式的不同记号：前缀（Prefix / Polish），中缀（Infix），后缀（Postfix / reverse Polish notation）。中缀需要加括号（否则有歧义），前缀和后缀都不需要，用栈就可以算。

### 生成树（Spanning Tree）

对于一个简单图 $G$，它的一个生成树（spanning tree）是它的一个子图，且是一个包含了 $G$ 所有顶点的树。
**定理：** 一个简单图 $G$ 是连通的，当且仅当它有一个生成树。
- 仅当：若 $G$ 是连通的，只需把所有环破坏了即可得到生成树。
- 当：若有生成树，那 $G$ 显然是连通的，因为这个包含所有顶点的子图都连通了。
找生成树，删边是不高效的，可以不断加边。例如，可以用 DFS 树或 BFS 树作为生成树。

最小生成树（minimum spanning tree, MST）：边权之和最小的生成树。
两个算法：Prim's Algorithm; Kruskal's Algorithm
Prim's Algorithm：维护一个子图 $T$，不断把最小的，且与已经在 $T$ 中的顶点关联的，且不会造成环路的边加到 $T$ 中。时间复杂度：$O(e\log v)$。正确性的归纳证明：
- I.H.: 每次迭代后，$T$ 是某个 MST $M$ 的子图。对于 base case 是显然成立的，因为最开始只有一个顶点在 $T$ 中。
- I.S.：加上了某个边 $e$ 后集合变成了 $T \cup \{ e \}$。若 $e\in M$，那显然 $T \cup \{ e \}\subseteq M$。若 $e\notin M$，如果加边 $e$ 到 $M$ 中就会产生一个回路。由于 $e$ 有一个 $T$ 中的顶点，有一个不在 $T$ 中的顶点，那么，在这个回路中，肯定会有某个其他边 $e'$ 也恰有一个顶点在 $T$ 中。那么把 $M$ 中的 $e'$ 换成 $e$ 得到的 $M'$ 也是一个最小生成树，因为 $w(e)\leq w(e')$。那么 $T \cup \{ e \} \subseteq M'$。

```pseudo
\begin{algorithm}
\caption{Prim's Algorithm.}
\begin{algorithmic}
  \Procedure{Prim}{$G$: weighted connected undirected graph with $n$ vertices}
    \State $T \gets$ a minimum-weight edge
    \For{$i \gets 1$ \To $n - 2$}
      \State $e \gets$ an edge of minimum weight incident to a vertex in $T$ and not forming a simple circuit in $T$ if added to $T$
      \State $T \gets T$ with $e$ added
    \EndFor
    \State \Return $T$ \{$T$ is a minimum spanning tree of $G$\}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

Kruskal's Algorithm：维护一个子图 $T$，不断把最小的，且不会造成环路的边加到 $T$ 中。时间复杂度：$O(e\log e)$。正确性的归纳证明：
- 先定义 $G=(V,E)$ 中的一个结构：每个顶点集 $S\subseteq V$ 定义一个 cut $(S,\overline{S})$。考虑 $S$ 与 $\overline{S}$ 中的边的集合。
- 定理：对于 $(S,\overline{S})$ 中边的集合中具有最小边权的那些边 $E'$，任意的 MST 都包含 $E'$ 中的某个边。

```pseudo
\begin{algorithm}
\caption{Kruskal's Algorithm.}
\begin{algorithmic}
  \Procedure{Kruskal}{$G$: weighted connected undirected graph with $n$ vertices}
    \State $T :=$ empty graph
    \For{$i := 1$ \To $n - 1$}
      \State $e :=$ any edge in $G$ with smallest weight that does not form a simple circuit when added to $T$
      \State $T := T$ with $e$ added
    \EndFor
    \State \Return $T$ \{$T$ is a minimum spanning tree of $G$\}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

