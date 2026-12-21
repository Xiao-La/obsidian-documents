## 群（Group）

**群（Group）**：一个集合 $G$，有 **一个** 二元运算 $*$，符合以下四个条件：
- **封闭性（Closure）：** $a,b\in G\to a*b=c \in G$
- **结合律（Associativity）：** $(a*b)*c=a*(b*c)$
- **单位元（Identity Element）：** 存在唯一的元素 $1_{e}$，使得对任意 $a\in G$，有 $a*1_{e}=a$
- **逆元（Inverse）：** 对任意 $a\in G$，都存在一个元素 $a^{-1}$，使得 $a*a^{-1}=1_{e}$
记作 $(G,*)$。

例如，这些都是群：
- $(\mathbb{Z},+),(\mathbb{Q},+), (\mathbb{R},+),(\mathbb{M}_{n\times n},+),(\mathbb{Q}^{*},\times),(\mathbb{R}^{*},\times)$
- General Linear Group：所有可逆 $n$ 阶矩阵的集合，在矩阵乘法上是群。

**阿贝尔群（Abelian Group）：** 若 $*$ 运算满足可交换性。

### 置换群（Permutation Group）

令 $s_{n}= \langle 1,2, \dots,n \rangle$，记 $P_{n}$ 为 $s_{n}$ 的所有排列组成的集合。
对 $\pi,\rho \in P_{n}$，定义一种运算 $\pi \circ \rho$，就是用 $\pi$ 来重排 $\rho$。
那么，$(P_{n},\circ)$ 是一个群，我们称为置换群（Permutation Group）。
置换群不是阿贝尔群。

置换群与置换矩阵**一一对应**。所以这里的运算 $\circ$ 可以看成对应的置换矩阵的 **矩阵乘法**。

## 环（Ring）

若 $(R,+)$ 是一个阿贝尔群，那么我们再定义一个运算 $\times$，使得：
- **封闭性（Closure）：** $R$ 对 $\times$ 封闭。
- **结合律（Associativity）：** $(a\times b)\times c=a\times(b\times c)$
- **分配律（Distributivity）：** $a\times(b+c)=a\times b+a\times c$，且 $(a+b)\times c=a\times c+b\times c$
那么我们说 $(R,+,\times)$ 是一个环（Ring）。

**交换环（Commutative Ring）：** 若 $\times$ 运算满足可交换性。

**整环（Integral Domain）：** 若一个**交换环**符合两个性质：
- **乘法单位元（Identity Element）：** $a\times1=1\times a=a$
- **非零积（Nonzero Product）：** 若 $a\times b=0$，那么 $a$ 或 $b$ 必有一个是 $0$。

例如 $(\mathbb{Z},+,\times)$ 就是整环。$(\mathbb{Z}_{m},+,\times)$ 是交换环；$m$ 为素数时是整环，为合数时不是整环。

## 域（Field）

若一个**整环**的乘法还满足任意非零元素**存在逆元**，那么说它是一个 **域（Field）**。
即一个集合 $\mathbb{F}$，有两种运算 $+$ 和 $\cdot$，以及零元和单位元 $0$ 和 $1$，使得
- $(\mathbb{F},+)$ 是一个阿贝尔群，单位元为 $0$。
- $(\mathbb{F}^{*},\cdot)$ 是一个阿贝尔群，单位元为 $1$。
- $0\cdot a=a\cdot0=0\forall a\in \mathbb{F}$。
- $a\cdot(b+c)=a\cdot b+a\cdot c$。

$(\mathbb{Q},+,\times),(\mathbb{R},+,\times)$ 是域，而且叫 **无限域（Infinite field）**。
$(\mathbb{Z}_{p},+_{p},\times _{p})$ 叫做素数域（Prime field）。

**有限域（Finite Field）** ：若 $\mathbb{F}$ 为有限集合。
- 素数域 $\mathbb{F}_{p}$：$\mathbb{Z}_{p}$ 配上模 $p$ 意义的加法和乘法。
对于一个有限域 $\mathbb{F}$，定义 $S_{r}=1+1+ \dots + 1$（$r$ 个 $1$）。
- 必然会存在一个 $r$ 使得 $S_{r}=0$，否则就和有限性矛盾了。
- 令 $p$ 为最小的使得 $S_{p}=0$ 的正整数。$p$ 一定是一个质数！
- 若 $p=a\cdot b$，其中 $0<a,b<p$，那么由分配律，$0=S_{p}=S_{a}\cdot S_{b}$，那么 $S_{a}$ 或 $S_{b}$ 肯定有一个是 $0$，与 $p$ 最小矛盾！
- 把 $p$ 叫做 $\mathbb{F}$ 的 characteristic。
- 子集 $\{ 0,S_{1},S_{2}, \dots, S_{p-1} \} \subseteq \mathbb{F}$，是同构于（isomorphic）$\mathbb{F}_{p}$ 的。
有限域的元素个数都是素数幂 $p^{m}$ 个，记为
$$
\mathbb{F}_{p^{m}}\cong \mathbb{F}_{p}^{m}
$$
也就是说同构为一个素数域 $\mathbb{F}_{p}$ 上的 $m$ 维向量空间。

唯一性：对于任意的素数幂 $q$，只有唯一的 $q$ 阶有限域。任何同阶的有限域都是本质相同的。
Binary Field - characteristic-2 有限域 $\mathbb{F}_{2^{m}}$
- 元素定义为 $\mathbb{F}_{2}$ 上度数 $\leq m-1$ 的多项式。
- $\mathbb{F}_{2^m} := \{a_{m-1}x^{m-1} + a_{m-2}x^{m-2} + \cdots + a_2x^2 + a_1x + a_0 : a_i \in \mathbb{F}_2\}$
- 定义一个 $m$ 次的不可约（irreducible polynomial）多项式 $f(x)$，于是域上的乘法就是模 $f(x)$。
- 例如在 $\mathbb{F}_{2}$ 上，$f(x)=x^{4}+1=(x+1)^{4}$ 是可约的，$f(x)=x^{4}+x^{2}+1=(x^{2}+x+1)^{2}$ 是可约的。不过 $f(x)=x^{4}+x+1$ 是不可约的。
- 一方面，$\mathbb{F}_{2^{4}}$ 可以表示成所有 $\mathbb{F}_{2}$ 上的度数 $\leq3$ 的多项式：

|       |           |           |               |
| ----- | --------- | --------- | ------------- |
| $0$   | $z^2$     | $z^3$     | $z^3+z^2$     |
| $1$   | $z^2+1$   | $z^3+1$   | $z^3+z^2+1$   |
| $z$   | $z^2+z$   | $z^3+z$   | $z^3+z^2+z$   |
| $z+1$ | $z^2+z+1$ | $z^3+z+1$ | $z^3+z^2+z+1$ |
- 另一方面，可以找一组基。令 $\alpha$ 是 $f(x)=x^{4}+x+1$ 的一个根，那么它是一个生成元，$\mathbb{F}_{2^{4}}$ 可以表示成：
$$
\begin{array}{lll}
\alpha^0 = 1 & \alpha^1 = \alpha & \alpha^2 \\
\alpha^3 & \alpha^4 = \alpha + 1 & \alpha^5 = \alpha^2 + \alpha \\
\alpha^6 = \alpha^3 + \alpha^2 & \alpha^7 = \alpha^3 + \alpha + 1 & \alpha^8 = \alpha^2 + 1 \\
\alpha^9 = \alpha^3 + \alpha & \alpha^{10} = \alpha^2 + \alpha + 1 & \alpha^{11} = \alpha^3 + \alpha^2 + \alpha \\
\alpha^{12} = \alpha^3 + \alpha^2 + \alpha + 1 & \alpha^{13} = \alpha^3 + \alpha^2 + 1 & \alpha^{14} = \alpha^3 + 1 \\
\alpha^{15} = 1
\end{array}
$$
- 这里 $\langle \alpha ^{3},\alpha ^{2},\alpha, 1 \rangle$ 就是一组 $\mathbb{F}_{2^{4}}$ 的基。

Let $p$ be a prime and $m \ge 2$. Let $\mathbb{F}_p[z]$ denote the set of all polynomials in the variable $z$ with coefficients from $\mathbb{F}_p$. Let $f(z)$ be an *irreducible polynomial of degree $m$ in $\mathbb{F}_p[z]$*.
The elements of $\mathbb{F}_{p^m}$ are the polynomials in $\mathbb{F}_p[z]$ of degree $\le m - 1$:
$$
\mathbb{F}_{p^m} = \{a_{m-1}z^{m-1} + a_{m-2}z^{m-2} + \cdots + a_2z^2 + a_1z + a_0 : a_i \in \mathbb{F}_p\}.
$$
- *Addition*: usual addition of polynomials, with coefficients arithmetic performed in $\mathbb{F}_p$.
- *Multiplication*: performed modulo the polynomial $f(z)$.

- A finite field $\mathbb{F}_{p^m}$ has precisely one subfield of order $p^\ell$ for each positive divisor $\ell$ of $m$.
The elements of this subfield are the elements $a \in \mathbb{F}_{p^m}$ satisfying $a^{p^\ell} = a$; Conversely, every subfield of $\mathbb{F}_{p^m}$ has order $p^\ell$ for some positive divisor $\ell$ of $m$.