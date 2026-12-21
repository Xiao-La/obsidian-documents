## Binary Logic

逻辑门的真值表/符号/画图：
![[Boolean Algebra - 布尔代数-6.png|479]]
![[Boolean Algebra - 布尔代数-7.png|483]]
逻辑门（AND, OR, NOT, NAND, NOR, XOR）。
0, 1; L, H; T, F。

## Boolean Algebra

- 二进制变量组成的集合 $S$
- 运算符集合：AND ($\cdot$), OR (+), NOT (')
- 一些公理和定理
公理和定理都保持对偶性（Duality）。
- 把 $\cdot$ 替换为 $+$，同时把 $0$ 替换为 $1$，等号仍然成立。

| #   | Theorem          | Dual form        | Name         |
| --- | ---------------- | ---------------- | ------------ |
| 1   | $x+0=x$          | $x\cdot 1=x$     | Identity     |
| 2   | $x+1=1$          | $x\cdot 0=0$     | Null Element |
| 3   | $x+x=x$          | $x\cdot x=x$     | Idempotency  |
| 4   | $(x')'=x$        |                  | Involution   |
| 5   | $x+x'=1$         | $x\cdot x'=0$    | Complements  |

运算优先级
- 括号>NOT>AND>OR

|  | Theorem | Dual form | Name |
| --- | --- | --- | --- |
| 6 | $xy = yx$ | $x + y = y + x$ | Commutativity |
| 7 | $(xy)z = x(yz)$ | $(x + y) + z = x + (y + z)$ | Associativity |
| 8 | $x(y + z) = xy + xz$ | $x + yz = (x + y)(x + z)$ | Distributivity |
| 9 | $x + xy = x$ | $x(x + y) = x$ | Absorption |
| 10 | $xy + xy' = x$ | $(x + y)(x + y') = x$ | Combining |
| 11 | $(x + y')y = xy$ | $xy' + y = x + y$ | Simplification |
| 12 | $xy + x'z + yz$<br>$= xy + x'z$ | $(x + y)(x' + z)(y + z)$<br>$= (x + y)(x' + z)$ | Consensus |
| 13 | $(x + y)' = x'y'$ | $(xy)' = x' + y'$ | DeMorgan’s law |

Note: 8’s Dual differs from traditional algebra: OR (+) distributes over AND (•)

这些定理可以用真值表或代数方法证明。

布尔函数（Boolean Functions）：一个布尔代数的表达式，可以用一个逻辑门组成的逻辑图表示。
- Literal：一个变量或它的补。
- Product Term：把 Literals 用 $\cdot$ 连接。
- Sum Term：把 Literals 用 $+$ 连接。
每个布尔函数都有且只有一种真值表的表达方式，但有很多种代数表达方式，也就是多种逻辑门的实现方式。例如：
- $F_{1}=x'y'z+x'yz+xy', F_{2}=xy'+x'z$，这两个函数是等价的，具有相同的真值表。
- $F_{2}$ 的 Literals 和 Terms 都更少，所以采用 $F_{2}$ 的电路更简洁更经济。

布尔函数 $F$ 的补（Complement）$F'$ ：
- 先取对偶式（Dual）：把 $\cdot$ 与 $+$ 相互替换，把 $0$ 和 $1$ 相互替换；
- 再把每个 Literal 取反。
- 例如， $F=x'y'z+x'yz+xy'$，那么 $F'=(x+y+z')(x+y'+z')(x'+y)$。

- 最小项（Minterm）：每个变量恰好出现一次（原变量或其补）的 AND 项。
  - 例如，对两个变量 $x,y$ ，最小项： $x'y',x'y,xy',xy(m_{0}\sim m_{3})$。 
- 最大项（Maxterm）：每个变量恰好出现一次（原变量或其补）的 OR 项。
  - 例如，对两个变量 $x,y$ ，最大项： $x+y,x+y',x'+y,x'+y'(M_{0}\sim M_{3})$。 
这个编号就是对应变量的十进制值。另外有 $M_{i}=m_{i}'$。

| $x$ | $y$ | $z$ | Minterm Term | Minterm Designation | Maxterm Term | Maxterm Designation |
| --- | --- | --- | --- | --- | --- | --- |
| $0$ | $0$ | $0$ | $x'y'z'$ | $m_0$ | $x + y + z$ | $M_0$ |
| $0$ | $0$ | $1$ | $x'y'z$ | $m_1$ | $x + y + z'$ | $M_1$ |
| $0$ | $1$ | $0$ | $x'yz'$ | $m_2$ | $x + y' + z$ | $M_2$ |
| $0$ | $1$ | $1$ | $x'yz$ | $m_3$ | $x + y' + z'$ | $M_3$ |
| $1$ | $0$ | $0$ | $xy'z'$ | $m_4$ | $x' + y + z$ | $M_4$ |
| $1$ | $0$ | $1$ | $xy'z$ | $m_5$ | $x' + y + z'$ | $M_5$ |
| $1$ | $1$ | $0$ | $xyz'$ | $m_6$ | $x' + y' + z$ | $M_6$ |
| $1$ | $1$ | $1$ | $xyz$ | $m_7$ | $x' + y' + z'$ | $M_7$ |

Standard Form（不唯一）
- Sum of product (sop) 例如 $F=y'+xy+x'yz'$
- Product of sum (pos) 例如 $F=x(y'+z)(x'+y+z')$

那么一个真值表可以表达成 Canonical Form（唯一）：
- Sum-of-minterms (som)。
- Product-of-maxterms (pom)。

| $x$ | $y$ | $z$ | $F$ |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

例如这个函数 $F$ 可以写成：
- Som：$F=m_{1}+m_{3}+m_{6}+m_{7}=\sum(1,3,6,7)$
- Pom：$F=(x+y+z)(x+y'+z)(x'+y+z)(x'+y+z')=M_{0}\cdot M_{2}\cdot M_{4}\cdot M_{5}=\prod(0,2,4,5)$ 
把一个布尔函数写成 Canonical Form（Expand）：把每一项都变成含所有 variable 的形式
- 例： $F=A+B'C=A(B+B')(C+C')+(A+A')B'C=\dots=\sum(1,4,5,6,7)$
- 例：用分配律 $x+yz=(x+y)(x+z)$ 展开成 product of sums（也可以用两次德摩根律）：
$$
\begin{aligned}
F&=xy+x'z \\
&=(xy+x')(xy+z) \\
&=(x+x')(y+x')(x+z)(y+z) \\
&=(x'+y)(x+z)(y+z) \\
&=(x'+y+zz')(x+z+yy')(y+z+xx') \\
&=(x'+y+z)(x'+y+z')(x+y+z)(x+y'+z)(x+y+z)(x'+y+z) \\
&=(x+y+z)(x+y'+z)(x'+y+z)(x'+y+z') \\
&=M_{0}M_{2}M_{4}M_{5}=\prod(0,2,4,5)
\end{aligned}
$$

在所有 16 种二元布尔函数中，有 8 种是标准的逻辑门：

| 名称 | 函数 |
| --- | --- |
| complement (inverter) | $F_{12}=x'$ |
| transfer (buffer) | $F_3=x$ |
| AND | $F_1=xy$ |
| OR | $F_7=x+y$ |
| NAND | $F_{14}=(xy)'$ |
| NOR | $F_8=(x+y)'$ |
| XOR | $F_6=x\oplus y$ |
| equivalence (XNOR) | $F_9=(x\oplus y)'$ |


## 卡诺图（Karnaugh Map, K-map）

把真值表转换为方格，便于化简成 **minimum** sum of products 以减少逻辑门的数量。
二元：
![[Boolean Algebra - 布尔代数-8.png|204]]
那么重叠的部分可以直接合并，即上图表示 $A+B$。

三元：
![[Boolean Algebra - 布尔代数-9.png|385]]
注意这里 $BC$ 按照 $00,01,11,10$ 的顺序（即格雷码），保证相邻的方格只变化一位。
例：化简 $F=A'C+A'B+AB'C+BC$。先展开成 sum of minterms：
$$
\begin{aligned}
F&=A'C(B+B')+A'B(C+C')+AB'C+(A+A')BC \\
&=A'BC+A'B'C+A'BC'+AB'C+ABC \\
&=\sum(1,2,3,5,7)
\end{aligned}
$$
画到卡诺图上圈起来，得到 $F=C+A'B$：
![[Boolean Algebra - 布尔代数-12-kmap.png|240]]
有几个圈就对应几个 term，因此我们想要圈的数量越少越好（圈越大越好），重叠也越少越好。（圈住的方格数都是二的幂次）

四元：
![[Boolean Algebra - 布尔代数-13.png|269]]

Implicant（蕴含）：让 $F$ 为 $1$ 的 product term。
Prime implicant（PI, 质蕴含）：极大的圈。
Essential prime implicant（EPI, 基本质蕴含）：当 Minterm 只被一个 PI 覆盖。
那么我们优先圈 EPI。

**Don't Care Condition：** 在电路中有些位不涉及到输入输出，它们是 0 是 1 无所谓，所以卡诺图里面可以把它们用 X 表示代替 $0$ 或 $1$。

## Universal Gates

所有的 Gate 都可以只用 NAND 或者只用 NOR 实现。

### NAND Implementation

- 从代数上看，NAND 的形式就是 $(FG)'$。
- 非门：$F=A'=(AA)'$。
- 与门：$F=AB=((AB)')'=((AB)'(AB)')'$
- 或门：$F=A+B=((A+B)')'=(A'B')'=((AA)'(BB)')'$
- 异或：
  - 一种方式：$F=AB'+A'B=((AB'+A'B)')'=((A'+B)(A+B'))'=\dots$
  - 另一种方式：$F=AB'+A'B+AA'+BB'=\dots=((A(AB)')'(B(AB)')')'$
图示：
![[Boolean Algebra - 布尔代数-15.png|300]]
这里 NAND 可以写成 AND-Invert / Invert-OR；NOR 可以写成 OR-Invert / Invert-AND
![[Boolean Algebra - 布尔代数-14.png|563]]
例如，若想要用 NAND 实现 $F(A,B,C,D)=AB+CD$:
- 代数推导：$F=(F')'=((AB+CD)')'=((AB)'(CD)')'$
- 图像推导：加两个 inverter (画成 bubble)。
![[Boolean Algebra - 布尔代数-16.png|515]]再比如 $F(x,y,z)=\sum(1,2,3,4,5,7)$：
![[Boolean Algebra - 布尔代数-17.png|560]]
总之先写成卡诺图简化的 sum of product 的形式，再做 bubble pushing 就不会错。复杂的情况，用 bubble pushing 会比代数容易，比如下面这个例子：
![[Boolean Algebra - 布尔代数-18.png|414]]
### NOR Implementation

- 从代数上看，NOR 的形式就是 $(F+G)'$。
- 非门：$F=A'=(A+A)'$。
- 与门：$F=AB=((AB)')'=(A'+B')'=((A+A)'+(B+B)')'$
- 或门：$F=A+B=((A+B)')'=((A+B)'+(A+B)')'$
![[Boolean Algebra - 布尔代数-19.png|275]]一般的实现步骤：先写成 product of sum 的形式，再做代数推导或 bubble pushing（OR 后面加 bubble，AND 前面加 bubble）。

例子：
![[Boolean Algebra - 布尔代数-20.png|476]]![[Boolean Algebra - 布尔代数-21.png|476]]
## Exclusive OR Functions

XOR / XNOR（Equivalence） 门。
可以用 AND & OR / NAND / NOR 实现。

这可以用来实现 Odd Function / Even Function（输出是否为 1 取决于输入的 1 的个数的奇偶性）
![[Boolean Algebra - 布尔代数-22.png]]
这个 odd / even function 就可以用来生成奇偶校验位（parity bit）和做校验：校验输出为 1 说明有错误（奇数位出错），为 0 说明没有错误（或偶数位出错）。
例如：要做 even parity check，那么先生成一个 even parity bit，在检查的时候，把所有位一起异或一下。
![[Boolean Algebra - 布尔代数-23.png|602]]
## Two-Level Forms

AND / NAND / OR / NOR 的两层结构一共有 16 种组合，其中下面这八种可以简并为一个运算。
- AND-AND => AND
- OR-OR => OR
- AND-NAND => NAND
- OR-NOR => NOR
- NAND-NOR => AND
- NOR-NAND => OR
- NAND-OR => NAND
- NOR-AND => NOR

而这八个不可以简并。
- AND-OR => standard sum-of-products
- NAND-NAND => standard sum-of-products
- OR-AND => standard product-of-sums
- NOR-NOR => standard product-of-sums
- NAND-AND / AND-NOR => AND-OR-INVERT (AOI)，即 sum-of-products 的 **complement**
- OR-NAND / NOR-OR => OR-AND-INVERT (OAI)，即 product-of-sums 的 **complement**