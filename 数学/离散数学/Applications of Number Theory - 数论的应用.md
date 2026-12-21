前置： [[Number Theory - 数论]]


## 伪随机数生成器

**线性同余法（Linear Congruential Method）。** 四个参数：
- 模数 $m$
- 乘数 $a$
- 增量 $c$
- 种子 $x_{0}$
那么可以得到伪随机数序列 $x_{1},x_{2},\dots,x_{n},\dots$，这里 $0\leq x_{i}<m$：
$$
x_{n+1}=(ax_{n}+c)\pmod{m}
$$
这种方法很容易被攻击，不能用于安全性依赖于随机性的情景。

## 哈希函数

把任意长度的数据映射到固定长度。
例如简单地使用哈希函数 $h(x)=x\bmod n$，把 $x$ 存到位置 $h(x)$ 就是一种数据结构：哈希表。遇到哈希冲突，可以向后移一位存，或者在那个位置开一个链表。
**Bloom Filter：** 一种概率性的数据结构，查询在常数时间，且让“假阳性”的概率尽可能低。

## 数论在密码学中的应用

Cryptography（密码学）=kryptos（秘密）+graphos（写）
这个词来自 Edgar Allan Poe。

### 对称密码学

直到 1970s。
对称：加密和解密的钥匙是相同的。因此，要提前协商一个私钥（Private Key）$k$。
例如凯撒密码：
- 加密： $i\to(i+k)\bmod26$
- 解密：$j\to (j-k) \bmod26$
- 问题在于，密钥只有 $26$ 种。
- 更进一步，有更一般的置换密码（Substitution Cipher）：把原字母表对应到另一个顺序的字母表，这样就有 $26!$ 种密钥了。
- 但是，仍然可以通过统计字母（的组合）出现的频率来破解密钥。

Kerckhoffs's Principle：即使算法已知了，只要密钥未知，系统也应该安全。
### 非对称密码学

概念：1976 W.Diffie, M.Hellman, ***New directions in cryptography***: **"We stand today on the brink of a revolution in cryptography."**
实现：R.**R**ivest, A.**S**hamir, L.**A**dleman,  ***A method for obtaining digital signatures and public-key cryptosystems***
![[Number Theory - 数论-11.png]]
在公钥密码学中，不再需要提前协商密钥了。不过由于效率比较慢，通常可以通过 **公钥密码学** 来传递 **对称密码学** 的 **密钥**，然后后续使用对称加密。
另一方面，可以存在 **数字签名** 了。私钥可以用来证明身份，所有人都能用公钥来核验。

**RSA 算法。** （Plain RSA）选择两个不同的大质数 $p,q$，令 $n=pq$，那么 $\phi(n)=(p-1)(q-1)$。加密（Encryption）和解密（Decryption）的密钥 $e,d$ 需要满足：
$$
\gcd(e,\phi(n))=1
$$
$$
ed\equiv 1 \pmod{\phi(n)}
$$
那么加密：
$$
C=M^{e} \bmod n
$$
解密：
$$
M=C^{d} \bmod n
$$
这里公钥就是 $(e,n)$，私钥就是 $d$。

正确性证明：只需要证明
$$
\forall x\in \mathbb{Z}_{n},x^{ed}\equiv x\pmod{n}
$$
- Case 1: $\gcd(x,n)=1$。那么由欧拉定理，$x^{\phi(n)}\equiv1 \pmod{n}$。于是
$$
x^{ed}\equiv x^{k\phi(n)+1}\equiv(x^{\phi(n)})^{k}\cdot x\equiv x \pmod{n}
$$
- 这也可以通过费马小定理+中国剩余定理证明。
- Case 2: $\gcd(x,n)=p$。那么 $x=tp,\gcd(t,q)=1$。 只需证明
$$
x^{ed}-x=x(x^{ed-1}-1)\equiv0 \pmod{n}
$$
- 这里 $x$ 有因子 $p$，$x^{ed-1}-1=x^{k(p-1)(q-1)}-1$ 有因子 $q$（由费马小定理），于是成立。
- Case 3: $\gcd(x,n)=q$。这与 Case 2 相同。
- Case 4: $\gcd(x,n)=n$，那么 $x=0$，显然成立。

安全性：给定了 $e$ 和 $n$，算出 $\phi(n)$ 和分解 $n$ 一样都很难，进而算出 $d$ 也是很难的。实际使用上，RSA 的密钥大概是 1024 到 2048 位。

应用：SSL/TLS 协议；数字签名。
数字签名：最朴素的方法就是
$$
S=M^{d}\bmod n
$$
验证签名：
$$
M=S^{e} \bmod n
$$
但是这不安全，因为可以从已有的签名 $(M_{1},S_{1}),(M_{2},S_{2})$中构造新的签名 $(M_{1}M_{2},S_{1}S_{2})$。
实际上需要一整套安全的标准。

### 离散对数问题

整数 $y$ 以 $b$ 为底的 **离散对数（Discrete Logarithm）$x$**，为满足下式：
$$
b^{x}\equiv y\pmod n
$$
给定 $b,y,n$，计算 $x$ 就是离散对数问题，这是很困难的。

**El Gamal 加密。**
- 私钥：$x$。这里 $1<x<p-2$。
- 公钥：$p,g,y$。这里 $p$ 是一个素数，$g$ 是 $\mathbb{Z}_{p}$ 的一个生成元，且 $y=g ^{x}\bmod p$。
- 加密：要加密 $M$。选一个随机数 $k\in \mathbb{Z}_{p-1}$，令
$$
a=g ^{k} \bmod p, b=My ^{k} \bmod p
$$
- 那么密文就是 $(a,b)$。
- 解密： $M=b(a^{x})^{-1}\bmod p$。

用于数字签名：选取随机数 $k$，满足 $\gcd(k,p-1)=1$。
$$
a=g ^{k} \bmod p, b= k ^{-1} (M-xa)\bmod (p-1)
$$
验证：
$$
y ^{a} a^{b} \equiv g ^{M} \pmod{p}
$$

**Diffie-Hellman Key Exchange Protocol**
这里 $\alpha$ 是 $\mathbb{Z}_{p}$ 的一个生成元，$X_{A},X_{B}$ 保密作为私钥，于是就在只交换 $Y_{A},Y_{B}$ 的情况下得到了相同的密钥 $k$。

| User A | User B |
| --- | --- |
| Generate random $X_A<p$ | Generate random $X_B<p$ |
| Calculate $Y_A=\alpha^{X_A}\bmod p$ | Calculate $Y_B=\alpha^{X_B}\bmod p$ |
| $Y_A\rightarrow$ | $\leftarrow Y_B$ |
| Calculate $k=(Y_B)^{X_A}\bmod p$ | Calculate $k=(Y_A)^{X_B}\bmod p$ |

量子计算对于大整数分解问题与离散对数问题有较快的解决，因此挑战了公钥密码学。后量子时代的公钥密码学需要解决密钥封装（KEM），数字签名；需要找其他的困难问题。技术路线有：
- Lattice, Code, Isogeny, Multivariable, Hash
密码学除了加密解密之外：
- 数字签名
- 零知识证明
- 保护隐私的数据查询
- 网上（无需信任中心化服务器与彼此）的打牌
- 电子投票（E-Voting）
- 电子拍卖
- 全同态加密（加密 $E(m)$，且要可以用来算 $E(f(m))$）
