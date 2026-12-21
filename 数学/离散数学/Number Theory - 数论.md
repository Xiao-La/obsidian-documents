以下讨论整数；标准除法的除数、同余的模数取正整数。

## 整除与同余

**整除（Divisibility）。** 若 $a\neq 0$ 且 $b=ak$，则称 $a$ 整除 $b$，记作 $a\mid b$。

$1$ 到 $n$ 中能被 $d$ 整除的数一共有 $\lfloor n / d \rfloor$ 个。（$0<kd\leq{}n$）。

性质：
- $a\mid b,a\mid c\to{}a\mid (b+c)$
- $a\mid b\to a\mid bc$
- $a\mid b,b\mid c\to{}a\mid c$
结合这些性质，推出：
$$
a\mid b,a\mid c\to{}a\mid mb+nc
$$
（整除两个数，那么也整除它们的线性组合）

标准除法：对 $a,d$，存在唯一的 $q,r$ 其中 $0\leq{}r<d$，使得 $a=dq+r$。$d$ 是除数（divisor），$q$ 是商（quotient），$a$ 是被除数（dividend），$r$ 是余数（remainder）。
- 记 $q=a \,\mathrm{ div}\,d$，$r=a\bmod d$

同余（Congruent）：若 $m \mid a-b$，那么 $a$ 与 $b$ 模（modulo） $m$ 同余，记作
$$
a\equiv{}b\pmod{m}
$$
这里 $m$ 叫做模数（modulus）。
由定义：
$$
a\equiv{}b\pmod{m}\Leftrightarrow{} \exists k,a=b+km
$$
也可证：
$$
a\equiv{}b\pmod{m}\Leftrightarrow{} a\bmod m=b\bmod m
$$
若 $a\equiv{}b \pmod{m}$ 和 $c\equiv{}d \pmod{m}$，那么有
$$
a+c\equiv{}b+d \pmod{m}
$$
$$
ac\equiv{}bd\pmod{m}
$$

推论：若 $m$ 是一个正整数，则
$$
(a+b)\bmod m=((a\bmod m)+(b\bmod m))\bmod m
$$
$$
ab\bmod m = ((a\bmod m)(b\bmod m))\bmod m
$$
## 整数的表示

常用这些进制：Decimal (base 10), Binary (base 2), Octal (base 8), Hexadecimal (base 16)。
令 $b>1$ 是一个整数。那么 $n$ 的 base-$b$ 展开就是
$$
n=\sum _{i=0}^{k} a_{i}b^{i}
$$
这里整数 $0\leq a_{i}<b$，那么可以写成
$$
n=(a_{k}a_{k-1}\dots a_{0})_{b}
$$
- 从其他进制转 $10$ 进制，只需根据定义计算即可。
- 在 $2,8,16$ 进制内互转，只需要 grouping：
$$
\begin{aligned}
&(101011111)_{2}=(\underline{101}\,\overline{011}\,\underline{111})_{2}=(537)_{8} \\
&(7016)_{8}=(\underline{111}\,\overline{000}\,\underline{001}\,\overline{110})_{2}=(\underline{1110}\,\overline{0000}\,\underline{1110})_{2}=(E0E)_{16}
\end{aligned}
$$
由于：
$$
\begin{aligned}
n&=a_{k}b^{k}+a_{k-1}b^{k-1}+\dots+a_{2}b^{2}+a_{1}b+a_{0} \\
&=b(a_{k}b^{k-1}+a_{k-1}b^{k-2}+\dots+a_{2}b+a_{1})+a_{0} \\
&=b(b(a_{k}b^{k-2}+a_{k-1}b^{k-3}+\dots+a_{2})+a_{1})+a_{0} \\
&=\dots
\end{aligned}
$$
那么要从 $n$ 构造它的 base-$b$ 展开，就相当于不停去除以 $b$，取余数，就得到了 $b$ 进制下的低位到高位。

二进制的加法，乘法运算：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Add}{$a, b$: positive integers}
    \State \Comment{the binary expansions of $a$ and $b$ are $(a_{n-1}, a_{n-2}, \ldots, a_0)_2$ and $(b_{n-1}, b_{n-2}, \ldots, b_0)_2$, respectively}
    \State $c = 0$
    \For{$j = 0$ \To $n - 1$}
      \State $d = \lfloor (a_j + b_j + c)/2 \rfloor$
      \State $s_j = a_j + b_j + c - 2d$
      \State $c = d$
    \EndFor
    \State $s_n = c$
    \Return $(s_0, s_1, \ldots, s_n)$ \Comment{the binary expansion of the sum is $(s_n, s_{n-1}, \ldots, s_0)_2$}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```
$O(n)$ bit additions

```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Multiply}{$a, b$: positive integers}
    \State \Comment{the binary expansions of $a$ and $b$ are $(a_{n-1}, a_{n-2}, \ldots, a_0)_2$ and $(b_{n-1}, b_{n-2}, \ldots, b_0)_2$, respectively}
    \For{$j = 0$ \To $n - 1$}
      \If{$b_j == 1$}
        \State $c_j = a$ shifted $j$ places
      \Else
        \State $c_j = 0$
      \EndIf
    \EndFor
    \State \Comment{$c_0, c_1, \ldots, c_{n-1}$ are the partial products}
    \State $p = 0$
    \For{$j = 0$ \To $n - 1$}
      \State $p = p + c_j$
    \EndFor
    \Return $p$ \Comment{$p$ is the value of $ab$}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```
$O(n^{2})$ shifts and $O(n^{2})$ bit additions

这是因为：
$$
ab=b_{0}(a\cdot2^{0})+b_{1}(a\cdot2^{1})+\dots+b_{n-1}(a\cdot2^{n-1})
$$
那么只需要把 $b_{j}=1$ 的那些 $a$ 的移位加起来。

一个朴素的除法：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Division-Algorithm}{$a$: integer, $d$: positive integer}
    \State $q = 0$
    \State $r = \vert a \vert$
    \While{$r \ge d$}
      \State $r = r - d$
      \State $q = q + 1$
    \EndWhile
    \If{$a < 0$ and $r > 0$}
      \State $r = d - r$
      \State $q = -(q + 1)$
    \EndIf
    \Return $(q, r)$ \Comment{$q = a$ \textbf{div} $d$ is the quotient, $r = a$ \textbf{mod} $d$ is the remainder}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```
$O(q \log a)$ bit operations. But there exist more efficient algorithms with complexity $O(n^{2})$, where $n = \max(\log a, \log d)$

补充：若 $a<0$ 且恰好整除（$r=0$），上面的算法中还需令 $q=-q$。
可以通过分治来优化：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Division2}{$a, d \in \mathbb{N}, d \ge 1$}
    \If{$a < d$}
      \Return $(0, a)$
    \EndIf
    \State $(q, r) =$ \Call{Division2}{$\lfloor a/2 \rfloor, d$}
    \State $q = 2q$
    \State $r = 2r$
    \If{$a$ is odd}
      \State $r = r + 1$
    \EndIf
    \If{$r \ge d$}
      \State $r = r - d$
      \State $q = q + 1$
    \EndIf
    \Return $(q, r)$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

这相当于把 $a=dq+r$ 写成 $a / 2=d \cdot q / 2+r / 2$，然后去处理奇偶性细节。每次缩小一半，所以这个是 $O(\log q \log a)=O(n^{2})$ 的。

模指数算法：
```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Modular-Exponentiation}{$b$: integer, $n = (a_{k-1}a_{k-2} \ldots a_1 a_0)_2$, $m$: positive integers}
    \State $x = 1$
    \State $\mathit{power} = b \bmod m$
    \For{$i = 0$ \To $k - 1$}
      \If{$a_i == 1$}
        \State $x = (x \cdot \mathit{power}) \bmod m$
      \EndIf
      \State $\mathit{power} = (\mathit{power} \cdot \mathit{power}) \bmod m$
    \EndFor
    \Return $x$ \Comment{$x$ equals $b^{n} \bmod m$}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```

复杂度是 $O((\log m) ^{2}\log n)=O(n^{3})$。
这是因为：
$$
b^{n}=b^{a_{k-1}2^{k-1}}\cdot b^{a_{k-2}2^{k-2}}\cdot\dots \cdot b^{a_{1} 2^{1}} b^{a_{0}}
$$
注意这里 $a_{i}\in \{ 0,1 \}$，然后 $b^{2^{k-1}}=(b^{2^{k-2}})^{2}$。那么我们不断把 $b$ 平方，然后在 $a_{i}=1$ 的时候就乘到答案里去。

## 素数与合数

唯一分解定理 / 算术基本定理：每个大于 $1$ 的整数都可以用唯一的方式写成：一个素数，或按不减的顺序排列的至少两个素数的乘积。

若 $n$ 是合数，则存在一个 $\leq \sqrt{n}$ 的素因子（prime divisor）。

$\gcd(a,b)$：最大公因数。
$\operatorname{lcm}(a,b)$：最小公倍数。
若把 $a,b$ 用算术基本定理分解了，那么
$$
\gcd(a,b)=p_{1}^{\min(a_{1},b_{1})}p_{2}^{\min(a_{2},b_{2})}\dots p_{n}^{\min(a_{n},b_{n})}
$$
$$
\operatorname{lcm}(a,b)=p_{1}^{\max(a_{1},b_{1})}p_{2}^{\max(a_{2},b_{2})}\dots p_{n}^{\max(a_{n},b_{n})}
$$
### 欧几里得算法（辗转相除法, Euclidean Algorithm）

```pseudo
\begin{algorithm}
\begin{algorithmic}
  \Procedure{Gcd}{$a, b$: positive integers}
    \State $x = a$
    \State $y = b$
    \While{$y \ne 0$}
      \State $r = x \bmod y$
      \State $x = y$
      \State $y = r$
    \EndWhile
    \Return $x$ \Comment{$\gcd(a, b)$ is $x$}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
```


设 $a>b$，欧几里得算法中，while 循环执行的次数是 $O(\log b)$。若考虑除法操作的复杂度 $O(\log ^{2}a)$，总的复杂度可以写成 $O(\log ^{3}a)$。这是多项式时间的。
### 正确性

欧几里得算法的正确性依赖于这个引理：
$$
a=bq+r\to\gcd(a,b)=\gcd(b,r)
$$
证明：令 $D_{n}$ 表示 $n$ 的所有因子组成的集合，那么 $\gcd(a,b)=\max (D_{a}\cap D_{b})$ 。只需证明
$$
D_{a}\cap D_{b}=D_{b}\cap D_{r}
$$
这很容易说明：
- 若 $d$ 是 $a,b$ 的因数，那它也是 $r=a-bq$ 的因数，即 $\text{LHS}\subseteq\text{RHS}$。
- 若 $d$ 是 $b,r$ 的因数，那它也是 $a=bq+r$ 的因数，即 $\text{RHS}\subseteq\text{LHS}$。
- 那么 $\text{LHS}=\text{RHS}$。
### 时间复杂度证明

 while 循环的次数 $n=O(\log b)$ 的。一种证明方法：
- 每次除法：$r_{i+2}=r_{i}\bmod r_{i+1}$，这里 $r_{1}=b$。
- 我们声称 $r_{i+2}< \frac{1}{2}r_{i}$。分类证明：
- 若 $r_{i+1}\leq \frac{1}{2}r_{i}$，那么直接得到 $r_{i+2}<r_{i+1}\leq \frac{1}{2}r_{i}$。
- 若 $r_{i+1}> \frac{1}{2} r_{i}$，那么得到 $r_{i+2}=r_{i}\bmod r_{i+1}=r_{i}-r_{i+1}< \frac{1}{2}r_{i}$.
- 最后 $r_{n}\geq1$，于是：
$$
b=r_{1}>2r_{3}>2^{2}r_{5}> \dots> 2^{i}r_{2i+1} > \dots > 2^{(n-1)/2} r_{n}\geq 2^{(n-1) / 2}
$$
- 于是 $\frac{n-1}{2}\leq \log(b)$，有 $n=O(\log b)$。
另一种证明方法：注意到
$$
q_{1},q_{2}, \dots, q _{n-1}\geq1, \quad q _{n} \geq2
$$
那么
$$
\begin{aligned}
&r_{n}\geq 1 = f_{2} \\
\implies &r_{n-1}\geq 2r_{n} \geq 2f_{2}=f_{3} \\
\implies &r_{n-2}\geq r_{n-1}+r_{n}\geq f_{3} + f_{2} = f_{4} \\
&\dots \\
\implies & r_{2}\geq r_{3}+r_{4}\geq f_{n-1}+f_{n-2}=f_{n} \\
\implies & b=r_{1}\geq r_{2}+r_{3}\geq f_{n+1}=\Omega(c^{n}) 
\end{aligned}
$$
于是 $n=O(\log b)$。



### 裴蜀定理（Bezout's Theorem）

**裴蜀定理**：$a,b$ 的最大公因数可以写成 $a,b$ 的线性组合：
$$
d=\gcd(a,b)=sa+tb
$$

证明：考虑欧几里得算法的步骤：

$$
\begin{aligned}
r_0 &= r_1q_1+r_2 &\quad 0\le r_2<r_1,\\
r_1 &= r_2q_2+r_3 &\quad 0\le r_3<r_2,\\
&\ \ \vdots & \\
r_{n-2} &= r_{n-1}q_{n-1}+r_n &\quad 0\le r_n<r_{n-1},\\
r_{n-1} &= r_nq_n\,.
\end{aligned}
$$

那么从最后一步开始往前代入：
$$
\gcd(a,b)=r_{n}=r_{n-2}-r_{n-1}q_{n-1}=\dots=sa+tb
$$
这是一个构造性证明，我们找到了一组线性组合。然而，其实 $d=sa+tb$ 可以有不止一种线性组合，我们只要找 $s'a+t'b=0$ 的解，把它加到原来找到的 $sa+tb$ 上即可构造其他解。

可以用扩展欧几里得算法（Extended Euclidean algorithm）找到裴蜀恒等式。

**推论1：**
$$
a\mid bc \land \gcd(a,b)=1\to a\mid c
$$
用裴蜀定理证明：存在 $s,t$ 使得
$$
\gcd(a,b)=1=sa+tb
$$
那么
$$
c=sac+tbc
$$
由于 $a\mid bc$，那么 $a\mid (sac+tbc)=c$。

**推论 2：** 若素数 $p$ 满足 $p\mid a_{1}a_{2}a_{3}\dots a_{n}$，那么 存在 $i$ 使得 $p\mid a_{i}$.

用这个推论可以证明素数分解的唯一性。

**定理：** 若 $ac\equiv bc \pmod{m}$ 且 $\gcd(c,m)=1$，那么 $a\equiv b\pmod{m}$。

### 梅森素数（Mersenne Primes）

梅森素数：可以写成 $2^{p}-1$ 形式的素数，其中 $p$ 是素数。

目前最大的素数都是通过梅森素数的形式构造的。

### 素数相关的猜想

**哥德巴赫猜想（Goldbach's Conjecture，1+1）：** 每个大于 $2$ 的偶数都能写成两个素数的和。
- 陈景润（1973, 1+2）：充分大的偶数可以写成（1 个素数）+（1 个素数或 2 个素数的积）。用筛法（Sieve Method）做的最好的成果。

**孪生素数猜想（Twin-prime Conjecture）：** 有无穷多组孪生素数（在无穷远处也有孪生素数）。
- 张益唐：有无穷多对相邻素数的距离小于某个常数（7000 万）。

## 线性同余式

线性同余式（Linear Congruence）：
$$
ax\equiv b\pmod{m}
$$
其中 $x$ 是一个变量。一般我们考虑的是整数环 $\mathbb{Z}_{m}$ 中的解，这个解往上 $+km$ 也是解。

**定义模逆（Modular Inverse）：** 若
$$
\overline{a}a\equiv1\pmod{m}
$$
那么称 $\overline{a}$ 为 $a$ 模 $m$ 的一个逆。

**定理：** 若 $a,m$ 互素，那么 $a$ 模 $m$ 的逆存在。反过来也成立。
$$
\gcd(a,m)=1 \leftrightarrow \overline{a}\,\text{exists}
$$
进一步，若 $a,m$ 互素，那么这个存在的逆，模 $m$ 是**唯一的**。
**证明：**
- 由裴蜀定理：
$$\gcd(a,m)=1=sa+tm\implies sa=1-tm\equiv1\pmod{m}\implies \overline{a}=s$$
- 唯一性：假设不唯一，也就是说存在 $a_{1}\not\equiv a_{2}\pmod{m}$ 使得 $a_{1}a\equiv a_{2}a\equiv 1\pmod{m}$。那么有 $m\mid(a_{1}-a_{2})a\implies m\mid a_{1}-a_{2}$。那么就有 $a_{1}\equiv a_{2}\pmod{m}$，矛盾。

当模逆存在时（$\gcd(a,m)=1$），求解线性同余式，只需要找到 $\overline{a}=s$，其中 $1=sa+tm$。

解的个数：

**Theorem**\* Let $d=\gcd(a,m)$ and $m'=m/d$. The congruence $ax\equiv b\pmod m$ has solutions if and only if $d\mid b$. If $d\mid b$, then there are exactly $d$ solutions. If $x_0$ is a solution, then the other solutions are given by $x_0+m',x_0+2m',\dots,x_0+(d-1)m'$.

**Proof.**

1) "only if": If $x_0$ is a solution, then $ax_0-b=km$. Thus, $ax_0-km=b$. Since $d$ divides $ax_0-km$, we must have $d\mid b$.
2) "if": Suppose that $d\mid b$. Let $b=kd$. There exist integers $s,t$ such that $d=as+mt$. Multiply both sides by $k$. Then $b=ask+mtk$. Let $x_0=sk$. Then $ax_0\equiv b\pmod m$.
3) "$\#=d$": $ax_0\equiv b\pmod m$ $ax_1\equiv b\pmod m$ imply that $m\mid a(x_1-x_0)$ and $m'\mid a'(x_1-x_0)$. This implies further that $x_1=x_0+km'$, where $k=0,1,\dots,d-1$.

### 中国剩余定理（The Chinese Remainder Theorem, CRT）

若 $m_{1},m_{2},\dots,m_{n}$ **两两互素**，那么线性同余方程组
$$
\begin{aligned}
x\equiv a_{1}\pmod{m_{1}} \\
x\equiv a_{2}\pmod{m_{2}} \\
\vdots \\
x\equiv a_{n}\pmod{m_{n}}
\end{aligned}
$$
有模 $m=m_{1}m_{2}\dots m_{n}$ 意义上的唯一解。
**证明。**
- 令 $M_{k}=m / m_{k}$，那么有 $\gcd(M_{k},m_{k})=1$。那么存在一个 $y_{k}$ 是 $M_{k}$ 模 $m_{k}$ 的逆，也就是
$$M_{k}y_{k}\equiv1\pmod{m_{k}}$$
- 构造
$$
x=\sum _{i=1}^{n}a_{i}M_{i}y_{i}
$$
- 那么 $x$ 满足线性方程组，因为：
$$
x\equiv a_{j}M_{j}y_{j}\equiv a_{j}\pmod{m_{j}}
$$
**唯一性。** 可以证明这个解是唯一的。


另一种求线性方程组的方式：Back Substitution / 回代。
- 例如，从 $x\equiv 2 \pmod{3}$ 得到 $x=3k+2$；从 $x\equiv3\pmod{5}$ ，代入得到 $3k+2\equiv3\pmod{5}$，进一步得到 $k\equiv2\pmod{5}$，则 $k=5l+2$，再代入得 $x=15l+8$。以此类推。

若模数不互素：拆。例如方程组 $x\equiv8\pmod{15}, x\equiv2\pmod{21}$，模数不互素，那么可以拆：
- 把 $x\equiv8 \pmod{15}$ 写成 $x=15k+8$，那么可以拆 $x\equiv2 \pmod{3}$，$x\equiv3\pmod{5}$ 两个方程。
- 另一个方程也类似。
## 费马小定理

**费马小定理（Fermat’s little theorem）**：若 $p$ 是素数且 $p\not\mid x$，有
$$
x^{p-1}\equiv1 \pmod{p}
$$
证明：只需证明：
$$
\{ 1,2, \dots, p-1 \}=\{ x,2x, \dots , (p-1)x\quad\pmod{p} \} 
$$
那么就有：
$$
1 \cdot2\cdot \dots \cdot (p-1)\equiv x \cdot 2x \cdot \dots \cdot (p-1)x \pmod{p}
$$
那么由于 $p$ 是素数， $2, 3, \dots, p-1$ 都与 $p$ 互素。于是可以除掉，就得到
$$
x^{p-1}\equiv1 \pmod{p}
$$
### 欧拉定理

欧拉函数（Euler's totient function）： $\phi(n)$ ，表示 $\mathbb{Z}_{n}$ 中与 $n$ 互素的数的个数：
$$
\phi(n):= \# \{ x\in \mathbb{Z}_{n}\mid \gcd(x,n)=1 \}
$$
- $\phi(p)=p-1$
- $\phi(pq)=(p-1)(q-1)$，其中 $p,q$ 为不同素数。（这是：$(pq-1) - (q-1)-(p-1)$）
- $\phi (p^{i})=p^{i}-p^{i-1}$

**欧拉定理（Euler's Theorem）：** 若 $\gcd(x,n)=1$，则
$$
x^{\phi(n)}\equiv1 \pmod{n}
$$

## 本原根 / 生成元（Primitive Root）

模素数 $p$ 的本原根是一个整数 $r\in \mathbb{Z}_{p}$ 使得所有 $\mathbb{Z}_{p}$ 中的非零元素都是 $r$ 的幂。
- 例如，$3$ 是 $\mathbb{Z}_{7}$ 的本原根。

## 总结


- Division, Primes

  $a=dq+r\qquad q=a\ \text{div}\ d\qquad r=a\ \text{mod}\ d$

- Congruence

  $a\equiv b\pmod m$ if $m$ divides $a-b$

- Greatest Common Divisor (GCD)

  (extended) Euclidean algorithm
  find the modular inverse
  solve linear congruence $ax\equiv b\pmod m$ ($\gcd(a,m)=1$)
  Chinese Remainder Theorem / back substitution

- Euler's Theorem / Fermat's Little Theorem

  $x^{\phi(n)}\equiv1\bmod n$ if $\gcd(x,n)=1$
  $x^{p-1}\equiv1\bmod p$ if $x\not\equiv0\bmod p$
