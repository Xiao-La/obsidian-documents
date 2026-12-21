![[Wave-2-diagram.png|600]]

取弦上一小段 $\Delta x$，竖直方向的合力为
$$
F_{\text{net},y}=\tau\sin\theta_{2}-\tau\sin\theta_{1}
$$
小角度时 $\sin\theta\approx\theta\approx\tan\theta=S$，其中斜率 $S=\frac{\partial y}{\partial x}$，于是
$$
F_{\text{net},y}\approx\tau(S_{2}-S_{1})=\tau\Delta S
$$
又 $\Delta m=\mu\Delta x$，$a_{y}=\frac{\partial^{2}y}{\partial t^{2}}$，由牛顿第二定律 $F_{\text{net},y}=(\Delta m)a_{y}$：
$$
\tau\Delta S=\mu\Delta x \frac{\partial^{2}y}{\partial t^{2}}
$$
$$
\lim_{ \Delta x \to 0 } \frac{\Delta S}{\Delta x}=\frac{\partial^{2}y}{\partial x^{2}}=\frac{1}{\tau / \mu} \frac{\partial^{2}y}{\partial t^{2}}=\frac{1}{v^{2}} \frac{\partial^{2}y}{\partial t^{2}},\quad v=\sqrt{ \frac{\tau}{\mu} }
$$