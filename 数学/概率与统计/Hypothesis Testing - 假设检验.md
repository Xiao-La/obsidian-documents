
**假设检验**（hypothesis testing）是用样本数据判断是否支持某个假设的统计推断方法。它涉及两个互斥的（mutually exclusive）陈述：
- 原假设/零假设（Null Hypothesis） $H_{0}$：默认的假定，比如没有效应/没有差异/没有关联，是现状假设（status quo assumption）。是需要强有力的证据才能推翻的陈述，错误地推翻它，往往会比不推翻造成更严重的后果。
- 备择假设（Alternative Hypothesis）$H_{1}$：通常是想证明的结论，比如存在效应/存在差异/存在关联。
被检验的都是 $H_{0}$，数据用来拒绝 $H_{0}$ （reject） 或不拒绝 $H_{0}$（fail to reject）

### 两类错误

定义所有会让我们拒绝 $H_{0}$ 的样本组成的集合为这个检验问题的 **拒绝域（Rejection Region, RR）**。样本属于拒绝域我们就拒绝，没落进去就不拒绝，那么有可能会犯两种错误：

|          | $H_0$ 为真                                              | $H_1$ 为真                                                   |
| -------- | ----------------------------------------------------- | ---------------------------------------------------------- |
| 不拒绝$H_0$ | 正确                                                    | 第 II 类错误<br>（Type II error）<br>假阴性（false negative），该拒绝却没拒绝 |
| 拒绝 $H_0$ | 第 I 类错误（Type I error）<br>假阳性（false positive），不该拒绝却拒绝了 | 正确                                                         |
对于一个具体问题，只可能犯其中一类错误，因为 $H_{0}$ 是否为真是确定的。它们的错误率（error rate）：
- 第 I 类错误率 = $P(\boldsymbol{X} \in RR \mid H_0 \text{ 为真})$
- 第 II 类错误率 = $P(\boldsymbol{X} \notin RR \mid H_1 \text{ 为真})$

例如这样一个问题：观测到的样本均值为 $\overline{x}$，设真正的总体均值为 $\mu _{X}=\mathrm{E}(X)$。现在问，$\mu _{X}$ 是否大于 $8$？可以据此写出假设：
$$H_0 : \mu_X \le 8 \longleftrightarrow H_1 : \mu_X > 8$$
那么拒绝域可以写成 $\{ \boldsymbol{X}: \overline{X}-8>c \}$，因为样本均值越大，越有可能拒绝零假设。
从图中可以发现，如果 $c$ 变大，那么更不容易错误地拒绝 $H_{0}$，第 I 类错误率就下降；但更容易错误地没有拒绝 $H_{0}$，第二类错误率就上升。因此不可能只通过改变 $c$ 来同时降低两种错误率。
![[Hypothesis Testing - 假设检验.png|371]]
### 显著性检验

**定义（显著性检验）**　
设 $X=(X_1,\ldots,X_n)$ 是来自总体 $X\sim f(x;\theta_1,\ldots,\theta_k)$ 的简单随机样本（simple random sample）。
对检验问题 $H_0:\theta_l\in\Theta_{l0}\leftrightarrow H_1:\theta_l\in\Theta_{l1}$ 和任意 $\alpha\in(0,1)$，若一个检验的拒绝域 $RR$ 满足
$$P_\theta(X\in RR)\le\alpha,\ \forall\theta\in\mathbf{\Theta}\text{且}\theta_l\in\Theta_{l0},$$
则称它为 $\theta_l$ 的**显著性水平为 $\alpha$ 的显著性检验**（significance test with significance level $\alpha$），简称水平为 $\alpha$ 的检验（test with level $\alpha$）。

这里 $\alpha$ 相当于可以接受的最大第 I 类错误率（$P(X\in RR\mid H_{0} \text{ 为真})$）。让第一类错误率恰好等于 $\alpha$，就可以最小化第二类错误率。

例如上面那个问题（$H_{0}:\mu _{X}\leq8$），拒绝域的形式为 $\{ \boldsymbol{X}: \overline{X}-8>c \}$。先考虑 $H_{0}^{*}:\mu _{X}=8$ 的情况，那么由 CLT，$\mu _{X}=8$ 时，有
$$
\bar{X} \overset{\text{approx.}}{\sim} N\left(8, \frac{\sigma_X^2}{n}\right) \quad (H_0^* \text{ 下})
$$
于是，令第 I 类错误率等于 $\alpha$，得到
$$
\alpha = P\left(\frac{\bar{X}-8}{\sigma_X/\sqrt{n}} > \frac{c}{\sigma_X/\sqrt{n}}\right) \approx 1-\Phi\left(\frac{c}{\sigma_X/\sqrt{n}}\right)
$$
于是
$$
\frac{c}{\sigma_X/\sqrt{n}} \approx z_\alpha \quad \Rightarrow \quad c \approx z_\alpha \frac{\sigma_X}{\sqrt{n}}
$$
回到 $H_{0}$，对于任意 $\mu _{X}\leq8$，上面这个拒绝域也是水平为 $\alpha$ 的检验，这是因为，把 $\overline{X}-8$ 写成 $(\overline{X}-\mu _{X})-(8-\mu _{X})$：
$$
\begin{aligned}
P\left(\frac{\bar{X}-8}{\sigma_X/\sqrt{n}}>z_\alpha\right) &= P\left(\frac{\bar{X}-\mu_X}{\sigma_X/\sqrt{n}}>z_\alpha+\frac{8-\mu_X}{\sigma_X/\sqrt{n}}\right) \\
&\le P\left(\frac{\bar{X}-\mu_X}{\sigma_X/\sqrt{n}}>z_\alpha\right) \approx \alpha
\end{aligned}
$$
这里 $\sigma _{X}^{2}$ 未知，可以用它的无偏相合估计 $S_{X}^{2}$ 来代替，于是拒绝域为
$$
RR = \left\{ \mathbf{X} : \frac{\bar{X} - 8}{S_X / \sqrt{n}} > z_\alpha \right\}
$$
用这个拒绝域进行的检验，就是一个 **大样本检验（large sample test）**，称这里的 $\frac{\overline{X}-8}{S_{X} / \sqrt{n}}$ 为检验统计量（test statistic）。因此，对于本题：
- 如果代入样本数据与 $\alpha=0.05$ 后，落在了拒绝域内，就可以拒绝（reject）原假设，结论写为：在显著性水平 $\alpha=0.05$ 下，总体均值显著大于 8。（**... is significantly greater than** 8 **at significance level $\alpha=0.05$**）
- 否则就是不拒绝（fail to reject）原假设，结论写为：在显著性水平 $0.05$ 下，没有足够证据表明总体均值显著大于 8。（**There is not enough evidence to show that** ... **is significantly greater than** 8 at significance level $\alpha=0.05$）

一般的，对于 $H_{0}$ 是参数落在某个范围的，可以把它简化成参数**等于**最接近 $H_{1}$ 的那个值，得到的拒绝域也是可用的。

### $p$ 值和统计功效

定义 $p$ 值 ($p$–value) = $P$(观测到的数据，或更极端的数据 | $H_0$ 为真)，也就是“$H_0$ 为真时，出现**至少这么反常**的结果有多难”。
$p$ 越小，反对 $H_0$ 的证据越强（stronger evidence against $H_0$）。
一般的，可以这样定拒绝域：给定显著性水平 $\alpha$，若 **$p$ 值 $<\alpha$，拒绝 $H_0$**；否则，不拒绝 $H_0$。

上面一直关心的是第 I 类错误率 $\alpha$。考虑 $H_{1}$ 为真的情况，可以定义 **统计功效**（statistical power，简称 power），即 $H_{1}$ 为真时正确地拒绝了 $H_{0}$ 的概率：
$$
\text{power}=P(X\in RR\mid H_1\text{为真})=1-\beta
$$
这里 $\beta$ 就是第 II 类错误率。
影响功效的三个主要因素：
- **显著性水平 $\alpha$**（significance level）：$\alpha$ 越大，$\beta$ 越小，功效越高。
- **效应量**（effect size）：参数真值与 $H_0$ 中的值相差多少。差得越大，越容易发现，功效越高。
- **样本量**（sample size）：样本越小，越容易受抽样误差（sampling error）影响，越难发现效应。
### 一般流程

显著性检验的通用流程：
1. **写假设**（formulate the hypotheses）。根据实际问题写出 $H_0$ 和 $H_1$。
2. **选检验统计量 $T$**（choose a test statistic），并求出它在 $H_0$ 下的分布。
从第 3 步开始，有两种等价的方法：
- 拒绝域（rejection region）
	- **第 3 步**：由 $T$ 在 $H_0$ 下的分布和 $\alpha$，确定拒绝域。
	- **第 4 步**：代入样本算出 $t_{\text{obs}}$，看它是否落入拒绝域，决定是否拒绝 $H_0$。
- $p$ 值（p value）
	- **第 3 步**：代入样本算出 $t_{\text{obs}}$。
	- **第 4 步**：求出 $p$ 值，和 $\alpha$ 比较，决定是否拒绝 $H_0$。

选检验统计量的方法：对于参数 $\theta _{l}$ 的检验，设 $H_{0}: \theta _{l}=\theta _{l 0}$，那么令
$$
T = \frac{\hat{\theta}_l - \theta_{l0}}{\sigma(\hat{\theta}_l)}
$$
这里 $\theta _{l0}$ 就是 $H_{0}$ 中假设的 $\theta _{l}$ 的值，$\hat{\theta}_{l}$ 是 $\theta _{l}$ 的无偏估计量，分母为标准误差，若 $\hat{\theta}_{l}$ 的方差已知就直接用这个 $\sigma(\hat{\theta}_{l})$，如果未知就用它的相合估计 $\hat{\sigma}(\hat{\theta}_{l})$ 代替。
如果 $T$ 可以求出精确分布（exact distribution）就用精确的，不能求出的话就用中心极限定理得到近似分布（approximate distribution），通常在 $H_{0}$ 下近似为 $N(0,1)$。

$H_{0}$ 的形式都是 $\theta _{l}=\theta _{l 0}$。而依据 $H_{1}$ 不同，分为以下三类情况：

| $H_1$                  | 名称                    | 拒绝域                                  | $p$ 值的定义                                                                  | $p$ 值的计算式                                     |
| ---------------------- | --------------------- | ------------------------------------ | ------------------------------------------------------------------------- | --------------------------------------------- |
| $\theta < \theta_0$    | one-sided, left-tail  | $\{T < -z_\alpha\}$                  | $P(T < t_{\mathrm{obs}} \mid H_0 \text{ 为真})$                             | $\Phi(t_{\mathrm{obs}})$                      |
| $\theta > \theta_0$    | one-sided, right-tail | $\{T > z_\alpha\}$                   | $P(T > t_{\mathrm{obs}} \mid H_0 \text{ 为真})$                             | $1 - \Phi(t_{\mathrm{obs}})$                  |
| $\theta \neq \theta_0$ | two-sided             | $\{\lvert T \rvert > z_{\alpha/2}\}$ | $P(\lvert T \rvert > \lvert t_{\mathrm{obs}} \rvert \mid H_0 \text{ 为真})$ | $2[1 - \Phi(\lvert t_{\mathrm{obs}} \rvert)]$ |

 也就是说，$H_{1}$ 指向哪边，就看哪边的尾巴。

一些例题中的标准误差：
- 一个均值：标准误差是 $S/\sqrt{n}$。
- 两个均值之差：标准误差是 $\sqrt{S_X^2/n+S_Y^2/m}$，方差相加。
- 两个比例之差：标准误差是 $\sqrt{{\hat{p}}_1(1-{\hat{p}}_1)/n_1+{\hat{p}}_2(1-{\hat{p}}_2)/n_2}$。

### 反解出需要的样本量

考虑这样一个问题：厂家 A 承诺次品率（defective proportion）低于 2%。质检员想随机抽 $n$ 个零件，在 5% 的显著性水平下做检验。假设真实的次品率其实是 2.5%，要让检验的功效（power）至少达到 0.90，样本量 $n$ 需要多大？

设 $X$ 表示抽到的零件是否为次品，那么 $X\sim \mathrm{Bernoulli}(p)$，且 $\hat{p}=\overline{X}$ 是 $p$ 的相合估计。这里的假设检验问题为：
$$
H_{0}:p=0.02\leftrightarrow H_{1}:p>0.02
$$
首先算出 $T$ 在 $H_{0}$ 下（$p=0.02$）的分布：
$$
T= \frac{\hat{p}-0.02}{\sqrt{0.02\times0.98 / n}} \overset{\mathrm{approx.}}{\sim} N(0,1)
$$
这是一个右边检验，拒绝域为 $T>z_{\alpha}=1.645$。

第二步是写出功效，注意功效是 $H_{1}$ 为真时拒绝 $H_{0}$ 的概率：
$$
\mathrm{power} =P(T>1.645 \mid p=0.025)
$$
这里由于 $H_{1}$ 为真（$p=0.025$），$T$ 不再近似服从于 $N(0,1)$！考虑 $\hat{p}$ 的分布，由 CLT，这个均值会趋向于正态分布：
$$
\hat{p} \overset{\text{approx.}}{\sim} N\left( p, \frac{p(1-p)}{n} \right)
$$
这里 $T$ 本身的公式还是不变的，因为只能通过 $H_{0}$ 来算 $T$，只是说 $H_{1}$ 下，$T$ 的分布变了。由于正态分布的线性变换仍然是正态分布，我们容易算出 $H_{1}$ 下，新的正态分布的均值和方差：
$$
\mu _{T}= \frac{E(\hat{p})-0.02}{\sqrt{0.02\times0.98 / n}}= \frac{0.025-0.02}{\sqrt{0.02\times0.98 / n}}
$$
$$
\sigma _{T}^{2} = \frac{\mathrm{Var}(\hat{p})}{0.02\times0.98 / n} = \frac{0.025 \times0.975}{0.02 \times 0.98}
$$
于是在 $H_{1}$ 下，$T\overset{\text{approx}.}{\sim}N(\mu _{T},\sigma _{T}^{2})$。于是功效变为了
$$
P(T>1.645) \approx 1- \Phi \left(  \frac{1.645-\mu _{T}}{\sigma _{T}} \right) \geq 0.9
$$
这个不等式只有 $n$ 这一个未知数，最后就能解出 $n\geq7412$。

因此，求样本量一共有五步：写 $T$ 和拒绝域，写出 power，求**真值下** $T$ 的分布，重新标准化，解不等式并向上取整。

注意到，效应量（真值与 $H_{0}$ 的差距）越小，要达到相同的功效，需要的样本越多。

### 与置信区间的关系

置信区间（confidence interval, CI）和显著性检验很像，因为它们都依赖参数估计量的分布。对双边问题 $H_0:\theta=\theta_0\leftrightarrow H_1:\theta\ne\theta_0$，除了拒绝域和 $p$ 值，还有第三种办法：看 $\theta$ 的 $100(1-\alpha)\%$ 置信区间。
- 区间**包含**（contains）$\theta_0$：水平为 $\alpha$ 的检验几乎总是不拒绝 $H_0$。
- 区间**不包含** $\theta_0$：水平为 $\alpha$ 的检验几乎总是拒绝 $H_0$。
这是因为，不拒绝的条件：$\lvert T \rvert=\left\lvert \frac{\hat{\theta}-\theta_0}{\hat{\sigma}(\hat{\theta})} \right\rvert<z_{\alpha/2}$。把 $\theta_0$ 移到中间，就是 $\hat{\theta}-z_{\alpha/2}\hat{\sigma}(\hat{\theta})<\theta_0<\hat{\theta}+z_{\alpha/2}\hat{\sigma}(\hat{\theta})$，正好是对应的大样本置信区间。


### 局限性

1. 总会有错误率（第一类 $\alpha$ 和第二类 $\beta$）
2. 统计显著（statistical significance）和实际显著（practical significance）是不同的。样本量足够大的时候，很微小的差异也可以被检测出来，但这个差异是否有实际意义还要由相关领域的专家来判断。