
## 加法器

**半加器（Half Adder）：** 一个组合电路，计算两个比特的和。
- 输入：$x,y$
- 输出：$C$ (carry), $S$ (sum)
- 那么 $S=x'y+xy'=x\oplus y, C=xy$
**全加器（Full Adder）：** 一个组合电路，计算被加数（augend bit），加数（addend bit）和进位（carry bit）一共三个比特的和。
- 输入：$x,y,z$
- 输出：$C$ (carry), $S$ (sum)
- 那么 $S=x'y'z+x'yz'+xy'z'+xyz= x\oplus y\oplus z,C=xy+xz+yz$
- 也可以用两个半加器+一个 OR GATE 实现：
![[Arithmetic Circuit - 算术电路.png|334]]**Ripple-Carry-Adder：** 不断把进位传递到下个 Full Adder。
![[Arithmetic Circuit - 算术电路-1.png]]由于这个 Carry Chain，必须等到前一个进位计算出来，再算下一位，所以有 $T=O(n)$。
如果能够从初始态直接算出每一位是否有进位，那就会快很多，这就是 Carry Lookahead Adder。
- 定义 Carry-generate $G_{i}=A_{i}\cdot B_{i}$，表示这一位的加数本身会不会产生进位
- 定义 Carry-propagate $P_{i}=A_{i}\oplus B_{i}$ 或 $P_{i}=A_{i}+B_{i}$，表示如果前一位有给到进位，那会不会传播到下一位
- 那么有 $C_{i+1}=G_{i}+P_{i}C_{i}$；取 $P_{i}=A_{i}\oplus B_{i}$ 时，还有 $S_{i}=P_{i}\oplus C_{i}$。
- 于是：
  - $C_{0}$ 为 input carry
  - $C_{1}=G_{0}+P_{0}C_{0}$
  - $C_{2}=G_{1}+P_{1}C_{1}=G_{1}+P_{1}G_{0}+P_{1}P_{0}C_{0}$
  - $C_{3}=G_{2}+P_{2}C_{2}=G_{2}+P_{2}G_{1}+P_{2}P_{1}G_{0}+P_{2}P_{1}P_{0}C_{0}$
  - $\dots$
- 于是可以直接从初始态算出每一位的进位。
![[Arithmetic Circuit - 算术电路-2.png]]
**加/减法器（Subtractor）：** 减法就是取 2's complement 再加。具体来说，可以用一个 control bit $M$，当 $M=0$ 时，就是正常的加法器；当 $M=1$ 时，就是减法器，把它作为 $C_{0}$，且让它异或上 $B$ 的每一位以取反。![[Arithmetic Circuit - 算术电路-3.png|382]]这里 Overflow（溢出）指的是，$n$ 位的加法的结果必须要用 $n+1$ 位才能正确表示。
- 对于无符号数，只要有进位，就说明产生了溢出。
- 对于有符号数（2's complement 表示的数）：有两种情况，一种是两个负数相加，却变成了正数；或者两个正数相加，却变成了负数。这两种情况可以用最后一位和倒数第二位的进位异或起来判断，见这两个例子：
![[Arithmetic Circuit - 算术电路-4.png]]
**Serial Adder（时间换空间）：** 加数和被加数存在两个寄存器 $A,B$ 里，然后一位一位送到一个全加器里面，全加器一位一位吐出答案（下面是吐回 $A$ 里面），每一位的进位用一个 FF 来存。
![[Arithmetic Circuit - 算术电路-5.png|342]]它计算的一个例子：$0101+0111=1100$，各位进位依次为 $1110$。

| T | Register A(x) | Register B(y) | z($C_{\text{in}}$) | S | Q($C_{\text{out}}$) |
| --- | --- | --- | --- | --- | --- |
| 0 | 0101 | 0111 | 0 | 0 | 1 |
| 1 | 0010 | 0011 | 1 | 0 | 1 |
| 2 | 0001 | 0001 | 1 | 1 | 1 |
| 3 | 1000 | 0000 | 1 | 1 | 0 |
| 4 | **1100** | 0000 | 0 | 0 | 0 |

最后寄存器 A 里就是和 $1100$。
**Decimal Adder（BCD）：** 用 一些 4 位二进制加法器来实现，主要问题是当结果大于 9 的时候，还要额外加 6（也就是模 16 意义下的减 10）。可以列一个真值表（是否需要加 6 与二进制加法结果 $K,Z_{8}Z_{4}Z_{2}Z_{1}$ 的关系），用卡诺图就得到了是否需要加 6 的结果，也就是十进制加法进位： $C_{out}=K+Z_{8}Z_{4}+Z_{8}Z_{2}$，其中 $K$ 为二进制加法的进位。
![[Arithmetic Circuit - 算术电路-7.png]]
## 乘法器

一种特殊的乘法器：相当于列竖式，先产生 partial product，再加起来。
![[Arithmetic Circuit - 算术电路-8.png]]2-bit x 2-bit![[Arithmetic Circuit - 算术电路-9.png]]4-bit x 3-bit![[Arithmetic Circuit - 算术电路-10.png]]
## Other Arithmetic Functions

Reduction：例如加减乘除常量，就是把原来的加法器/减法器等中的某些信号换成常量，然后做 contraction（去掉此时不必要的 Gate）

位扩展：
- Zero Extension
    - 01110101 filled to 16 bits: 0000000001110101 `{{8{0}}, 01110101}`
    - 11110101 filled to 16 bits: 0000000011110101 `{{8{0}}, 11110101}`
- Sign Extension: copies the MSB of the operand into the new positions
    - 01110101 extended to 16 bits: 0000000001110101 `{{8{a7}}, a7, 1110101}`
    - 11110101 extended to 16 bits: 1111111111110101 `{{8{a7}}, a7, 1110101}`

