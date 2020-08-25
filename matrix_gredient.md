# 矩阵求导
矩阵求导，想必许多领域能见到。统计学，经济学，优化，机器学习等等，在对目标问题建立数学模型之后，问题往往被抽象为关于矩阵的优化问题。于是免不了需要对矩阵进行求导等操作。

简单的向量和矩阵求导，大多数熟悉这些计算的人，应该都能直接写下，然而复杂的矩阵函数求导则没那么简单，著名的`matrix cookbook`为广大的研究者们提供了一本大字典，里面有着各种简单到复杂矩阵和向量的求导法则，但是如果你的好奇心和我一样重，那么你肯定不会满足于查字典这种方法，特别是在推导公式一气呵成满纸乱飞的时候，查字典岂不是大煞风景？

事实上，所有求导的法则都可以从最基本的求导规则推导出来。不知你有没发现，不同的文献中，同样的式子求导的结果有时候会不一样，仔细观察会发现刚好相差一个转置，于是我们得先说说求导的两个派别（布局）。

## 1 布局(Layout)

不知道为什么会是这个名字，总之矩阵求导有两种布局，==分子布局==(`numerator layout`)和==分母布局==(`denominator layout`)。
为了阐明这两种布局的区别，我们先来看最简单的求导规则。

> 说明：标量、向量、矩阵的数学表达
>
> - 标量：小写字母、细体、倾斜，如：$a$
> - 向量：小写字母、粗体、正体，如：$\mathbf{x}$
> - 矩阵：大写字母、粗体、正体，如：$\mathbf{A}$

首先是向量$\mathbf{y}$对标量$x$求导，我们假定所有的向量都是==列向量==，
$$
\mathbf{y}=
\begin{bmatrix}
y_1 \\ y_2 \\ \vdots \\ y_m
\end{bmatrix}
$$
在**分子布局**下，
$$
\frac{\partial \mathbf{y}}{\partial x} = 
\begin{bmatrix}
\frac{\partial y_1}{\partial x} \\ \frac{\partial y_2}{\partial x} \\ \vdots \\ \frac{\partial y_m}{\partial x}
\end{bmatrix}
$$
而在**分母布局**下，
$$
\frac{\partial \mathbf{y}}{\partial x} = 
\begin{bmatrix}
\frac{\partial y_1}{\partial x} & \frac{\partial y_2}{\partial x} & \cdots & \frac{\partial y_m}{\partial x}
\end{bmatrix}
$$
**以下都是在分母布局下的定义**。

## 2 基本的求导规则(定义)(分母布局)

这一部分，我们将看到一些基本的求导规则，这些与其说是规则，倒不如说是定义。因此这一部分是需要好好理解并且记忆（如果你看一遍还记不住的话）的。

### 向量$\mathbf{y}$对标量$x$求导：

$$
\mathbf{y}=
\begin{bmatrix}
y_1 \\ y_2 \\ \vdots \\ y_m
\end{bmatrix}
\in \mathbb{R}^{m \times 1}
\text{,} \quad
\frac{\partial \mathbf{y}}{\partial x} = 
\begin{bmatrix}
\frac{\partial y_1}{\partial x} & \frac{\partial y_2}{\partial x} & \cdots & \frac{\partial y_m}{\partial x}
\end{bmatrix}
\in \mathbb{R}^{1 \times m}
$$

其中，$\mathbf{y} \in \mathbb{R}^{m \times 1}, x \in \mathbb{R}^{1 \times 1}, \frac{\partial \mathbf{y}}{\partial x} \in \mathbb{R}^{1 \times m}$

### 标量$y$对向量$\mathbf{x}$求导：

$$
\mathbf{x}=
\begin{bmatrix}
x_1 \\ x_2 \\ \vdots \\ x_m
\end{bmatrix}
\in \mathbb{R}^{m \times 1}
\text{,} \quad
\frac{\partial y}{\partial \mathbf{x}}=
\begin{bmatrix}
\frac{\partial y}{\partial x_1} \\ \frac{\partial y}{\partial x_2} \\ \vdots \\ \frac{\partial y}{\partial x_m}
\end{bmatrix}
\in \mathbb{R}^{m \times 1}
$$

其中，$y \in \mathbb{R}^{1 \times 1}, \mathbf{x} \in \mathbb{R}^{m \times 1}, \frac{\partial y}{\partial \mathbf{x}} \in \mathbb{R}^{m \times 1}$

注意到，标量对向量求导和向量对标量求导刚好反过来。

### 向量$\mathbf{y}$对向量$\mathbf{x}$求导：

$$
\mathbf{x}=
\begin{bmatrix}
x_1 \\ x_2 \\ \vdots \\ x_n
\end{bmatrix}
\in \mathbb{R}^{n \times 1}
\text{,} \quad
\mathbf{y}=
\begin{bmatrix}
y_1 \\ y_2 \\ \vdots \\ y_m
\end{bmatrix}
\in \mathbb{R}^{m \times 1}
$$

$$
\frac{\partial\mathbf{y}}{\partial\mathbf{x}}=
\begin{bmatrix}
\frac{\partial y_{1}}{\partial x_{1}} & \frac{\partial y_{2}}{\partial x_{1}} & \cdots & \frac{\partial y_{m}}{\partial x_{1}} \\
\frac{\partial y_{1}}{\partial x_{2}} & \frac{\partial y_{2}}{\partial x_{2}} & \cdots & \frac{\partial y_{m}}{\partial x_{2}} \\
\vdots & \vdots & \ddots & \vdots \\
\frac{\partial y_{1}}{\partial x_{n}} & \frac{\partial y_{2}}{\partial x_{n}} & \cdots & \frac{\partial y_{m}}{\partial x_{n}}
\end{bmatrix}
\in \mathbb{R}^{n \times m}
$$

其中，$\mathbf{y} \in \mathbb{R}^{m \times 1}, \mathbf{x} \in \mathbb{R}^{n \times 1}, \frac{\partial \mathbf{y}}{\partial \mathbf{x}} \in \mathbb{R}^{n \times m}$

### 矩阵$\mathbf{Y}$对标量$x$求导：

$$
\mathbf{Y}=
\begin{bmatrix}
y_{11} & y_{12} & \cdots & y_{1n} \\
y_{21} & y_{22} & \cdots & y_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
y_{m1} & y_{m2} & \cdots & y_{mn}
\end{bmatrix}
\in \mathbb{R}^{m \times n}
\text{,} \quad
\frac{\partial\mathbf{Y}}{\partial x}=
\begin{bmatrix}
\frac{\partial y_{11}}{\partial x} & \frac{\partial y_{21}}{\partial x} & \cdots & \frac{\partial y_{m1}}{\partial x} \\
\frac{\partial y_{12}}{\partial x} & \frac{\partial y_{22}}{\partial x} & \cdots & \frac{\partial y_{m2}}{\partial x} \\
\vdots & \vdots & \ddots & \vdots \\
\frac{\partial y_{1n}}{\partial x} & \frac{\partial y_{2n}}{\partial x} & \cdots & \frac{\partial y_{mn}}{\partial x}
\end{bmatrix}
\in \mathbb{R}^{n \times m}
$$

其中，$\mathbf{Y} \in \mathbb{R}^{m \times n}, x \in \mathbb{R}^{1 \times 1}, \frac{\partial \mathbf{Y}}{\partial x} \in \mathbb{R}^{n \times m}$

### 标量$y$对矩阵$\mathbf{X}$求导：

$$
\mathbf{X}=
\begin{bmatrix}
x_{11} & x_{12} & \cdots & x_{1n} \\
x_{21} & x_{22} & \cdots & x_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
x_{m1} & x_{m2} & \cdots & x_{mn}
\end{bmatrix}
\in \mathbb{R}^{m \times n}
\text{,} \quad
\frac{\partial y}{\partial\mathbf{X}}=
\begin{bmatrix}
\frac{\partial y}{\partial x_{11}} & \frac{\partial y}{\partial x_{12}} & \cdots & \frac{\partial y}{\partial x_{1n}} \\
\frac{\partial y}{\partial x_{21}} & \frac{\partial y}{\partial x_{22}} & \cdots & \frac{\partial y}{\partial x_{2n}} \\
\vdots & \vdots & \ddots & \vdots \\
\frac{\partial y}{\partial x_{m1}} & \frac{\partial y}{\partial x_{m2}} & \cdots & \frac{\partial y}{\partial x_{mn}}
\end{bmatrix}
\in \mathbb{R}^{m \times n}
$$

其中，$y \in \mathbb{R}^{1 \times 1}, \mathbf{x} \in \mathbb{R}^{m \times n}, \frac{\partial y}{\partial \mathbf{X}} \in \mathbb{R}^{m \times n}$

事实上，直观上看，凡是对标量求导，结果的形式都要==转置==，而标量对向量和矩阵求导则位置保持不动。这样总结方便我们记忆。
总的来说，涉及矩阵和向量的求导不外乎五大类别，

- 向量对标量
- 标量对向量
- 向量对向量
- 矩阵对标量
- 标量对矩阵

这些定义我在上面都已经一一列出。接下来是时候去看一些更加复杂的东西了。

## 3 维度分析

接下来我们来看一些常见的求导。
首先是$\frac{\partial \mathbf{Ax}}{\partial \mathbf{x}} $，注意到：
$$
\mathbf{A}=
\begin{bmatrix}
a_{11} & a_{12} & \cdots & a_{1n} \\
a_{21} & a_{22} & \cdots & a_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}
\in \mathbb{R}^{m \times n}
\text{,} \quad
\mathbf{x}=
\begin{bmatrix}
x_1 \\ x_2 \\ \vdots \\ x_n
\end{bmatrix}
\in \mathbb{R}^{n \times 1}
$$

$$
\mathbf{Ax}=
\begin{bmatrix}
(\mathbf{Ax})_1 \\
(\mathbf{Ax})_2 \\
\vdots \\
(\mathbf{Ax})_m
\end{bmatrix}=
\begin{bmatrix}
a_{11}x_1+a_{12}x_2+\cdots+a_{1n}x_n \\
a_{21}x_1+a_{22}x_2+\cdots+a_{2n}x_n \\
\vdots \\
a_{m1}x_1+a_{m2}x_2+\cdots+a_{mn}x_n
\end{bmatrix}
$$

$$
\text{即，}(\mathbf{Ax})_i=a_{i1}x_1+a_{i2}x_2+\cdots+a_{in}x_n
$$

于是利用向量对向量求导法则，我们有
$$
\frac{\partial \mathbf{Ax}}{\partial \mathbf{x}}=
\begin{bmatrix}
\frac{\partial(\mathbf{Ax})_{1}}{\partial x_{1}} & \frac{\partial(\mathbf{Ax})_{2}}{\partial x_{1}} & \cdots & \frac{\partial(\mathbf{Ax})_{m}}{\partial x_{1}} \\
\frac{\partial(\mathbf{Ax})_{1}}{\partial x_{2}} & \frac{\partial(\mathbf{Ax})_{2}}{\partial x_{2}} & \cdots & \frac{\partial(\mathbf{Ax})_{m}}{\partial x_{2}} \\
\vdots & \vdots & \ddots & \vdots \\
\frac{\partial(\mathbf{Ax})_{1}}{\partial x_{n}} & \frac{\partial(\mathbf{Ax})_{2}}{\partial x_{n}} & \cdots & \frac{\partial(\mathbf{Ax})_{m}}{\partial x_{n}}
\end{bmatrix}=
\begin{bmatrix}
a_{11} & a_{21} & \cdots & a_{m1} \\
a_{12} & a_{22} & \cdots & a_{m2} \\
\vdots & \vdots & \ddots & \vdots \\
a_{1n} & a_{2n} & \cdots & a_{mn}
\end{bmatrix}=
\mathbf{A}^{\mathrm{T}}
$$
理论上对于任意的表达式，我们都可以通过定义出发，利用上面这种形式推导得到。
但是对于一些复杂的求导，这个时候恐怕逐项展开分析就不是很靠谱了。
我们先来看求导分类的前三类(向量对标量、标量对向量、向量对向量)，对于这三类问题，我们来看一个非常强大的方法，通过**分析维度**来得到结果。

### 向量$\mathbf{Au}$对向量$\mathbf{x}$求导：

考虑$\frac{\partial\mathbf{Au}}{\partial\mathbf{x}}$，$\mathbf{A}$与$\mathbf{x}$无关，所以$\mathbf{A}$肯定可以先提出求导式，至于去哪了暂时不清楚。

假如：
$$
\mathbf{A} \in \mathbb{R}^{m \times n}
\text{,} \quad
\mathbf{u} \in \mathbb{R}^{n \times 1}
\text{,} \quad
\mathbf{x} \in \mathbb{R}^{p \times 1}
$$
并且能够推算出：
$$
\mathbf{Au} \in \mathbb{R}^{m \times 1}
\text{,} \quad
\frac{\partial \mathbf{u}}{\partial \mathbf{x}} \in \mathbb{R}^{p \times n}
\text{,} \quad
\frac{\partial \mathbf{Au}}{\partial \mathbf{x}} \in \mathbb{R}^{p \times m}
$$
我们知道最后结果肯定和$\frac{\partial \mathbf{u}}{\partial \mathbf{x}}$有关，注意到$\frac{\partial \mathbf{u}}{\partial \mathbf{x}} \in \mathbb{R}^{p \times n}$，于是$\mathbf{A}$只能转置以后添在后面，因此
$$
\frac{\partial \mathbf{Au}}{\partial \mathbf{x}}=
\frac{\partial \mathbf{u}}{\partial \mathbf{x}} \mathbf{A}^{\mathrm{T}}
 \in \mathbb{R}^{p \times m}
$$

### 向量$a \mathbf{u}$对向量$\mathbf{x}$求导：

同样对于$\frac{\partial a\mathbf{u}}{\partial \mathbf{x}}$，$a$是与$\mathbf{x}$相关的标量。

假如：
$$
a \in \mathbb{R}^{1 \times 1}
\text{,} \quad
\mathbf{u} \in \mathbb{R}^{m \times 1}
\text{,} \quad
\mathbf{x} \in \mathbb{R}^{n \times 1}
$$
并且能够推算出：
$$
a \mathbf{u} \in \mathbb{R}^{m \times 1}
\text{,} \quad
\frac{\partial a}{\partial \mathbf{x}} \in \mathbb{R}^{n \times 1}
\text{,} \quad
\frac{\partial \mathbf{u}}{\partial \mathbf{x}} \in \mathbb{R}^{n \times m}
\text{,} \quad
\frac{\partial a \mathbf{u}}{\partial \mathbf{x}} \in \mathbb{R}^{n \times m}
$$
根据乘积法则（非精确版本），前一个部分肯定是$a\frac{\partial \mathbf{u}}{\partial \mathbf{x}}$，后一部分为$\frac{\partial a}{\partial \mathbf{x}} \in \mathbb{R}^{n \times 1}$ 和$\mathbf{u}$的某种形式的积，分析维度发现只能是$\frac{\partial a}{\partial \mathbf{x}}\mathbf{u}^{\mathrm{T}}$ ，于是
$$
\frac{\partial a\mathbf{u}}{\partial \mathbf{x}}=
a\frac{\partial \mathbf{u}}{\partial\mathbf{x}}+
\frac{\partial a}{\partial \mathbf{x}}\mathbf{u}^{\mathrm{T}}
 \in \mathbb{R}^{n \times m}
$$
我们发现，虽然乘积法则的精准形式无法应用于矩阵求导中，然而这种非精确的乘积法则可以准确的告诉我们哪些项一定会出现在结果中，然后通过分析维度，我们就可以写出结果。

### 标量$\mathbf{x}^{\mathrm{T}} \mathbf{A} \mathbf{y}$对向量$\mathbf{x}$求导：

再看$\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{Ax}}{\partial \mathbf{x}}$，其中$\mathbf{A}$和$\mathbf{x}$无关，为了分析这个问题，我们考虑一个更一般的问题$\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{Ay}}{\partial \mathbf{x}}$。

假如：
$$
\mathbf{x} \in \mathbb{R}^{m \times 1}
\text{,} \quad
\mathbf{y} \in \mathbb{R}^{n \times 1}
\text{,} \quad
\mathbf{A} \in \mathbb{R}^{m \times n}
$$
并且能够推算出：$\color{red}{第二个式子如何解释？？“行向量对列向量求导”结果与“列向量对列向量求导”结果一样？？？}$
$$
\mathbf{x}^{\mathrm{T}}\mathbf{A} \in \mathbb{R}^{1 \times n}
\text{,} \quad
\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{A}}{\partial \mathbf{x}}=\mathbf{A} \in \mathbb{R}^{m \times n}
\text{,} \quad
\frac{\partial \mathbf{y}}{\partial \mathbf{x}} \in \mathbb{R}^{m \times n}
$$
我们利用非精确的乘积法则，可以将这个分成两部分：
$$
\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{Ax}}{\partial \mathbf{x}}=
\frac{\partial (\mathbf{x}^{\mathrm{T}}\mathbf{A})\mathbf{y}}{\partial \mathbf{x}}
$$
一部分是$\frac{\partial \mathbf{y}}{\partial \mathbf{x}} \in \mathbb{R}^{m \times n}$，另一部分是$\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{A}}{\partial \mathbf{x}}=\mathbf{A} \in \mathbb{R}^{m \times n}$，同样通过分析维度，我们可以得到：
$$
\frac{\partial (\mathbf{x}^{\mathrm{T}}\mathbf{A})\mathbf{y}}{\partial \mathbf{x}}=
\frac{\partial \mathbf{y}}{\partial \mathbf{x}}(\mathbf{x}^{\mathrm{T}}\mathbf{A})^{\mathrm{T}}+\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{A}}{\partial \mathbf{x}}\mathbf{y}=
\frac{\partial \mathbf{y}}{\partial \mathbf{x}}\mathbf{A}^{\mathrm{T}}\mathbf{x}+\mathbf{Ay}
$$
因此：$\color{red}{怎么不直接等于2\mathbf{Ax}？？？}$
$$
\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{Ax}}{\partial \mathbf{x}}=(\mathbf{A}^{\mathrm{T}}+\mathbf{A})\mathbf{x}
$$

### 标量$\mathbf{a}^{\mathrm{T}}\mathbf{xx}^{\mathrm{T}}\mathbf{b}$对向量$\mathbf{x}$求导：

最后看一个式子$\frac{\partial \mathbf{a}^{\mathrm{T}}\mathbf{xx}^{\mathrm{T}}\mathbf{b}}{\partial \mathbf{x}}$，假如：
$$
\mathbf{a} 
\text{,} \quad 
\mathbf{b} 
\text{,} \quad 
\mathbf{x} 
\in \mathbb{R}^{m \times 1}
$$
并且能够推算出：
$$
\mathbf{a}^{\mathrm{T}}\mathbf{x} 
\text{,} \quad 
\mathbf{x}^{\mathrm{T}}\mathbf{b} 
\text{,} \quad 
\mathbf{b}^{\mathrm{T}}\mathbf{x} 
\text{,} \quad 
\mathbf{a}^{\mathrm{T}}\mathbf{xx}^{\mathrm{T}}\mathbf{b} 
\in \mathbb{R}^{1 \times 1}
$$

$$
\frac{\partial \mathbf{a}^{\mathrm{T}}\mathbf{x}}{\partial \mathbf{x}}=
\mathbf{a}
\in \mathbb{R}^{m \times 1}
\text{,} \quad
\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{b}}{\partial \mathbf{x}}=
\mathbf{b}
\in \mathbb{R}^{m \times 1}
\text{,} \quad
\frac{\partial \mathbf{a}^{\mathrm{T}}\mathbf{xx}^{\mathrm{T}}\mathbf{b}}{\partial \mathbf{x}}
\in \mathbb{R}^{m \times 1}
$$

我们利用非精确的乘积法则，可以将这个分成两部分：
$$
\frac{\partial \mathbf{a}^{\mathrm{T}}\mathbf{xx}^{\mathrm{T}}\mathbf{b}}{\partial \mathbf{x}}=
\frac{\partial (\mathbf{a}^{\mathrm{T}}\mathbf{x})(\mathbf{x}^{\mathrm{T}}\mathbf{b})}{\partial \mathbf{x}}
$$
所以：
$$
\frac{\partial \mathbf{a}^{\mathrm{T}}\mathbf{xx}^{\mathrm{T}}\mathbf{b}}{\partial \mathbf{x}}=
\frac{\partial (\mathbf{a}^{\mathrm{T}}\mathbf{x})(\mathbf{x}^{\mathrm{T}}\mathbf{b})}{\partial \mathbf{x}}=
\frac{\partial \mathbf{a}^{\mathrm{T}}\mathbf{x}}{\partial \mathbf{x}}\mathbf{x}^{\mathrm{T}}\mathbf{b}+\frac{\partial \mathbf{x}^{\mathrm{T}}\mathbf{b}}{\partial \mathbf{x}}\mathbf{a}^{\mathrm{T}}\mathbf{x}=
\mathbf{a}\mathbf{x}^{\mathrm{T}}\mathbf{b}+\mathbf{ba}^{\mathrm{T}}\mathbf{x}=
(\mathbf{ab}^{\mathrm{T}}+\mathbf{ba}^{\mathrm{T}})\mathbf{x}
$$


## 4 标量对矩阵求导(微分形式)

接下来看五种类型中剩下的两类，在实际的问题中，主要是==矩阵的迹对矩阵的求导==问题。 正如我们在前面看到的，在矩阵的求导中，不存在精确的乘积法则，我们只是通过非精确的乘积法则分析出单项式中含有的项，再通过维度分析得到结果。但是，有一种情形下，乘积法则是精确成立的，我们现在就来看这一种情形——==迹的微分==。因为在微分形式下：

- 乘积法则成立
- 迹和微分可交换


好了，现在你应该已经忘记分子布局了吧，不过不要紧，所有之前的结果转置一下，就得到了分子布局下的结果。接下来请注意，**当我们谈论微分的时候，只有在分子布局下才是有意义的**。（Warning：微分只有分子布局，没有分母布局）$\color{red}{完全没懂？？？}$
首先我们指出
$$
\mathrm{d}\mathbf{Y}=\mathrm{tr}(\mathbf{A} \mathrm{d}\mathbf{X})
$$
等价于
$$
\frac{\partial \mathbf{Y}}{\partial \mathbf{X}}=\mathbf{A}
$$
注意这是分子布局下的，对应分母布局下应该为
$$
\frac{\partial\mathbf{Y}}{\partial\mathbf{X}}=\mathbf{A}^{\mbox{T}}
$$
为了方便记忆，防止混淆，我们干脆将
$$
\mathrm{d}\mathbf{Y}=\mathrm{tr}(\mathbf{A}\mathrm{d}\mathbf{X})
$$
和
$$
\frac{\partial\mathbf{Y}}{\partial\mathbf{X}}=\mathbf{A}^{\mbox{T}}
$$
直接等同起来。

于是所有的迹形式对矩阵的求导都先转化为微分形式，比如
$$
\mathrm{d}\mathrm{tr}(\mathbf{AX})=\mathrm{tr}(\mathrm{d}(\mathbf{AX}))=\mathrm{tr}(\mathbf{A}\mathrm{d}\mathbf{X})
$$
其实很简单，我们再看几个例子来加深理解：

先回忆一些非常有用的迹的性质：

- 矩阵的迹和转置矩阵的迹相同（转置性质）
- 矩阵乘积的迹和矩阵乘积轮换对称后的迹相同（循环排列）


考虑：
$$
\begin{aligned}
\mbox{d tr(}\mathbf{X}^{\mbox{T}}\mathbf{AX}) & = & \mbox{tr}(\mbox{d}(\mathbf{X}^{\mbox{T}}\mathbf{AX}))\\
 & = & \mbox{tr}(\mathbf{X}^{\mbox{T}}\mathbf{A}\mbox{d}\mathbf{X}+\mbox{d}(\mathbf{X}^{\mbox{T}}\mathbf{A})\mathbf{X})\\
 & = & \mbox{tr}(\mathbf{X}^{\mbox{T}}\mathbf{A}\mbox{d}\mathbf{X}+\mbox{d}(\mathbf{A}^{\mbox{T}}\mathbf{X}){}^{\mbox{T}}\mathbf{X})\\
 & = & \mbox{tr}(\mathbf{X}^{\mbox{T}}\mathbf{A}\mbox{d}\mathbf{X})+\mbox{tr}(\mbox{d}(\mathbf{A}^{\mbox{T}}\mathbf{X}){}^{\mbox{T}}\mathbf{X})\\
 & = & \mbox{tr}(\mathbf{X}^{\mbox{T}}\mathbf{A}\mbox{d}\mathbf{X})+\mbox{tr}(\mathbf{X}^{\mbox{T}}\mbox{d}(\mathbf{A}^{\mbox{T}}\mathbf{X}))\\
 & = & \mbox{tr}(\mathbf{X}^{\mbox{T}}\mathbf{A}\mbox{d}\mathbf{X})+\mbox{tr}(\mathbf{X}^{\mbox{T}}\mathbf{A}^{\mbox{T}}\mbox{d}\mathbf{X})\\
 & = & \mbox{tr}(\mathbf{X}^{\mbox{T}}\mathbf{A}\mbox{d}\mathbf{X}+\mathbf{X}^{\mbox{T}}\mathbf{A}^{\mbox{T}}\mbox{d}\mathbf{X})\\
 & = & \mbox{tr}((\mathbf{X}^{\mbox{T}}\mathbf{A}+\mathbf{X}^{\mbox{T}}\mathbf{A}^{\mbox{T}})\mbox{d}\mathbf{X})\end{aligned}
$$
所以：
$$
\frac{\partial\mathrm{tr}(\mathbf{X}^{\mathrm{T}}\mathbf{AX})}{\partial\mathbf{X}}=\text{(}\mathbf{X}^{\mbox{T}}\mathbf{A}+\mathbf{X}^{\mbox{T}}\mathbf{A}^{\mbox{T}})^{\mbox{T}}=(\mathbf{A}+\mathbf{A}^{\mbox{T}})\mathbf{X}
$$
这是一份简短的矩阵求导介绍，它的目的是告诉你如何更好的快速推导这些公式，避免查阅手册的麻烦。当然如果你觉得你完全是一个工程师，查阅手册感觉很方便，那么继续按照你的方式生活吧。如果你觉得很有用，那么请继续：**Have fun with math!**