
算法：解决问题或用于计算的，有限序列的精确指令。

>  Algorithm出自“Algoritmi”，这是花拉子米（al-Khwārizmī）的拉丁文译名。

我们关心随着 input size（记作 $n$）变大，运行时间的渐进表现（Asymptotic behavior）。使用大 $O$ 记号表示上界：$f(n)=O(g(n))$ 若
$$
\exists c>0,n_0,\ \forall n>n_0 , \lvert f(n) \rvert\leq c \lvert g(n) \rvert  
$$
结论：$f(x)=\sum_{i=0}^{n} a_{i}x^{i}=O(x^{n})$。（多项式的主项决定增长速度）
- $1+2+\cdots+n=O(n^{2})$
- $n!=O(n^{n})$
- $\log n!=O(n\log n)$
- $\log_{a}n=O(n)$，$a\geq 2$ 为整数
- $n^{a}=O(n^{b})$，$a\leq b$ 为整数
- $n^{a}=O(2^{n})$，$a$ 为整数
- $n^{n}$ 并不是 $O(n!)$ 的。
- 但是，$n\log n=O(\log n!)$。
- 这是因为，$n^{n}\leq(n!)^{2}$。

定理：若 $f_{1}(x)=O(g_{1}(x)),f_{2}(x)=O(g_{2}(x))$，则
-  $(f_{1}+f_{2})(x)=O(\max(\lvert g_{1}(x)\rvert ,\lvert g_{2}(x)\rvert ))$
- $(f_{1}f_{2})(x)=O(g_{1}(x)g_{2}(x))$

类似于大 $O$ 记号，还有表示下界的 $\Omega$ 记号，还有表示渐进同阶的 $\Theta$ 记号。

计算问题（Computational Problem）：定义了输入和输出。
实例（Instance）：一个问题的实例是一组问题所需的所有输入。
正确的算法（Correct Algorithm）： 对所有的输入实例都能给出正确的解答。

时间复杂度（Time complexity）：基础的机器运算（Machine Operations） 的数量。
空间复杂度（Space complexity）：需要的内存量（Amount of memory）。
复杂度实际上是 input size 的函数。
**定义 input size：** 能够编码输入数据所需要的最少的比特数。
- 例如，输入数据是一个整数 $n$，则 input size 就是 $\log_{2}n$。也就是说，朴素的判断合数的算法（试除法）的复杂度实际上是 $O(2^{\text{size}(n)})$。
- 例如，输入数据是一个数组 $a_{1},a_{2},\dots,a_{n}$，则 input size 约为 $n\cdot\log_{2}a$，其中 $a=\max a_i$。元素位宽固定时，表示复杂度只需考虑元素个数 $n$。
- 例如要计算 $a\times b$，可以定义 $t=\log_{2}\max(a,b)$。

**定义** 正函数 $f(n)$ 和 $g(n)$ 是同类的（of the **same type**），若
$$
c_{1}g(n^{a_{1}})^{b_{1}}\leq f(n)\leq c_{2}g(n^{a_{2}})^{b_{2}}
$$
对所有足够大的 $n$。其中 $a_{1},a_{2},b_{1},b_{2},c_{1},c_{2}$ 为正常数。


## P, NP, NPC

对于 **判定性问题（Decision Problems）**，我们对于一个输入数据，最终输出 yes / no 两种结果。若问题为 $L$，输入为 $x$，我们可以记 $x\in L$ 表示结果为 yes，记 $x\notin L$ 表示结果为 no。
- 另外还有 **优化问题（Optimization problem）**，要找到一种最优的答案。一般来说，优化问题会有其对应的判定性问题。   

例如：背包问题及其判定性版本（Knapsack vs. DKnapsack）。 
- 这里的优化问题：找到最大的 $\sum _{i \in T}v_{i}$ 使得 $\sum _{i \in T}w_{i}\leq{}W$。
- 这里的判定性问题：给定 $k$ ，是否存在一个背包中元素的子集 $T$，使得总重量不超过容量 $W$，且总价值至少是 $k$？
- 我们只要解决了优化问题，就可以解决这里的判定性问题（比较 $k$ 与优化的答案即可）。

一般来说，对于互相对应的问题，难度： **Decision Problem $\leq{}$ Optimization Problem**。也就是说，只要能解决优化问题，对应的判定性问题就显然可以解决。**如果我们知道判定性问题是难的，那我们就会知道对应的优化问题也难。** 因此，对判定性问题分类很有意义。

**定义** 一个算法是 **polynomial-time**，若其运行时间是 $O(n^{k})$ 的。这里 $k$ 是与 $n$ 无关的常数，而 $n$ 是问题的 **input size**。
**定义** 一个算法是 **nonpolynomial-time**，若其运行时间不是 $O(n^{k})$ 的，对任意 $k\geq{}0$。

### Class P

**Class P** 包含了所有能在 polynomial time 解决的判定性问题。（也就是说，存在一个 polynomial-time 的算法能判定问题的 yes / no）

证明一个判定性问题在 Class P 里面，只需要找到一个 问题的 polynomial-time 算法。而证明不在这个 Class P 里面，就难得多。

### Class NP

**定义** **证书（Certificate）**：一个对应 yes-input 的特定对象，可以用来证明这个 input 确实是 yes-input。

**Class NP** 包含了所有这样的判定性问题：对于每个 yes-input，都存在一个证书，使得我们可以在 polynomial time 里验证这个输入确实是一个 yes-input。

NP 是 nondeterministic polynomial-time。（另一种定义：能在 nondeterministic Turing machine 上多项式时间解决）。

我们有：
$$
\text{P}\subseteq \text{NP}
$$
而 P 与 NP 是否相等还是悬而未决的。

例：判定合数。这个问题属于 NP。
- 这里的 yes-input 就是合数。
- 证书：一个整数 $a(1<a<n)$，使得 $a\mid n$。
- 给定一个 yes-input，我们用这个证书（整数 $a$）可以在 $O((\log _{2}n)^{2})$ 内检查它确实是 yes-input。因此它是属于 NP 的。
DKnapsack 也属于 NP。验证一个子集，只需要求和即可。

### 归约（Reduction）

 归约（reduction）是问题之间的关系。问题 Q 可以被归约为问题 Q'，若任意问题 Q 的实例都可以被重写为 Q' 的实例。

**例如，** Q：乘两个正数，Q'：加两个数，那么 Q 可以被归约为 Q'，通过一个对数变换：
$$
xy=\exp(\log x+\log y)
$$

**多项式时间归约（Polynomial-Time Reduction）**： 设有问题 $L_{1},L_{2}$，那么 $L_{1}$ 到 $L_{2}$ 的一个多项式时间归约，是一个可在多项式时间内计算的变换 $f$，使得 $f$ 把 $L_{1}$ 的任一 yes-input 映射到 $L_{2}$ 的一个 yes-input，把 $L_{1}$ 的任一 no-input 映射到 $L_{2}$ 的一个 no-input。
![[Algorithm - 算法-1.png|497]]
记作：
$$
L_{1}\leq_{{P}}L_{2}
$$
直观来说这代表 $L_{1}$ 不难于 $L_{2}$。这是因为，有了 $L_{2}$ 的算法，就能得到 $L_{1}$ 的算法：
![[Algorithm - 算法-2.png|585]]
如果 $A_{2}$ 是多项式时间的，那么 $A_{1}$ 也是多项式时间的。这就推出了下面的定理：

**如果 $L_{1}\leq _{P}L_{2}$，且 $L_{2}\in \mathrm{P}$，那么 $L_{1}\in \mathrm{P}$**。

归约有传递性：若$L_{1}\leq _{P} L_{2}$ 且 $L_{2}\leq_P L_{3}$，那么 $L_{1} \leq_P L_{3}$。（把两个归约的函数复合一下）

### Class NP-Complete(NPC)

**Class NPC** 包含了所有符合下列条件的问题 $L$：
- $L\in \mathrm{NP}$
- $\forall L' \in \mathrm{NP}, L'\leq _{P}L$
直观来说这代表 NPC 中包含了 NP 中最难的问题。

定理：对某个 $L\in\text{NPC}$：
- 若 $L \in \mathrm{P}$，则 $\mathrm{NP}=\mathrm{P}$。
- 若 $L \notin \mathrm{P}$，则 $\mathrm{NP}\neq{}\mathrm{P}$。且所有 NPC 里的问题也都不属于 P。
那么，要么所有 NPC 问题都在多项式时间内可解，要么所有 NPC 问题都在多项式时间内不可解。

假如 $\mathrm{P}\neq{}\mathrm{NP}$，那么可以画这样一个集合关系图：
![[Algorithm - 算法-3.png|418]]
### 近似算法（Approximation Algorithm）

对于 NP 问题，有时可以在较快的时间内找到一个近似解。

### SAT 问题

可满足性问题（Satisfiable / SAT Problem）：是否存在一组赋值，能使得一个布尔表达式为真。
- CNF（Conjunctive Normal Form, 括号之间是 $\land$） / DNF（Disjunctive Normal Form, 括号之间是 $\lor$）
- 2-CNF：括号里面是两个 literal。例如 $(x\lor y)\land(\neg x\lor y)\land(x\lor \neg y)$.
- k-CNF：$f_{1}\land f_{2}\land \dots \land f_{n}$，其中 $f_i = y_{i,1} \lor y_{i,2} \lor \cdots \lor y_{i,k}$。

kSAT：判定一个 k-CNF 是否是可满足的。
2SAT 属于 P。图论建模：建立一个图，每个顶点表示一个 literal（变量或变量的否定），且
$$
(x,y)\in E \leftrightarrow \exists \text{ a clause }(\neg x\lor y)
$$
注意到，如果有边 $(x,y)$，那么就会有边 $(\neg y,\neg x)$。
**定理。** 一个 2-CNF $f$ 是不可满足的，当且仅当存在一个变量 $x$ 使得，存在一条从 $x$ 到 $\neg x$ 的路径且存在一条从 $\neg x$ 到 $x$ 的路径。证明：
- “当”：存在路径 $p_{1}:x\to\dots\to \neg x$，$p_{2}:\neg x\to\dots\to x$。对于任意赋值 $\rho$，若 $\rho(x)=T$，那么 $p_{1}$ 上就存在一条边 $(\alpha, \beta)$ 使得 $\rho(\alpha)=T,\rho(\beta)=F$，于是 clause $(\neg \alpha \lor \beta)$ 就为 $F$，于是不可满足。若 $\rho(x)=F$，那么 $p_{2}$ 上就存在这样的边，于是也不可满足。
- “仅当”：通过逆否命题证明。如果不存在这样的路径，那么存在这样的算法来找到一组满足 $f$ 的赋值：不断找到还没有赋值的 literal $\alpha$，如果没有从 $\alpha$ 到 $\neg \alpha$ 的路径，就从 $\alpha$ 出发，把所有可到达的顶点都设为 $T$，把对应的 negation 设为 false。
- 这样的算法是良定义的，因为不会同时存在从 $x$ 到 $y$ 与 $\neg y$ 的路径。若同时存在，那么就存在 $x$ 到 $\neg y$ 与 $\neg y$ 到 $\neg x$ 的路径，于是有 $x$ 到 $\neg x$ 的路径，矛盾！
这个定理也就相当于：可满足等价于对于任意变量 $x$，从 $x$ 到 $\neg x$ 的路径和从 $\neg x$ 到 $x$ 的路径不同时存在。
于是这个判定问题也就相当于对于每个变量去判定是否同时存在 $x$ 到 $\neg x$ 和 $\neg x$ 到 $x$ 的路径。这些判定都是多项式时间内可以完成的。故 2SAT 属于 P。

Cook's Theorem：
$$\mathrm{SAT} \in NPC$$
特别的，$3\mathrm{SAT}\in NPC$。我们会用这个来证明一些问题是 NPC 的：只需证明一个问题属于 NP，且 3SAT 可以归约到它。

### DCLIQUE 问题

clique：$G$ 的一个完全子图。
CLIQUE 问题：找到一个图的最大的 clique。
DCLIQUE 问题：给定一个无向图 $G$ 和整数 $k$，判定是否 $G$ 有一个大小为 $k$ 的 clique。
**定理：** $\mathrm{DCLIQUE}\in NPC$。
- 证明 $\mathrm{DCLIQUE}\in NP$：证书 certificate 就是一个顶点集 $V'\subseteq V$，且 $\lvert V' \rvert=k$，那么可以在多项式时间内验证它可以是一个完全子图：只需验证它们之间的边都在 $E$ 中。
- 证明 $\mathrm{3SAT}\leq _{P}\mathrm{DCLIQUE}$：需要找一个多项式时间的从 $3\mathrm{SAT}$ 到 $\mathrm{DCLIQUE}$ 的变换。对于一个 $k$ 个 clauses 的 $\mathrm{3SAT}$ 的 input，定义这样一个图：clause 内部没有连边，clause 之间的顶点都有连边，除了一个变量和它的 negation 不连边。于是一个 satisfiable 赋值可以映射到一个大小为 $k$ 的 clique，clique 也可以反过来对应到一个赋值。下图是一个 $3$ 个 clause 的情况，对应
$$
\phi = C_1 \wedge C_2 \wedge C_3
$$
$$
C_1 = (x_1 \vee \neg x_2 \vee \neg x_3), \ C_2 = (\neg x_1 \vee x_2 \vee x_3), \ C_3 = (x_1 \vee x_2 \vee x_3)
$$
![[Algorithm - 算法.png|314]]
### DVC 问题

顶点覆盖（vertex cover）：一个顶点集，使得图中的每条边都关联了至少一个集合中的顶点。
VC 问题：找到一个图的最小的顶点覆盖。
DVC 问题：顶点覆盖问题的判定性版本，即判定是否存在一个大小为 $k$ 的顶点覆盖。
**定理：** $\mathrm{DVC}\in NPC$。
- 证明 $\mathrm{DVC}\in NP$：证书 certificate 就是一个大小为 $k$ 的顶点集 $C$，暴力检查这是否是一个顶点覆盖是多项式时间 $O(ke)$ 的。
- 证明 $\mathrm{DCLIQUE}\leq _{P}\mathrm{DVC}$：对于 $\mathrm{DCLIQUE}$ 的输入 $G=(V,E)$，考虑它的补图（complement graph）$\overline{G}=(V,\overline{E})$ ，那么一个 $G$ 中大小为 $k$ 的 clique $C$ 就等价于一个 $\overline{G}$ 中大小为 $\lvert V \rvert-k$ 的顶点覆盖 $V\setminus C$。（另外，也等价于 $\overline{G}$ 中的大小为 $k$ 的独立集）。
![[Algorithm - 算法-4.png|541]]
VC 问题的一个近似算法：不断拿出两端顶点**都还没有被选**的边，把它的两端顶点选进顶点覆盖中。

```pseudo
\begin{algorithm}
\caption{Approx-Vertex-Cover($G=(V, E)$)}
\begin{algorithmic}
  \Procedure{Approx-Vertex-Cover}{$G=(V, E)$}
    \State $C =$ empty-set;
    \State $E' = E$;
    \While{$E'$ is not empty}
      \State let $(u, v)$ be any edge in $E'$ \Comment{$(*)$};
      \State add $u$ and $v$ to $C$;
      \State remove from $E'$ all edges incident to $u$ or $v$;
    \EndWhile
    \Return $C$;
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

**定理：** 这个算法是一个 2-approximation 算法，即
$$
\frac{\lvert C \rvert}{\lvert C^{*} \rvert} \leq2
$$
证明：
- 观察到这个算法会选择到的边集是一个极大匹配 $M$，也就是说，$M$ 中没有两条边关联同一个顶点。所以一个点最多只能覆盖 $M$ 中的一条边。
- 最优的顶点覆盖必须覆盖 $M$ 中的每条边，所以 $\lvert C^{*} \rvert \geq \lvert M \rvert$。而这个算法会返回一个大小为 $2\lvert M \rvert$ 的顶点集。因此 $\lvert C \rvert\leq2\lvert C^{*} \rvert$。