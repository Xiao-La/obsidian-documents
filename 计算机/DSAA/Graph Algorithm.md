对于 $G=(V,E)$，记 $\lvert V \rvert=n,\lvert E \rvert=m$。

## 图的表示

- 邻接表（Adjacency-List）：对每个顶点保存一个列表，每个列表 $\mathrm{Adj}[u]$ 存所有与 $u$ 相邻的顶点。
  - 对于有向图，所有邻接表的长度之和为 $m$；对于无向图，为 $2m$。
  - input size：$\Theta(n+m)$。
- 邻接矩阵（Adjacency-Matrix）：一个 $n\times n$ 矩阵，若 $(u,v)\in E$，则 $a_{uv}=1$，否则 $a_{uv}=0$。对于无向图，这是一个对称矩阵。
  - input size：$\Theta(n^{2})$。
我们说一个图是稀疏的（Sparse），若 $m=o(n^{2})$，这时候用邻接表更好。我们说一个图是稠密的（Dense），若 $m=\Theta(n^{2})$，这时候用邻接矩阵更好。

## BFS

广度优先搜索（Breadth-First search / BFS）：从一个源点（source）出发，可以计算出到每个点要经过的最短边数，构建出 BFS 树（breadth-first tree）。我们每次关注已访问和未访问顶点之间的边界（frontier）。使用一个队列来做。每次取出队首的顶点，然后把它的所有邻居加到队尾。
![[Graph Algorithm.png]]具体来说可以给每个顶点赋予一个颜色来表示状态：白色表示未访问，灰色表示已访问但还需要处理，黑色表示已访问且不需要处理了。每个顶点有属性 $v.colour,v.d,v.\pi$，这里 $d$ 表示到 $s$ 的距离， $\pi$ 表示 BFS 树上的 parent 节点。于是伪代码为：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{BFS}{$G, s$}
    \For{each vertex $u \in V \setminus \{s\}$}
      \State $u.\mathit{colour} = \textsc{white}$
      \State $u.d = \infty$
      \State $u.\pi = \textsc{nil}$
    \EndFor
    \State $s.\mathit{colour} = \textsc{gray}$
    \State $s.d = 0$
    \State $s.\pi = \textsc{nil}$
    \State $Q = \emptyset$
    \State \Call{Enqueue}{$Q, s$}
    \While{$Q \ne \emptyset$}
      \State $u =$ \Call{Dequeue}{$Q$}
      \For{each $v \in \mathit{Adj}[u]$}
        \If{$v.\mathit{colour} == \textsc{white}$}
          \State $v.\mathit{colour} = \textsc{gray}$
          \State $v.d = u.d + 1$
          \State $v.\pi = u$
          \State \Call{Enqueue}{$Q, v$}
        \EndIf
      \EndFor
      \State $u.\mathit{colour} = \textsc{black}$
    \EndWhile
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```
运行时间：$O(n+m)$。第一部分的 for loop 是 $\Theta(V)$。第二部分的 while loop，队列操作的次数是 $O(V)$ 的（不是 Big-Theta，因为对于不连通的图，可能有一些顶点不入队），而遍历这些入队的顶点的邻接表需要 $O(V+E)$。
我们说这个运行时间 linear in the input size。

还可以输出最短路径。
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Print-Path}{$G, s, v$}
    \If{$v == s$}
      \State print $s$
    \ElsIf{$v.\pi == \textsc{nil}$}
      \State print “no path from” $s$ “to” $v$ “exists”
    \Else
      \State \Call{Print-Path}{$G, s, v.\pi$}
      \State print $v$
    \EndIf
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

### 正确性证明

令 $\delta(s,v)$ 为 $s$ 到 $v$ 的最短路径长度（边数）。
**Lemma1：** 对每个顶点 $v\in V$，在任意时刻，BFS 算出的 $v.d\geq \delta(s,v)$。
- 所有节点变成灰色前，$v.d=\infty\geq \delta(s,v)$。
- 变灰之后 $v.d$ 等于某个 $s$ 到 $v$ 的路径长度，且 $v.d$ 不再变化。那么，由最短路径的定义 $v.d\geq \delta(s,v)$。
- 如果永远不变灰，也成立。

**Lemma2：** 若 $v_{i}$ 和 $v_{j}$ 在 BFS 的过程中入队，且 $v_{i}$ 比 $v_{j}$ 先入队，那 $v_{j}$ 入队时，有 $v_{i}.d\leq v_{j}.d$。下图可以用来说明：
![[Graph Algorithm-2.png|361]]
**Theorem：** BFS 会访问所有可以从 $s$ 出发得到的顶点，且结束时 $v.d=\delta(s,v)$ 对所有顶点 $v\in V$。
- 反证法。假设存在一些顶点 $v$ 使得 $v.d\neq \delta(s,v)$。
- 令 $v$ 是这些顶点中 $\delta(s,v)$ 最小的那个。
- 那么，由 Lemma 1，有 $v.d>\delta(s,v)$.
- 这里 $v\neq s$，因为 $s.d=0$ 且 $\delta(s,s)=0$。
- 这里 $v$ 可以从 $s$ 出发得到，否则 $\delta(s,v)=\infty$。
- 因此，存在一个从 $s$ 到 $v$ 的长度至少为 $1$ 的路径。
- 假设 $s$ 到 $v$ 的某个 **最短路径** 上，$v$ 的上一个节点是 $u$。
- 那么有 $\delta(s,v)=\delta(s,u)+1$。
- 这里有 $u.d=\delta(s,u)$，因为 $\delta(s,u)<\delta(s,v)$ 且 $v$ 是所有 $v.d=\delta(s,v)$ 的反例中 $\delta(s,v)$ 最小的。
- 于是 $v.d>\delta(s,v)=u.d+1$。
- 这是不可能的，因为，当 $u$ 出队的时候：
  - 若 $v$ 是白的，则 $v.d=u.d+1$。
  - 若 $v$ 是黑的，则 $v.d\leq u.d$（由 Lemma 2，因为这种情况下 $v$ 先入队）。
  - 若 $v$ 是灰的，那么它被某个顶点 $w$ 染灰，且 $w.d\leq u.d$ （因为 $w$ 先入队）且 $v.d=w.d+1$，于是 $v.d=w.d+1\leq u.d+1$。

## DFS

深度优先搜索（Depth-First Search）：总是往深处探索，直到卡住了就回溯。染色和 BFS 相同。再记录时间戳：$v.d,v.f$，表示刚开始访问某个节点的时间和结束访问这个节点的时间。看伪代码就很容易理解了：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{DFS}{$G$}
    \For{each vertex $u \in V$}
      \State $u.\mathit{colour} = \textsc{white}$
      \State $u.\pi = \textsc{nil}$
    \EndFor
    \State $\mathit{time} = 0$
    \For{each vertex $u \in V$}
      \If{$u.\mathit{colour} == \textsc{white}$}
        \State \Call{DFS-Visit}{$G, u$}
      \EndIf
    \EndFor
  \EndProcedure
  \Procedure{DFS-Visit}{$G, u$}
    \State $\mathit{time} = \mathit{time} + 1$
    \State $u.d = \mathit{time}$
    \State $u.\mathit{colour} = \textsc{gray}$
    \For{each $v \in \mathit{Adj}[u]$}
      \If{$v.\mathit{colour} == \textsc{white}$}
        \State $v.\pi = u$
        \State \Call{DFS-Visit}{$G, v$}
      \EndIf
    \EndFor
    \State $u.\mathit{colour} = \textsc{black}$
    \State $\mathit{time} = \mathit{time} + 1$
    \State $u.f = \mathit{time}$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```
这会形成一个 DFS 树（森林）。
运行时间：$\Theta(n+m)$。

**DFS 的性质：**

**括号结构（Parenthesis structure）**
- 如果在 DFS-Visit($u$) 进行时调用了 DFS-Visit($v$)，那么 $v$ 是 $u$ 的后代，且有
$$
u.d<v.d<v.f<u.f
$$
- 如果 $v$ 和 $u$ 交换也成立。
- 否则，$[u.d,u.f]$ 和 $[v.d,v.f]$ 无交，它们互不是后代。
- 直观理解就是这相当于栈的入栈和出栈时间。
![[Graph Algorithm-5.png|256]]
**White-path theorem**
- $v$ 在 DFS 树中是 $u$ 的后代 $\Leftrightarrow$ 在 $u.d$ 这个时刻，$u$ 到 $v$ 存在一个顶点都是白色的路径。
- $\Rightarrow$：如果 $u=v$，那么显然成立，因为此时 $u$ 是白色的，路径只包含这一个顶点。如果 $u\neq v$，那么 $v$ 是真后代，$u.d<v.d$，因此 $v$ 此时是白色的。这对所有的 $u$ 的后代都成立，因此有一个白色的路径。
- $\Leftarrow$：反证法。如果有一个 $u$ 到 $v$ 的白色的路径，假设 $v$ 是路径上**第一个不是 $u$ 的后代的顶点**（如果不是，就考虑那个第一个顶点）。考虑路径上 $v$ 的前驱 $w$，那么 $w$ 是 $u$ 的后代。于是 $w.f\leq u.f$。$v$ 在 $u$ 之后，$w$ 结束之前被访问，所以 $u.d<v.d<w.f\leq u.f$。 于是，括号结构给出，唯一的可能是 $u.d<v.d<v.f<u.f$，也就是说 $v$ 是 $u$ 的后代，矛盾。

### 用 DFS 对边进行分类

对于有向图：
1. Tree edges：DFS 树里有的边。判定条件：边 $(u,v)$ 被发现时，$v$ 是白色的。
2. Back edges：DFS 树中一个顶点指向它的祖先的边。判定条件：边 $(u,v)$ 被发现时，$v$ 是灰色的。
3. Forward edges：DFS 树中一个顶点指向它的后代的非树边。判定条件：边 $(u,v)$ 被发现时，$v$ 是黑色的，且更晚被访问到： $u.d<v.d$。
4. Cross edges：其他边。判定条件：边 $(u,v)$ 被发现时，$v$ 是黑色的，且更早被访问到： $u.d>v.d$。
![[Graph Algorithm-6.png|376]]
**定理：** 对于无向图，每条边要么是 tree edge，要么是 back edge。
- 若 $\{ u,v \}$ 是一个边，不失一般性，设 $u.d<v.d$。
- 那么 $v$ 肯定比 $u$ 结束得更早。
- 如果这条边是从 $u$ 到 $v$ 的方向发现的，那就变成树边。
- 如果是反过来发现的，就是 back edge，因为 $u$ 此时是灰色的（访问到但还没有结束）。

### 用 DFS 判环

可以用 DFS 判定一个图是否是无环图（Acyclic Graph）。
定理：一个图有环（cycle），当且仅当 DFS 发现至少一个 back edge。
- $\Leftarrow$：若有 back edge $(u,v)$，那么 $v$ 是 $u$ 的祖先，于是图中有一个全由树边组成的 $v$ 到 $u$ 的路径，加上 $(u,v)$ 就形成了环。
-  $\Rightarrow$：有环，设 $v$ 是环中第一个被访问的顶点，且环上有边 $(u,v)$，于是在时刻 $v.d$，存在一个 $v$ 到 $u$ 的白色路径。由 white-path theorem，$u$ 是 $v$ 的后代，于是 $(u,v)$ 是一个 back edge。

### 用 DFS 做拓扑排序

对于一个有向无环图（Directed Acyclic Graph, DAG），拓扑排序（topological sort）是一个所有顶点的 linear ordering，使得对于所有边 $(u,v)$，$u$ 都出现在 $v$ 之前。（如果把所有顶点水平排列，那么边都是从左指向右的）

DFS 结束的顺序，反过来就是拓扑序：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Topological-Sort}{$G$}
    \State call \Call{DFS}{$G$} to compute finishing times $v.f$ for each vertex $v$
    \State as each vertex is finished, insert it onto the front of a linked list
    \Return the linked list of vertices
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```
这需要证明：$v.f<u.f$ 对每一条边 $(u,v)$。
- 对于 DFS 中被发现的边 $(u,v)$，当它被发现时，$v$ 不会是灰色的，否则 $v$ 是 $u$ 的祖先且 $(u,v)$ 是 back edge，这就不是一个有向无环图了。
- 如果 $v$ 是白的，它就会变成 $u$ 的后代，于是根据括号性质，有 $v.f<u.f$。
- 如果 $v$ 是黑的，它就已经结束了，$v.f$ 在此刻之前就被设置了，而 $u.f$ 会在之后才被设置，所以 $v.f<u.f$。

### 用 DFS 求 SCCs

（对于有向图）
**强连通图（Strongly Connected Graph）**：任意两个顶点都可以互相到达。
**强连通分量（Strongly connected components, SCCs）**：一些极大的顶点的子集，子集内部的顶点可以互相到达。

很多有向图算法，会在 SCCs 上求解，再合并。

注意到 $G ^{\top}$（把所有边逆转）和 $G$ 具有相同的 SCC。在 $\Theta(n+m)$ 的时间内就可以得到 $G ^{\top}$。于是有这样一个 SCCs 算法：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Strongly-Connected-Components}{$G$}
    \State call \Call{DFS}{$G$} to compute finishing times $v.f$ for each vertex $v$
    \State compute $G^{\top}$
    \State call \Call{DFS}{$G^{\top}$}, but in the main loop of DFS, consider the vertices in order of decreasing $u.f$ (as computed in line 1)
    \State output the vertices of each tree in the depth-first forest formed in line 3 as a separate SCC
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```
也就是说，先跑一遍 DFS，再从结束时间 $f$ 最大到最小的节点为顺序，在反图上再跑一遍，形成的 DFS 森林，每一棵树就是一个 SCC。

**证明：**

从左到右把第一遍产生的 DFS 树画出来：
![[Graph Algorithm-9.png]]
树之间的边只能从右到左，否则在 DFS 的时候就会合并成同一个树。

**找到第一个 SCC。**
第二遍 DFS 从最后一棵树 $T_{l}$ 的根 $r$ 开始；找出的第一个 SCC，就是包含 $r$ 的 SCC，记为 $C$。
我们发现，$C$ 就是 $G ^{\top}$ 中从 $r$ 出发可以到达的所有顶点 $v$ 的集合。
这是因为，在 $G ^{\top}$ 中从 $r$ 出发的 DFS 不会离开 $T_{l}$，因此 $v$ 在 $T_{l}$ 中，于是在 $G$ 中，$r$ 可以到达 $v$。另一方面，由于 $G ^{\top}$ 中 $r$ 到达 $v$，我们知道在 $G$ 中 $v$ 也可以到达 $r$。也就是说， $v$ 与 $r$ 相互连通。

**删掉第一个 SCC。**
$C$ 是一个 $T_{l}$ 的连通的部分，因此删掉它后，$T_{l}$ 会剩下一些子树：
![[Graph Algorithm-10.png|347]]我们发现，剩下的部分，也就是 $T_{1},T_{2}, \dots, T_{l-1}$ 加上那些剩下的子树，恰好是 $G-C$ 这个图的 DFS 森林，而且最重要的是：对 $G$ 进行 DFS 的时间戳可以直接视为对 $G-C$ 进行 DFS 的时间戳（相对顺序不变）！于是可以不断重复这个过程找下一个 SCC。

**通过对 SCC 个数的数学归纳法证明。**
Base Case: 只有一个 SCC，那上面我们证明了它可以正确找到。
I.H.: 假设算法对 $k-1$ 个 SCCs 的图正确。
I.S.: 那么对于 $k$ 个 SCCs 的图，我们先找到它的第一个 SCC，记为 $C$，那么 $G-C$ 就是 $k-1$ 个 SCCs 的图，根据 I.H.，对 $G-C$ 使用这个算法可以正确地找到这些 SCCs！于是对 $k$ 个 SCCs 的图也正确。

## 最小生成树（MST）

一个图的 生成树（spanning tree） 是让所有顶点连通且无环的子图。
要找最小生成树（minimum(-weight) spanning tree），用的是贪心算法，即不断加边，直到形成一个生成树。这如果要是正确的，那么每一步选择的边都应该是 “safe choice”，即选了之后的边集被包含在某个 MST 中。有了这样的 "safe edge"，就有了下面的算法，可以用 loop invariant 来证明正确性。

```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Generic-MST}{$G, w$}
    \State $A = \emptyset$
    \While{$A$ does not form a spanning tree}
      \State find an edge $(u, v)$ that is safe for $A$
      \State $A = A \cup \{(u, v)\}$
    \EndWhile
    \State \Return $A$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

![[Graph Algorithm-11.png]]
定义割（cut）：一个 $V$ 的划分 $(S,V \setminus S)$.
- 如果一条边 (edge) 恰好有一个端点 (endpoint) 位于 S 中，则称该边**横跨 (crosses)** 该割 (cut)。
- 如果边集 A 中没有任何边横跨某个割，则称该割**尊重 (respects)** 边集 A。
- 如果一条边在所有满足某种性质的边中权重 (weight) 最小（例如，在所有横跨该割的边中），则称该边为**轻边 (light edge)**。

那么，什么样的边是 safe choice？**定理：** 对于当前选中的部分 MST $A$ 和一个尊重 $A$ 的割，加一条最小权重的 **横跨边** 是 safe choice。证明：
- 设这里的割是 $(S,V\setminus S)$，加的边是 $(u,v)$，它是横跨这个割的轻边。设 $A\subseteq T$，$T$ 是一个 MST。
- 如果 $(u,v)\in T$，显然成立。
- 如果 $(u,v)\notin T$：由于 $T$ 是一个生成树，那么它里面有 $u$ 到 $v$ 的路径 $p$。把 $(u,v)$ 加到 $T$ 中，就会形成一个环。
- 由于 $u$ 和 $v$ 在割的两边，那么在 $p$ 上，至少会有一个边 $(x,y)$ 横跨这个割。这个边 $(x,y)$ 不在 $A$ 里，因为这个割尊重 $A$。
- 由于在 $T$ 中，$u$ 到 $v$ 的路径是唯一的，删掉 $(x,y)$ 会把 $T$ 断成两半，加回 $(u,v)$ 就会重新连起两半，所以会形成一个新的生成树 $T'=T- \{ (x,y) \} \cup \{ (u,v) \}$。
- 这里 $(u,v)$ 是横跨的轻边，所以 $w(u,v)\leq w(x,y)$。于是 $w(T')\leq w(T)$，因此 $T'$ 一定是个 MST。于是加 $(u,v)$ 是 safe choice：加了它之后， $A$ 仍然被包含在某个 MST 中。
![[Graph Algorithm-12.png|252]]
上面加边的过程中，会形成一个森林 $A$，任选一个树 $T$，那么横跨 $(T,V\setminus T)$ 的轻边就是一个 safe choice。于是只要不断选可以连接孤立的树的轻边即可（把边从小到大排序，如果是可以连接孤立的树的边，就加进去），这就是 Kruskal's Algorithm。
我们需要并查集（Union-Find Set）来判定一条边是否连接了孤立的树：一种支持查找所在集合 Find-Set(u) 以及合并两个集合 Union(u,v) 操作的数据结构。
两种 naive 的实现：
**Linked lists: Find-Set: $O(1)$; Union: $O(n)$** **Disjoint-set Forest: Find-Set: $O(n)$; Union: $O(1)$**
![[Graph Algorithm-13.png]]按秩合并和路径压缩可以用来加速这个 disjoint-set forest：![[Graph Algorithm-14.png]]时间复杂度：$m$ 个操作，$n$ 个元素，运行时间 $O(m \alpha(n))=O(m\log n)$。这里 $\alpha(n)$ 增长很慢，实践中可以认为是常数。

```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Kruskal}{$G, w$}
    \State $A = \emptyset$
    \ForAll{vertex $v \in V$}
      \State make a set $\{v\}$
    \EndFor
    \State sort the edges of $E$ in nondecreasing order by weight $w$
    \For{each edge $(u, v)$ in this order}
      \If{\Call{Find-Set}{$u$} $\ne$ \Call{Find-Set}{$v$}}
        \State $A = A \cup \{(u, v)\}$
        \State \Call{Union}{$u, v$}
      \EndIf
    \EndFor
    \State \Return $A$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

运行时间：$O(e\log e)$。由于 $e\leq v ^{2}$，有 $\log e\leq2\log v$，于是 运行时间也可以写成 $O(e\log v)$。

另一种 safe choice，就是只种一棵树 $A$，然后不断加 $(V_{A},V\setminus V_{A})$ 的轻边（恰有一个顶点在 $A$ 中的边里，权重最小的，这个可以用堆/优先队列维护）。这就是 Prim's Algorithm。

```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Prim}{$G, w, r$}
    \ForAll{vertex $u \in V$}
      \State $u.\mathit{key} = \infty$
      \State $u.\pi = \textsc{nil}$
    \EndFor
    \State $r.\mathit{key} = 0$
    \State $Q = V$
    \State \Call{Build-Min-Heap}{$Q$}
    \While{$Q \ne \emptyset$}
      \State $u =$ \Call{Extract-Min}{$Q$}
      \ForAll{vertex $v \in \mathrm{Adj}[u]$}
        \If{$v \in Q$ and $w(u, v) < v.\mathit{key}$}
          \State $v.\pi = u$
          \State \Call{Decrease-Key}{$Q, v, w(u, v)$}
        \EndIf
      \EndFor
    \EndWhile
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

运行时间：$O(e\log v)$。
## 最短路径（Shortest paths）

若边权非负，那么最短路径问题有最优子结构：一个 $u$ 到 $v$ 的最短路径由 $u$ 到 $w$ 和 $w$ 到 $v$ 的最短路径组成。
最短路径问题分为这几类：
**Single-source shortest paths problem (SSSP)**
**Single-destination shortest paths problem (SDSP)**
**Single-pair shortest-paths problem (SPSP)**
**All-pairs shortest paths problem (APSP)**
对于 SSSP，有 Dijkstra's Algorithm：

```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Dijkstra}{$G, w, s$}
    \State Initialise $d$ and $\pi$ in the usual way.
    \State $S = \emptyset$
    \State $Q = V$
    \While{$Q \ne \emptyset$}
      \State $u =$ \Call{Extract-Min}{$Q$}
      \State $S = S \cup \{u\}$
      \ForAll{vertex $v \in \mathit{Adj}[u]$}
        \If{$v.d > u.d + w(u, v)$}
          \State $v.d = u.d + w(u, v)$
          \State $v.\pi = u$
          \State \Call{Decrease-Key}{$Q, v, v.d$}
        \EndIf
      \EndFor
    \EndWhile
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

这里维护距离的估计 $v.d$，它不小于实际的最短距离。用 Prim's Algorithm 的想法，每次都贪心地加 $V\setminus S$ 中最近的顶点到 $S$ 中，然后用它来更新相邻的顶点。
正确性证明：
- 就是要证明当 $u$ 被加到 $S$ 中时，$u.d=\delta(s,u)$，其中 $\delta(s,u)$ 是 $s$ 到 $u$ 的实际最短路径长度。
- 用反证法。假设 $u\neq s$ 是所有反例中第一个被加到 $S$ 中的，即 $u.d\neq \delta(s,u)$。
- 考虑 $s$ 到 $u$ 的一条最短路 $p$，令 $y$ 是 $p$ 上第一个在 $S$ 之外的顶点，令 $x\in S$ 为 $y$ 的前驱。
- 我们有 $x.d=\delta(s,x)$，而且 $x$ 加到 $S$ 中时，$y.d$ 被设为了 $x.d+w(x,y)=\delta(s,y)$（因为 $p$ 是一条最短的路径，由于最优子结构，$s$ 到 $y$ 的这个路径也是最短的）
- 那么从 $y$ 到 $u$ 的路径 $p_{2}$ 的距离非负，因此 $y.d =\delta(s,y)\leq \delta(s,u)\leq u.d$。
- 由于 $u$ 在 $y$ 之前加入 $S$，有 $u.d\leq y.d$ 。因此 $u.d=y.d$。于是 $u.d=\delta(s,u)$，矛盾。
![[Graph Algorithm-15.png]]运行时间：$O((v+e)\log v)$。如果所有顶点都可达，那么 $v\leq e+1$，可以写成 $O(e\log v)$。