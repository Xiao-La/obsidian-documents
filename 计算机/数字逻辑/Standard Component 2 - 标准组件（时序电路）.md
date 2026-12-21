
## 寄存器（Register）

种类：
- SISO（Serial-in to Serial-out）
- SIPO（Serial-in to Parallel-out）
- PISO（Parallel-in to Serial-out）
- PIPO（Parallel-in to Parallel-out）
方向：
- 左移位（Left shift）
- 右移位（Right shift）
- 旋转（Rotate left/right）
- 双向（Bidirectional）
也有通用寄存器（Universal shift register）
可以用 FF 来实现，所有的 FF 都由同一个时钟信号驱动。

4-bit SISO Register：
![[Standard Component 2 - 标准组件（时序电路）.png|653]]数据会在每一个时钟周期往右传递一位。

4-bit PISO Register：
![[Standard Component 2 - 标准组件（时序电路）-1.png|647]]
4-bit PIPO Register：
![[Standard Component 2 - 标准组件（时序电路）-2.png]]但是这种实现方法，会让输出在时钟上升沿始终与输入同步。为了实现 load 的功能，可以使用多路选择器，把 $Q$ 再接回 FF 的输入端口，实现用一个 load 信号来控制是透传还是维持：

| Load | Next state $Q_{A}Q_{B}Q_{C}Q_{D}$ |
| --- | --- |
| 0 | No change |
| 1 | $A\ B\ C\ D$ |

![[Standard Component 2 - 标准组件（时序电路）-3-circuit.png|400]]
Universal shift register：可以双方向移位，以及并行 load/out。

![[Standard Component 2 - 标准组件（时序电路）-4-symbol.png|300]]

| Clear | $S_{1}$ | $S_{0}$ | $A_{3}^{+}$ | $A_{2}^{+}$ | $A_{1}^{+}$ | $A_{0}^{+}$ | Operation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | x | x | 0 | 0 | 0 | 0 | Clear |
| 1 | 0 | 0 | $A_{3}$ | $A_{2}$ | $A_{1}$ | $A_{0}$ | No change |
| 1 | 0 | 1 | sri | $A_{3}$ | $A_{2}$ | $A_{1}$ | Shift right |
| 1 | 1 | 0 | $A_{2}$ | $A_{1}$ | $A_{0}$ | sli | Shift left |
| 1 | 1 | 1 | $I_{3}$ | $I_{2}$ | $I_{1}$ | $I_{0}$ | Parallel load |

具体实现：
![[Standard Component 2 - 标准组件（时序电路）-5.png|433]]
Serial to Parallel Converter：
![[Standard Component 2 - 标准组件（时序电路）-6.png|511]]这里 SIPO 的时钟要更快。

## 序列发生器（Sequence Generator）

$n$ 个 FF 可以生成一个长度 $N\leq2 ^{n}$ 的序列。
![[Standard Component 2 - 标准组件（时序电路）-7.png|588]]要不停生成某个序列，就需要去设计上图中的组合电路。这就需要我们列出真值表。
例如，要生成序列 10011，需要 3 个 FF，因为 $5\leq2^{3}$。于是可以列出 input Z 与 $Q_{0},Q_{1},Q_{2}$ 的真值表，从而得到表达式 $Z=(Q_{1}Q_{2})'$，最后完成整个序列生成器。
![[Standard Component 2 - 标准组件（时序电路）-8.png]]再比如，要生成 110101，按同样的方法画真值表，会发现有同样的两个状态，对应不同的次态。

| CLK | $Q_{0}$ | $Q_{1}$ | $Q_{2}$ | $Z$ |
| --- | --- | --- | --- | --- |
| ↑ | 1 | 1 | 0 |  |
| ↑ | 1 | 1 | 1 |  |
| ↑ | 0 | 1 | 1 |  |
| ↑ | **1** | **0** | **1** |  |
| ↑ | 0 | 1 | 0 |  |
| ↑ | **1** | **0** | **1** |  |

因此，三个 FF 是不够的，需要四个。
![[Standard Component 2 - 标准组件（时序电路）-10.png]]可以用来做分频器，比如 11000 的信号对应“五分频”，用于把时钟周期变成原来的五倍，占空比为 $2 / 5=40\%$。

## 计数器（Counter）

### 异步计数器（Asynchronous Counters）

也可以叫 串行/涟漪（Serial/Ripple） 计数器。低位的进位去触发高位的变化，所以变化从低位传递到高位时，会有逐级累积的延迟。

4-bit Binary Ripple Counter：
![[Standard Component 2 - 标准组件（时序电路）-11.png|194]]![[Standard Component 2 - 标准组件（时序电路）-12.png|520]]

这个东西的原理：最低位每个时间周期反转一次；当最低位 $A_{0}$ 从 1 变化到 0 的时候，$A_{1}$ 就需要发生反转（见真值表，这也就是发生了进位），因此把 $A_{0}$ 作为 $A_{1}$ 的 DFF 的时钟输入即可，在 $A_{0}$ 的下降沿触发 $A_{1}$ 的 DFF，以此类推。
类似的可以用 JKFF 实现 BCD Counter。
![[Standard Component 2 - 标准组件（时序电路）-13.png|564]]![[Standard Component 2 - 标准组件（时序电路）-14.png|664]]
### 同步计数器（Synchronous Binary Counters）

4-bit Synchronous Binary Counter：
![[Standard Component 2 - 标准组件（时序电路）-15.png|387]]
也可以做 Count Up / Count Down:![[Standard Component 2 - 标准组件（时序电路）-16.png|449]]其他：
- Ring Counter：循环的 Shift Register。这个可以代替我们用 2 bit counter + decoder （先按二进制计数，再 decode 成独热码）的效果
![[Standard Component 2 - 标准组件（时序电路）-17.png]]
- Johnson Counter：把上面的 Ring Counter 改成：把最右边的取反接到最左边，循环向右移位。
![[Standard Component 2 - 标准组件（时序电路）-18.png]]这样我们就用 4 个 FF 产生了八种可以区分的状态。我们可以通过一些 AND GATE 把它转化为独热码的形式：
![[Standard Component 2 - 标准组件（时序电路）-19.png|541]]
### 设计同步计数器

和设计时序电路的方法是一样的：
1. Specification: design description or timing diagram
2. Formulation: develop state diagram
3. Generate next-state table in form of count sequence
4. Choose type of Flip-Flop
5. Derive simplified excitation equations of FFs
6. Draw logic diagram

当状态的个数不恰好是 2 的幂的时候，会有一些 unused state。理论上这些可以当做 X 来处理，照常画卡诺图，做出最简的电路。但是有时候这样会导致，如果不小心信号错误，进入了 unused state，就会一直卡在 unused state，永远出不来，这就是 lock out problem。（也可能自然就不会发生，这就是 self-correcting 的电路）解决办法就是，发生这种问题的时候，强迫 unused state 的次态变成一个 used state。
