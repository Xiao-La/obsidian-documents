概率和统计的关系：
![[Statistics Basic - 统计基础.png]]
## 抽样

- **总体（Population）：** 所有感兴趣的个体组成的集合。
- **参数（Parameter）：** 总体的数值特征。
- **样本（Sample）：** 总体的子集，用于对整体进行推断。
如果我们知道总体的某个 **定量指标（Quantitative Index）** 服从某个特定的分布，但参数未知，那么可以通过样本推断出总体的参数，这个过程叫做**参数统计推断（Parametric Statistical Inference）**。
假设 $X$ 服从某个 CDF / PDF，其中参数 $\boldsymbol{\theta}$ 未知，记作：
$$
X\sim F(x; \boldsymbol{\theta}) \text{ or } X\sim f(x;\boldsymbol{\theta})
$$
**抽样（Sampling）：** 从总体中选择 $n$ 个个体，记录它们某个定量指标 $X_{1},X_{2}, \dots, X_{n}$，这就组成一个容量为 $n$ 的样本（a sample of size $n$）。
- 注意这里样本用大写的随机变量来记，这是因为抽样之前我们并不知道会抽到什么值。这和抽样的结果（样本观测值）不同。

**简单随机抽样（simple random sampling）：** 用**完全随机**的方式选样本，使总体中**每个个体被选中的概率都相等**。也就是说，样本 $X_1,\dots,X_n$ 满足两点：
1. **相互独立**（independent）：抽到谁不影响下一个抽到谁；
2. **同分布**（identically distributed）：每个 $X_i$ 都和总体 $X$ 的分布一样。
合起来可以写成：
$$X_1,\dots,X_n \overset{\text{i.i.d.}}{\sim} X$$
## 统计量

**统计量（Statistic）** ：设 $X_1,\dots,X_n$ 是来自总体 $X\sim f(x;\boldsymbol\theta)$ 的样本，$g(x_1,\dots,x_n)$ 是一个 $n$ 元函数。定义随机变量
$$T=g(X_1,\dots,X_n),$$
若 $g$ **不含任何未知参数**，则称 $T$ 为一个**统计量**。
统计量是随机变量，它有自己的分布，这些分布叫 **抽样分布 （sampling distribution）**。

常见的统计量：
- **样本均值（sample mean）：**
$$
\overline{X}= \frac{1}{n} \sum _{i=1}^{n}X_{i}
$$
- **样本方差和标准差（sample variance / standard deviation）：**
$$
S^{2}= \frac{1}{n-1}\sum _{i=1}^{n}(X_{i}-\overline{X})^{2}= \frac{1}{n-1} \left( \sum _{i=1}^{n} X_{i}^{2} - n\overline{X}^{2} \right), \quad S=\sqrt{S^{2}}
$$
- 这里除以 $n-1$，直观上是因为，偏差满足 $\sum _{i=1}^{n}(X_{i}-\overline{X})=0$，自由度只有 $n-1$。
- **顺序统计量（Order Statistics）：** 把样本**从小到大排序**，得到
$$X_{(1)}\le X_{(2)}\le\cdots\le X_{(n)}$$
- 统计量 $X_{(1)}=\min\{X_1,\dots,X_n\}$，是最小值；
- 统计量 $X_{(n)}=\max\{X_1,\dots,X_n\}$，是最大值。
- **样本 $p$ 分位数（sample $p$-quantile）：** 一个数，样本中**至多 $100p\%$ 的值比它小**，**至多 $100(1-p)\%$ 的值比它大**。计算公式：
$$Q_p=\begin{cases}X_{(\lfloor np+1\rfloor)}, & np\ \text{不是整数}\\[4pt] \dfrac{X_{(np)}+X_{(np+1)}}{2}, & np\ \text{是整数}\end{cases}$$
- **特殊的分位数**：

| 记号                   | 名称                   |
| -------------------- | -------------------- |
| $Q_{0.5}$            | 样本中位数（sample median） |
| $Q_{0.25}$，也记作 $Q_1$ | 样本下四分位数 / 第一四分位数     |
| $Q_{0.75}$，也记作 $Q_3$ | 样本上四分位数 / 第三四分位数     |
| $Q_3-Q_1$            | 样本四分位距（sample IQR）   |
## 估计

### 点估计

**点估计（Point Estimation）** ：设 $X_1,\dots,X_n$ 是来自总体 $X\sim f(x;\theta_1,\dots,\theta_k)$ 的简单随机样本，$\theta_1,\dots,\theta_k$ 是未知参数。
- 若统计量 $\hat\theta_j(X_1,\dots,X_n)$ 用来估计 $\theta_j$，称 $\hat\theta_j$ 为 $\theta_j$ 的**估计量**（estimator）；
- 代入样本观测值，$\hat\theta_j(x_1,\dots,x_n)$ 称为 $\theta_j$ 的**估计值**（estimate / estimated value）；
- 两者都可以简写为 $\hat\theta_j$。

例如，我们假设总体 $X$ 服从参数为未知的 $\lambda$ 的泊松分布，那么抽样得到 $X_{1},X_{2}, \dots, X_{n}$，由于泊松分布的期望和方差都是 $\lambda$，那么我们就想到用 $\overline{X}$ 或 $S^{2}$ 来作为 $\lambda$ 的估计量。
需要有一些方式来比较估计量的好坏。

#### 无偏性

定义 **无偏性（Unbiasedness）：**
设 $X_1,\dots,X_n$ 是来自总体 $X\sim f(x;\theta_1,\dots,\theta_k)$ 的简单随机样本，$\hat\theta_j(X_1,\dots,X_n)$ 是 $\theta_j$ 的估计量。$\boldsymbol\Theta$ 是 $\boldsymbol\theta=(\theta_1,\dots,\theta_k)$ 的**参数空间**（parameter space），即 $\boldsymbol\theta$ 所有可能取值的集合。
若**对任意** $\boldsymbol\theta\in\boldsymbol\Theta$，都有
$$E_{\boldsymbol\theta}\big(\hat\theta_j\big)=\theta_j,$$
则称 $\hat\theta_j$ 为 $\theta_j$ 的**无偏估计量**（unbiased estimator），否则称为**有偏估计量**（biased estimator）。
- $E_{\boldsymbol\theta}(\hat\theta_j)-\theta_j$ 称为估计量的**偏差**（bias）；
$$\text{bias}(\hat\theta)=E(\hat\theta)-\theta\ \begin{cases}>0 & \text{平均高估}\\ =0 & \text{无偏}\\ <0 & \text{平均低估}\end{cases}$$
- 若偏差不为 0，但当 $n\to\infty$ 时收敛到 0，则称 $\hat\theta_j$ 为 $\theta_j$ 的**渐近无偏估计量**（asymptotically unbiased estimator）。

定理：无论总体服从什么分布，只要总体均值 $\mu=E(X)$ 和总体方差 $\sigma^2=\text{Var}(X)$ 存在，
$$\hat\mu=\bar X,\qquad \hat\sigma^2=S^2$$
分别是 $\mu$ 和 $\sigma^2$ 的**无偏估计量**。
证明：均值的部分容易证明：
$$
\mathrm{E}(\overline{X})= \frac{1}{n} \sum _{i=1}^{n}\mathrm{E}(X_{i})= \frac{1}{n} \cdot n \mu = \mu
$$
另外有：
$$
\operatorname{Var}(\overline{X})= \operatorname{Var}\left(  \frac{1}{n} \sum _{i=1}^{n}X_{i} \right)=\frac{1}{n^{2}} \sum _{i=1}^{n} \operatorname{Var}(X_{i})= \frac{1}{n^{2}} \cdot n \sigma ^{2} = \frac{\sigma ^{2}}{n}
$$
方差的部分：
$$
\begin{aligned}
(n-1) S^{2} &= \sum _{i=1}^{n} (X_{i}-\overline{X})^{2} \\
&=  \sum _{i=1}^{n}((X_{i}-\mu)+(\mu-\overline{X}))^{2} \\
&= \sum _{i=1}^{n} (X_{i}-\mu)^{2} + 2 \sum _{i=1}^{n}(X_{i}-\mu)(\mu-\overline{X}) + \sum _{i=1}^{n} (\mu-\overline{X})^{2} \\
&= \sum _{i=1}^{n} (X_{i}-\mu)^{2} - 2 n(\mu-\overline{X})^{2} + n(\mu-\overline{X})^{2} \\
&= \sum _{i=1}^{n} (X_{i}-\mu)^{2}-n(\mu-\overline{X})^{2}
\end{aligned}
$$
两边取期望：
$$
\begin{aligned}
(n-1)\mathrm{E}(S^{2}) =& n\mathrm{E}(X_{i}-\mu)^{2} -n \mathrm{E}(\overline{X}-\mu)^{2} \\
=& n \operatorname{Var}(X_{i}) - n  \operatorname{Var}(\overline{X}) \\
= & n \cdot \sigma ^{2}-n \cdot \frac{\sigma ^{2}}{n} \\
= & (n-1) \sigma ^{2}
\end{aligned}
$$
于是
$$
\mathrm{E}(S^{2})=\sigma ^{2}
$$

#### 有效性

只用无偏是不够的，例如对泊松分布，$\overline{X}$ 和 $S^{2}$ 都是 $\lambda$ 的无偏估计量，而且对于任意 $c\in \mathbb{R}$，由期望的线性性，$c\overline{X} + (1-c)S^{2}$ 也是无偏估计量（有两个无偏估计量，则有无穷多个无偏估计量）。
于是考虑用 $\operatorname{Var}(\hat{\theta} )=\mathrm{E}(\hat{\theta}-\mathrm{E}(\hat{\theta}))^{2}=\mathrm{E}(\hat{\theta}-\theta)^{2}$ 来评估估计量的好坏。

定义 **相对有效性（Relative Efficiency）：**  设 $X_1,\dots,X_n$ 是来自总体 $X\sim f(x;\theta_1,\dots,\theta_k)$ 的简单随机样本，$\hat\theta_{l1}$ 和 $\hat\theta_{l2}$ 是 $\theta_l$ 的**两个无偏估计量**，$\boldsymbol\Theta$ 是参数空间。若
$$\text{对任意 }\boldsymbol\theta\in\boldsymbol\Theta:\quad \text{Var}_{\boldsymbol\theta}(\hat\theta_{l1})\le\text{Var}_{\boldsymbol\theta}(\hat\theta_{l2}),$$
且**至少有一个** $\boldsymbol\theta$ 使严格不等号 $<$ 成立，则称 $\hat\theta_{l1}$ 比 $\hat\theta_{l2}$ **更有效**（more efficient）。
（这里 $\text{Var}_{\boldsymbol\theta}(\hat\theta_{lj})$ 可简写为 $\text{Var}(\hat\theta_{lj})$）

#### 相合性

我们关心 $n\to \infty$ 时，估计量是否会依概率收敛到真的参数。

定义 **相合性（Consistency）**
设 $X_1,\dots,X_n$ 是来自总体 $X\sim f(x;\theta_1,\dots,\theta_k)$ 的简单随机样本，$\hat\theta_l$ 是 $\theta_l$ 的估计量，$\boldsymbol\Theta$ 是参数空间。若**对任意** $\boldsymbol\theta\in\boldsymbol\Theta$ 和**任意** $\varepsilon>0$，都有
$$\lim_{n\to\infty}P_{\boldsymbol\theta}\big(|\hat\theta_l-\theta_l|>\varepsilon\big)=0,$$
则称 $\hat\theta_l$ 是 $\theta_l$ 的**相合估计量**（consistent estimator），记作 $\hat\theta_l\xrightarrow{P}\theta_l$。

相合性和无偏性互相无法推出，反例：
- 无偏但不相合：$\hat\theta=X_1$ 估计 $\mu$。$E(X_1)=\mu$，无偏。但 $P(|X_1-\mu|>\varepsilon)$ 是**一个和 $n$ 无关的常数**，除非 $X$ 是常数，否则不趋于 0。
- 相合但不（渐近）无偏：设 $\theta=0$，构造
$$P(\hat\theta_n=0)=\frac{n-1}{n},\qquad P(\hat\theta_n=n)=\frac1n$$
- **相合**：对 $\varepsilon>0$，当 $n>\varepsilon$ 时 $P(|\hat\theta_n|>\varepsilon)=P(\hat\theta_n=n)=\frac1n\to0$。
- **不无偏**：$E(\hat\theta_n)=0\cdot\frac{n-1}{n}+n\cdot\frac1n=1\ne0$，偏差恒为 1，**连渐近无偏都不是**。

不过，要判断相合性，有这个好用的充分条件：
- **渐近无偏 + 方差趋于 0 ⟹ 相合** ：若 $\hat\theta$ 是 $\theta$ 的渐近无偏估计，且 $n\to\infty$ 时 $\text{Var}(\hat\theta)\to0$，则 $\hat\theta$ 是 $\theta$ 的相合估计。

**切比雪夫不等式**（Chebyshev's inequality）：若 $X$ 的均值 $\mu$ 和方差 $\sigma^2$ 都存在，则对任意 $k>0$：
$$P(|X-\mu|\ge k\sigma)\le\frac1{k^2}\qquad\text{或}\qquad P(|X-\mu|\ge k)\le\frac{\sigma^2}{k^2}$$
这里 $X$ 的分布可以是任意的。取 $k=2,3$，可知至少 $1-\frac14=75\%$ 的取值落在均值 $\pm2\sigma$ 以内，至少 $1-\frac19\approx88.89\%$ 落在 $\pm3\sigma$ 以内。
- 切比雪夫不等式的证明：令 $D=\{ x:\lvert x-\mu \rvert \geq k \sigma \}$，在 $D$ 上 $\frac{(x-\mu)^{2}}{(k \sigma) ^{2}}\geq1$，那么
$$
\begin{aligned}
P(\lvert X-\mu \rvert\geq k \sigma)=& \int _{D} f(x)\,\mathrm{d}x \\
\leq& \int _{D} \frac{(x-\mu)^{2}}{k^{2} \sigma ^{2}}f(x)\,\mathrm{d}x \\
\leq & \int_{-\infty}^{\infty} \frac{(x-\mu)^{2}}{k^{2} \sigma ^{2}}f(x)\,\mathrm{d}x \\
=& \frac{1}{k^{2} \sigma ^{2}}  \int_{-\infty}^{\infty}  (x-\mu)^{2}f(x)\,\mathrm{d}x\\
= &\frac{1}{k^{2}\sigma ^{2}} \sigma ^{2} = \frac{1}{k^{2}}
\end{aligned}
$$
有了切比雪夫不等式，就可以证明前面的那个充分条件：记偏差 $b_n=E(\hat\theta)-\theta\to0$。当 $n$ 足够大时，$|b_n|<\frac\varepsilon2$。由三角不等式，
$$|\hat\theta-\theta|\le|\hat\theta-E\hat\theta|+|b_n|,$$
所以 $|\hat\theta-\theta|>\varepsilon$ 蕴含 $|\hat\theta-E\hat\theta|>\frac\varepsilon2$，于是
$$P(|\hat\theta-\theta|>\varepsilon)\le P\Big(|\hat\theta-E\hat\theta|>\frac\varepsilon2\Big)\le\frac{4\,\text{Var}(\hat\theta)}{\varepsilon^2}\to0$$


**无论总体是什么分布**，只要 $\mu$ 和 $\sigma^2$ 存在，$\hat\mu=\bar X$ 和 $\hat\sigma^2=S^2$ 分别是 $\mu$ 和 $\sigma^2$ 的**相合估计量**。
- 由弱大数定律，$\overline{X}\xrightarrow[]{P}\mu$。
- 对于 $S^{2}$：
$$S^2=\frac{1}{n-1}\Big(\sum X_i^2-n\bar X^2\Big)=\underbrace{\frac{n}{n-1}}_{\to1}\cdot\underbrace{\frac1n\sum X_i^2}_{\xrightarrow{P}E(X^2)}-\underbrace{\frac{n}{n-1}}_{\to1}\cdot\underbrace{\bar X^2}_{\xrightarrow{P}\mu^2}$$
- 所以 $S^2\xrightarrow{P}E(X^2)-\mu^2=\text{Var}(X)=\sigma^2$。（这里用到了依概率收敛在连续函数下保持）

#### 矩估计法

一种构造点估计量的方法。

**矩**（moment）就是随机变量**幂的期望**。
设 $X_1,\dots,X_n$ 是来自 $X\sim f(x;\theta_1,\dots,\theta_k)$ 的简单随机样本。
**$k$ 阶矩（原点矩）**：
$$\mu_k=E(X^k)\ \ (\text{总体 }k\text{ 阶矩}),\qquad M_k=\frac1n\sum_{i=1}^nX_i^k\ \ (\text{样本 }k\text{ 阶矩})$$
**$k$ 阶中心矩**（$k\ge2$）：
$$\tilde\mu_k=E\big[(X-\mu_1)^k\big]\ \ (\text{总体}),\qquad \tilde M_k=\frac1n\sum_{i=1}^n(X_i-\bar X)^k\ \ (\text{样本})$$
这里分为总体矩（population moment）和 样本矩（sample moment）。

| |总体（参数的函数，是常数）|样本（统计量，是随机变量）|
|---|---|---|
|1 阶矩|$\mu_1=E(X)=\mu$|$M_1=\bar X$|
|2 阶矩|$\mu_2=E(X^2)$|$M_2=\frac1n\sum X_i^2$|
|2 阶中心矩|$\tilde\mu_2=\text{Var}(X)=\sigma^2$|$\tilde M_2=\frac1n\sum(X_i-\bar X)^2=\tilde S^2$|
矩估计，就是让总体矩等于样本矩，解方程，从而构造出每个参数的一个估计量，这个估计量是 $k$ 阶矩的函数。步骤为：
- **Step 1**：把总体矩写成参数的函数，并令其等于样本矩（**有 $k$ 个未知参数，就列 $k$ 个方程**，也可以使用中心矩来替代这里的原点矩列方程。如果某一阶的矩不包含参数，可以跳过，再往高阶列）：
$$\begin{cases}\mu_1=h_1(\theta_1,\dots,\theta_k)=M_1\\ \quad\cdots\cdots\\ \mu_k=h_k(\theta_1,\dots,\theta_k)=M_k\end{cases}$$
- **Step 2**：解方程组，把参数反解成样本矩的函数：
$$\theta_l=g_l(M_1,\dots,M_k),\quad l=1,\dots,k$$
- **Step 3**：$\hat\theta_l=g_l(M_1,\dots,M_k)=\tilde g_l(X_1,\dots,X_n)$ 称为 $\theta_l$ 的**矩估计**（moment estimator）。

例如，**无论总体是什么分布**，只要 $\mu$ 和 $\sigma^2$ 存在，
$$\hat\mu=M_1=\bar X,\qquad \hat\sigma^2=\tilde M_2=\tilde S^2=\frac{(n-1)S^2}{n}$$
分别是 $\mu$ 和 $\sigma^2$ 的**矩估计**。注意到这里 $\hat{\sigma}^{2}$ 并不是无偏的，只是渐近无偏。矩估计只是给出了一种构造估计量的方法，不保证这个估计量的好坏。

矩估计是不唯一的。例如，对泊松分布的 $\lambda$ 做矩估计：
**(1) 用一阶矩**：$\mu_1=E(X)=\lambda$，令其等于 $M_1$，得
$$\hat\lambda_1=M_1=\bar X$$
**(2) 用二阶原点矩**：$\mu_2=E(X^2)=\text{Var}(X)+[E(X)]^2=\lambda+\lambda^2$。令 $\lambda^2+\lambda=M_2$，解一元二次方程并取正根：
$$\hat\lambda_2=\sqrt{M_2+\frac14}-\frac12=\sqrt{\frac{\sum X_i^2}{n}+\frac14}-\frac12$$
**(3) 用二阶中心矩**：$\tilde\mu_2=\text{Var}(X)=\lambda$，得
$$\hat\lambda_3=\tilde M_2=\frac1n\sum(X_i-\bar X)^2$$
一般优先用低阶矩。

#### 极大似然估计法

一种构造点估计量的方法。

矩估计只利用了矩的信息，而 **极大似然法**（method of maximum likelihood）**直接利用总体分布的形式**。它的思想是，取那组使得观测到手头数据的可能性最大的参数。

用似然（Likelihood）这个词，是因为它描述的是估计的参数有多像真的参数。

定义 **似然函数与极大似然估计（Maximum Likelihood Estimation）**
设 $\boldsymbol X=(X_1,\dots,X_n)$ 是来自 $X\sim f(x;\boldsymbol\theta)$ 的简单随机样本，观测值为 $\boldsymbol x=(x_1,\dots,x_n)$，$\boldsymbol\Theta$ 是参数空间。
**似然函数**（likelihood function）是 $\boldsymbol\theta$ 的函数，衡量观测到 $\boldsymbol X=\boldsymbol x$ 的可能性（乘积就相当于求联合分布）：
$$\mathcal L(\boldsymbol\theta;x_1,\dots,x_n)=\prod_{i=1}^nf(x_i;\boldsymbol\theta),\quad\boldsymbol\theta\in\boldsymbol\Theta$$
若存在 $\hat{\boldsymbol\theta}=\hat{\boldsymbol\theta}(x_1,\dots,x_n)$ 使得
$$\mathcal L(\hat{\boldsymbol\theta})=\max_{\boldsymbol\theta\in\boldsymbol\Theta}\mathcal L(\boldsymbol\theta;x_1,\dots,x_n),$$
则 $\hat{\boldsymbol\theta}(x_1,\dots,x_n)$ 称为 $\boldsymbol\theta$ 的**极大似然估计值（Maximum Likelihood Estimate / MLE）**，相应的 $\hat{\boldsymbol\theta}(X_1,\dots,X_n)$ 称为**极大似然估计量（Estimator）**。两者都记作 $\hat{\boldsymbol\theta}$。

最大化 $\mathcal L$ 等价于最大化**对数似然函数**（log-likelihood function）：
$$\ell(\boldsymbol\theta;\boldsymbol x)=\log\mathcal L(\boldsymbol\theta;\boldsymbol x)=\sum_{i=1}^n\log f(x_i;\boldsymbol\theta)$$
所以要求某个参数的最大似然估计值，令 $\ell$ 对这个参数求的（偏）导为 $0$ 即可。

一个不能求导的例子：$X\sim U(0,\theta)$，要估计 $\theta$，那么
$$\mathcal L(\theta;\boldsymbol x)=\prod_{i=1}^n\frac1\theta=\frac1{\theta^n}\ \Longrightarrow\ \ell=-n\log\theta,\qquad\frac{d\ell}{d\theta}=-\frac n\theta\ne0$$导数**永远不等于 0**。
这里的方法是，观察到 $\mathcal{L}$ 是 $\theta$ 的单调递减函数，且这里 $\theta\geq X_{(n)}$，于是取估计值 $\hat{\theta}=X_{(n)}$ 能使得 $\mathcal{L}$ 最大。事实上，若 $\theta <X_{(n)}$，那么不可能观测到 $X_{(n)}$，于是完整的似然函数为：
$$
\mathcal L(\theta;\boldsymbol x)=\begin{cases}\dfrac1{\theta^n}, & \theta\ge x_{(n)}\\[6pt]0, & \theta<x_{(n)}\end{cases}$$
看这个完整的似然函数，最大值就显然了。
通常，**当参数出现在分布的定义域（支撑集）里时**，比如 $U(0,\theta)$、$U(a,b)$，或带位置参数的指数分布，求导就容易失效。遇到这种情况，就直接分析 $\mathcal L$ 的单调性。

极大似然法是一个非常强大的方法。**在温和的正则条件下**（under mild regularity conditions）（也就是说，分布足够光滑，且支撑集不依赖于参数），**矩估计和 MLE 都是相合的、渐近无偏的**估计量，且大样本时，MLE **近似服从正态分布**，这叫**渐近正态性**（asymptotic normality）。

### 区间估计

相比于点估计，区间估计是给出一个参数的估计范围。一般做法是：找**两个统计量** $\hat\theta_1(X_1,\dots,X_n)\le\hat\theta_2(X_1,\dots,X_n)$，用**随机区间** $(\hat\theta_1,\hat\theta_2)$ 来估计 $\theta$ 的范围。
- 这里区间的两端都是统计量，所以是随机变量，依据样本而变化。
- 精度（Precision）和覆盖概率（Coverage Probability）需要权衡。区间越宽，覆盖概率越大，但精度就越低。
- 置信区间（Confidence Interval, CI）是最常用的一种区间估计。

定义 **置信区间（Confidence Interval）：**
设 $X_1,\dots,X_n$ 是来自总体 $X\sim f(x;\theta_1,\dots,\theta_k)$ 的简单随机样本。对任意 $\alpha\in(0,1)$，若存在两个统计量 $\hat\theta_{l1}(X_1,\dots,X_n)$ 和 $\hat\theta_{l2}(X_1,\dots,X_n)$，使得
$$P_{\boldsymbol\theta}\big(\hat\theta_{l1}<\theta_l<\hat\theta_{l2}\big)\ge1-\alpha,\quad\forall\boldsymbol\theta\in\boldsymbol\Theta,$$
则称 $(\hat\theta_{l1},\hat\theta_{l2})$ 为 $\theta_l$ 的**置信水平为 $1-\alpha$ 的置信区间**（confidence interval with confidence level $1-\alpha$），简称 **$100(1-\alpha)\%$ 置信区间**。
$\hat\theta_{l1}$ 和 $\hat\theta_{l2}$ 分别称为**置信下限**（confidence lower limit）和**置信上限**（confidence upper limit）。

常用的 $\alpha$ 是 **0.1、0.05、0.01**，分别对应 **90%、95%、99%** 置信区间。

例如：$X_1,\dots,X_n$ 是来自 $X\sim N(\mu,\sigma^2)$ 的简单随机样本，**$\sigma^2$ 已知**。求未知参数 $\mu$ 的 $100(1-\alpha)\%$ 置信区间。
- 从点估计 $\overline{X}$ 出发，构建区间 $(\overline{X}-c_{1},\overline{X}+c_{2})$。这里 $\overline{X}\sim N\left( \mu,  \frac{\sigma ^{2}}{n} \right)$。
- 于是标准化之后得到 $1-\alpha=P(\mu-c_2<\bar X<\mu+c_1)=P\Big(-\frac{\sqrt n c_2}{\sigma}<Z<\frac{\sqrt n c_1}{\sigma}\Big)$。
- 要让宽度 $c_{1}+c_{2}$ 最小，只需取 $c_{1}=c_{2}= z_{\alpha / 2} \frac{\sigma}{\sqrt{n}}$。
- 这里 $z_{\alpha / 2}$ 为**上 $\alpha/2$ 分位点**（upper $\alpha/2$-quantile），定义为 $P(Z>z_{\alpha / 2}) = \frac{\alpha}{2}$，其中 $Z\sim N(0,1)$，这可以查表得到。（例如 $z_{0.025}$ 是 $N(0,1)$ 的 97.5% 分位数）
**结论：$\sigma^2$ 已知时，$\mu$ 的 $100(1-\alpha)\%$ 置信区间为**
$$\Big(\bar X-z_{\alpha/2}\frac{\sigma}{\sqrt n},\ \ \bar X+z_{\alpha/2}\frac{\sigma}{\sqrt n}\Big)$$
常简写为 $\bar X\pm z_{\alpha/2}\frac{\sigma}{\sqrt n}$。

如何理解一个代入了样本观测值算出来的置信区间，例如一个 95% 置信区间？
- 不能理解为，这个区间覆盖真值的概率为 95%，因为它要么覆盖了，要么没覆盖，没有随机性。
- 也不能理解为，95% 的样本观测值落在这个区间里。
- 正确的理解方式是：抽 $M$ 组样本，每组用同一种方法算出一个“95% 置信区间”，那么当 $M\to \infty$ 时，盖住真值的区间所占比例**依概率收敛**到 95%。

如果上面的例子中，$\sigma ^{2}$ 未知怎么办？可以用相合估计 $S^{2}$ 来代替未知的 $\sigma ^{2}$。于是有
$$
1-\alpha=P\left(  - \frac{\sqrt{n}c_{2}}{S}\leq T\leq \frac{\sqrt{n}c_{1}}{S} \right)
$$
其中 $T= \frac{\overline{X} - \mu}{S / \sqrt{n}}$。这里 $T$ 的精确分布叫做 Student t 分布，但是当样本量 $n$ 很大时， $T$ 近似服从 $N(0,1)$。于是可以得到 **大样本置信区间（large sample confidence interval）：**
$$\Big(\bar X-z_{\alpha/2}\frac{S}{\sqrt n},\ \ \bar X+z_{\alpha/2}\frac{S}{\sqrt n}\Big)$$
#### 构造置信区间的一般方法

定义**标准误差**（standard error）： $\hat\theta_l$ 是 $\theta_l$ 的**无偏**估计，它的标准差
$$\sigma(\hat\theta_l)=\text{SD}(\hat\theta_l)$$
称为 $\hat\theta_l$ 的**标准误差**。
注意区分：$\sigma$ 是**总体**的标准差，$\sigma(\hat\theta_l)$ 是**估计量**的标准差。例如 $\bar X$ 的标准误差是 $\frac{\sigma}{\sqrt n}$，不是 $\sigma$。

**一般方法（Construction of Confidence Intervals）**
 **情形一：精确置信区间。** 若 $\hat\theta_l$ **精确地**服从正态分布 $N\big(\theta_l,\sigma^2(\hat\theta_l)\big)$，且 $\sigma^2(\hat\theta_l)$ **不依赖任何未知参数**，则 $\theta_l$ 的**精确** $100(1-\alpha)\%$ 置信区间为
$$\hat\theta_l\pm z_{\alpha/2}\,\sigma(\hat\theta_l)$$
**情形二：大样本置信区间。** 若 $\hat\theta_l$ **近似**服从 $N\big(\theta_l,\sigma^2(\hat\theta_l)\big)$，**或者** $\sigma^2(\hat\theta_l)$ 依赖未知参数，且 $\hat\sigma^2(\hat\theta_l)$ 是 $\sigma^2(\hat\theta_l)$ 的**相合估计**，则 $\theta_l$ 的**大样本** $100(1-\alpha)\%$ 置信区间为$$\hat\theta_l\pm z_{\alpha/2}\,\hat\sigma(\hat\theta_l)$$
