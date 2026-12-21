前置： [[Set and Function - 集合与函数]]


二元关系（Binary Relation）：从集合 $A$ 到 $B$ 的一个二元关系，是它们笛卡尔积 $A\times B$ 的一个子集 $R$。用记号 $aRb$ 表示 $(a,b)\in R$，用记号 $a\not R b$ 表示 $(a,b)\notin R$。

要表示一个关系：可以枚举出 $R$ 里面的所有有序对；也可以用图（箭头）来表示有序对，从而表示关系；也可以用表格/矩阵来表示（对应的分量为 1/0 表示这个有序对是否在关系中）。

关系可以是一对多的。因此，函数都是关系；而关系不总是函数。

定义集合 $A$ 上的关系（relation on a set $A$）为 $A$ 到 $A$ 的一个二元关系。若 $\lvert A \rvert=n$，那么集合 $A$ 上的关系有 $2^{n^{2}}$ 种。

对于一个集合 $A$ 上的关系 $R$，它可能具有一些特别的性质：
- **自反性（Reflexive）：** $(a,a)\in R \,\forall a\in A$。用矩阵表示，就是对角线上全 $1$。个数为 $2^{n^{2}-n}$ 种。
- **反自反性（Irreflexive）：** $(a,a)\notin R\, \forall a\in A$。用矩阵表示，就是对角线上全 $0$。个数为 $2^{n^{2}-n}$ 种。
- **对称性（Symmetric）：** $(a,b)\in R\to(b,a)\in R\, \forall a,b\in A$。用矩阵表示，就是对称矩阵。个数为 $2^{\frac{n^{2}+n}{2}}$。
- **反对称性（Antisymmetric）：** $(a,b)\in R \land(b,a)\in R\to a=b \, \forall a,b\in A$。用矩阵表示，就是对于 $i\neq j$，$m_{ij}=1\to m_{ji}=0$。计数，主对角线上自由，所以是 $2^{n}$；其他，每组对称的位置一共有三种选法：$(1,0),(0,1),(0,0)$，一共有 $\frac{n^{2}-n}{2}$ 组，因此总的个数为 $2^{n}\cdot3^{\frac{n^{2}-n}{2}}$。
- **传递性（Transitive）：** $(a,b)\in R\land(b,c)\in R\to(a,c)\in R \,\forall a,b,c\in A$。
## 等价关系

具有 自反性+对称性+传递性 的关系就是 **等价关系（Equivalence Relation）。**
例如，模 $m$ 同余就是等价关系。

若 $R$ 是 $A$ 上的等价关系，所有与 $a$ 有关系的元素组成的集合叫做 $a$ 的等价类（Equivalence Class），记作 $[a]_{R}$。如果只考虑一个关系，可以直接记作 $[a]$。
$$
[a]_{R}=\{ b:(a,b)\in R \}
$$
所有等价类的 disjoint union 就是原集合 $A$。

定理：若 $R$ 是 $A$ 上的等价关系，那么以下是等价的：
1. $aRb$
2. $[a]=[b]$
3. $[a]\cap[b]\neq \varnothing$。
证明：
- $1\implies2$：若 $x\in[a]$，那么 $(a,x)\in R$，于是 $(x,a)\in R$，由于 $(a,b)\in R$，那么有 $(x,b)\in R$，于是 $(b,x)\in R$，也就是说 $x\in[b]$，所以 $[a]\subseteq [b]$。由对称性，$[b]\subseteq[a]$。于是 $[a]=[b]$。
- $2\implies3$：由 2，得到 $[a] \cap[b]=[a]=[b]$。由自反性，$(a,a)\in R$，于是 $a\in [a]$。那么 $[a]\cap[b]\neq \varnothing$。
- $3\implies1$。不失一般性，设 $c\in[a]\cap[b]$，那么有 $(a,c),(b,c)\in R$，于是 $(c,b)\in R$，从而 $(a,b)\in R$，也就是说 $aRb$。

定义 **划分（partition）：** 集合 $S$ 一些非空子集 $A_{1},A_{2}, \dots, A_{k}$ 是 $S$ 的一个划分，若：
$$
A_{i}\cap A_{j}=\varnothing,i\neq j,\quad \bigcup _{i=1}^{k}A_{i}=S
$$
定理：若 $R$ 是 $A$ 上的等价关系，那么 $A$ 的所有等价类是 $A$ 的一个划分。
- 并起来是 $A$：这个显然，因为 $A$ 里的每个元素都在它自己的等价类里。
- 由上面的定理，如果两个元素的等价类有交集，那么它们就是同一个等价类。

## 偏序

具有 自反性+反对称性+传递性 的关系就是 **偏序（Partial Ordering）。**
一个带有偏序 $R$ 的集合 $S$ 叫做偏序集（Partially Ordered Set / poset），记作 $(S,R)$。
例如 $(\mathbb{R}, \geq)$ 是一个偏序集。正整数上的整除关系也是偏序。

**可比性（Comparability）：** 在一个偏序集 $(S,\preceq)$ 中的两个元素 $a,b$ 是可比的（Comparable），若 $a\preceq b$ 或 $b\preceq a$ 至少有一个成立。

**全序（Total Ordering）：** 在一个偏序集 $(S,\preceq)$ 中的任意两个元素 $a,b$ 都是可比的。那么说 $\preceq$ 是全序，$S$ 是全序集（Totally Ordered Set / Linearly Ordered Set），也叫链（Chain）。

**字典序（Lexicographic Ordering）：** 有两个偏序集 $(A_{1},\preceq _{1})$ 和 $(A_{2},\preceq _{2})$，那么称 $A_{1}\times A_{2}$ 上的字典序 $(a_{1},a_{2})\preceq (b_{1},b_{2})$，定义为要么 $a_{1} \prec _{1}b_{1}$，要么 $a_{1}=b_{1}$ 且 $a_{2}\preceq _{2} b_{2}$。

**Hasse Diagram：** 在偏序的有向图表示中：
- 去掉由自反性得到的边，也就是自环。
- 去掉由传递性得到的边，也就是去掉 $(x,y)$ 若存在 $z$ 使得有边 $(x,z)$ 和 $(z,y)$。
- 去掉箭头，把箭头起始的点放在指向的点的 **下方** 来表示序。
![[Set and Function - 集合与函数-3.png|333]]
定义 $(S,\preceq)$ 的 **极大/极小元（Maximal / Minimal Element） $a$：**  不存在 $b\in S$ 使得 $a\prec b$ / $b\prec a$。
定义 $(S,\preceq)$ 的  **最大/最小元（Greatest / Least Element）$a$：** 任意 $b\in S$ 都有 $b\preceq a$ / $a \preceq b$。
可以用 Hasse Diagram 来找这些。

定义 **上界/下界（Upper Bound / Lower Bound）：** 考虑 $(S,\preceq)$ 的子集 $A$，那么我们说 $u\in S$ 是 $A$ 的一个上界，如果 $a\preceq u$ 对任意 $a\in A$。（下界类似）
进一步可以定义 **最小上界/最大下界（Least upper bound / greatest lower bound）**。

定义 **良序集（Well-Ordered Set）：** $(S,\preceq)$ 的每个非空子集都有**最小元**。

良序集上可以用归纳法（The principle of well-ordered induction）：
- Inductive Step：对任意 $y\in S$，若 $P(x)$ 对任意 $x\in S,x\prec y$ 成立，则 $P(y)$ 成立。
（证明：考虑所有反例组成的集合，一定会有一个最小元，根据 I.S. 这个最小元将会成立）
（不需要 Base Case，因为 I.S. 可以直接推出最小元成立）

定义 **格（Lattice）：** 一个偏序集，其中每一对元素都有最小上界和最大下界。这里第一幅图就是格，第二幅图不是格。
![[Set and Function - 集合与函数-4.png|473]]
有限偏序集上的 **拓扑排序（Topological Sorting）：** 不断取出某个极小元素。这就得到了一个全序。
## 关系运算

关系之间的运算：既然关系实际上是一个集合，那么集合之间的运算（并，交，差）可以作用到关系上。

**复合关系（Composite of Relations）：** $R$ 从 $A$ 到 $B$；$S$ 从 $B$ 到 $C$，那么它们的复合 $S \circ R$ 定义为
$$
(a,b)\in R \land (b,c)\in S\to(a,c)\in S\circ R
$$
- 从 01 矩阵的表示方法看，这相当于矩阵乘法 $M_{R}M_{S}$（这里结果大于 $1$ 的设置为 $1$ 即可）

定义**关系的幂（power relation）**：
$$
R^{1}=R,\quad R^{n+1}=R^{n} \circ R
$$
关于传递性，有**定理**：$A$ 上的关系 $R$ 具有传递性，当且仅当 $R^{n}\subseteq R\, \forall n=1,2,3, \dots$。
证明：
- “当”：令 $n=2$，那么有 $R^{2}\subseteq R$，按照定义，$R$ 具有传递性。
- “仅当”：数学归纳法。
  - Base Case： $n=1$ 时， $R^{1}\subseteq R$ 显然成立。
  - I.H.：$R^{n}\subseteq R$。
  - I.S.：$R^{n+1}=R^{n}\circ R$。由定义，对于任意 $(a,b)\in R^{n+1}$，存在 $x$ 使得 $(a,x)\in R$，以及 $(x,b)\in R^{n}\subseteq R$。那么由 $R$ 的传递性，$(a,b)\in R$。于是 $R^{n+1}\subseteq R$。

## 表示关系

表示 $n$ 元关系的方式：
- 用显式的列表/表格存它的元组。这就是一个关系数据库（Relational Database）。
- 用一个从定义域到 $\{ T,F \}$ 上的函数表示。
表示二元关系的方式：
- 零一矩阵。
- 有向图。
![[Set and Function - 集合与函数-1.png|516]]
## 闭包（Closures of Relations）

**定义。** $S$ 是 $R$ 的**自反闭包**（Reflexive Closure of $R$），当：
- $S$ 包含 $R$。
- $S$ 是自反的。
- $S$ 是最小的（对所有包含 $R$ 的自反关系 $Q$，有 $S\subseteq Q$）。

对于其他性质，也可以类似地定义：
- **对称闭包**（Symmetric Closure）
- **传递闭包**（Transitive Closure）

反自反和反对称不可以定义闭包，因为不能通过添加元素让性质满足。
一般的，可以定义关系 $R$ 关于性质 $P$ 的闭包：最小的包含 $R$ 且满足性质 $P$ 的集合 $S$。

自反闭包和对称闭包是容易找的，添加主对角线/对称位置缺失的部分即可。
而传递闭包没那么直观，可以看有向图：找传递闭包，就相当于在有向图中，把所有连通的 pair 加进去。

定义有向图中的路径（Path）是一系列边 $(x_{0},x_{1}),(x_{1},x_{2}), \dots, (x_{n-1},x_{n})$，其中 $n\geq0$。若$x_{0}=x_{n}$，那么说这个路径是一个回路（Circuit / Cycle）。
**定理：** $R$ 是 $A$ 上的一个关系，那么存在一个从 $a$ 到 $b$ 的长度为 $n$ 的路径，当且仅当 $(a,b)\in R^{n}$。证明：
- 数学归纳法。Base Case： $n=1$，根据定义，$(a,b)\in R$，当且仅当有路径 $a\to b$。
- I.H.：$(a,b)\in R^{n}$ 当且仅当有路径 $\overbrace{a\to\dots\to b}^{n}$。
- I.S.：$(a,b)\in R^{n+1}=R^{n}\circ R$ 当且仅当存在 $x$ 使得 $(a,x)\in R,(x,b)\in R^{n}$，那么根据归纳假设，这等价于存在路径 $\underbrace{a\to \overbrace{x\to\dots\to b}^{n}}_{n+1}$。

定义 关系 $R$ 的 **连通关系（Connectivity Relation）：**
$$
R^{*}= \bigcup _{k=1}^{\infty}R^{k}
$$
这也就是 $R$ 所有长度的所有路径的起终点组成的关系。

**引理：** 若 $\lvert A \rvert=n$，那么，若存在一个 $a$ 到 $b$ （$a\neq b$）的路径，就会有一个长度 $\leq n-1$ 的路径。
- 证明：把路径上的所有回路删掉，那么每个顶点最多被访问一次，只有 $n$ 个顶点，最长路径就只有 $n-1$。
于是连通关系可以写成：
$$
R^{*}= \bigcup _{k=1}^{n} R^{k}
$$
**定理：** $R$ 的传递闭包（Transitive Closure）就是它的连通关系（Connectivity Relation） $R^{*}$。
证明：需要分别考虑传递闭包的三条定义。
- $R^{*}$ 显然包含 $R$。
- $R^{*}$ 是传递的。
  - 证明：对任意 $(a,b),(b,c)\in R^{*}$，我们知道 $a$ 到 $b$ 有一个路径，$b$ 到 $c$ 有一个路径，把路径连起来，就得到有一个 $a$ 到 $c$ 的路径，于是 $(a,c)\in R^{*}$。
- $R^{*}\subseteq S$ 对任意包含 $R$ 的传递的关系 $S$。
  - 证明：假设 $S$ 是一个包含 $R$ 的传递的关系。由上面的定理，$S^{n}\subseteq S$ 对任意 $n\geq 1$ 成立，于是 $S^{*}\subseteq S$。
  - 又因为 $R\subseteq S$，所以 $R^{n}\subseteq S^{n}$，从而 $R^{*}\subseteq S^{*}\subseteq S$。

找传递闭包的算法：
- 考虑零一矩阵 $\boldsymbol{M}_{R}$。
- 那么传递闭包对应矩阵就是 $\boldsymbol{M}_{R^{*}}= \boldsymbol{M}_{R}\lor\boldsymbol{M}_{R}^{[2]}\lor \dots \lor\boldsymbol{M}_{R}^{[n]}$（$\boldsymbol{M}_{R}^{[k]}$ 是布尔矩阵乘积的 $k$ 次幂，$\lor$ 是逐项取或）。
- 硬算是 $\Theta(n^{4})$ 的，若矩阵乘法视为 $\Theta(n^{3})$。
- 改进的算法：Roy-Warshall（$\Theta(n^{3})$），类似于 Floyd，不断引入第 $k$ 个节点（$k=1,2, \dots n$），看能不能改善连通性（让更多的边连通），这样迭代到 $k$ 的时候就求出了中间只经过编号 $\leq k$ 的节点的连通性。
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Roy-Warshall}{$\boldsymbol{M}_R$}
    \State $W = \boldsymbol{M}_R$
    \For{$k=1$ \To $n$}
      \For{$i=1$ \To $n$}
        \For{$j=1$ \To $n$}
          \State $w_{\mathit{ij}}=w_{\mathit{ij}}\lor(w_{\mathit{ik}}\land w_{\mathit{kj}})$
        \EndFor
      \EndFor
    \EndFor
    \Return $W$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

## $n$ 元关系与数据库

$R:A_{1},A_{2}, \dots, A_{n}$，定义为 $R\subseteq A_{1}\times A_{2}\times\dots \times A_{n}$。
- $A_{i}$ 叫 $R$ 的定义域（Domains）
- $R$ 的度（degree）为 $n$。
- 若对于定义域 $A_{i}$ 中的任意元素 $a_{i}$，$R$ 包含至多一个 $n$ 元组 $(\dots,a_{i},\dots)$，那么称 $R$ 在定义域 $A_{i}$ 上是功能性的（Functional）。

**主键（Primary Key）：** 若 $R$ 在 定义域 $A_{i}$ 上是功能性的，就说 $A_{i}$ 是主键。
类似的，有**复合键（Composite Key）**： 把上面主键的定义，换成对一个定义域的集合 $\{ A_{i},A_{j}, \dots \}$，$R$ 包含至多一个 $n$ 元组 $(\dots, a_{i}, \dots, a_{j}, \dots)$。

可以用 E-R 图表示关系数据库（Entity-Relationship）![[Set and Function - 集合与函数-2.png|550]]若 $A=A_{1}\times A_{2}\times \dots \times A_{n}$ 上有一个关系 $R$，那么有一些运算符：
- 选择（Selection Operator）：定义一个条件 $C:A\to \{ T,F \}$。那么选择就是选出关系中满足这个条件的一些行：
$$
s_{C}(R)=\{ a\in R \mid C(a)=T \}
$$
- 投影（Projection Operator）：令一系列 $1$ 到 $n$ 之间的下标 $\{ i_{k} \}=(i_{1},i_{2}, \dots, i_{m})$，那么投影就是保留这些下标对应的一些列：
$$
P_{\{ i_{k} \}}: A\to A_{i_{1}}\times A_{i_{2}}\times \dots \times A_{i_{m}}
$$
$$
P_{\{ i_{k} \}}(a_{1},a_{2}, \dots, a_{n}) = (a_{i_{1}},a_{i_{2}},\dots,a_{i_{m}})
$$
- 合并（Join Operator）：若 $R_{1}$ 中有 $(A,B)$，$R_{2}$ 中有 $(B,C)$，那么合并的关系 $J(R_{1},R_{2})$ 中就有 $(A,B,C)$。
