# 矩阵论

## 转置

$(AB)^T=B^TA^T$

## 共轭

实部不变，虚部取负：

$(A)_{ij}=\overline{A_{ij}}$

## 共轭转置

$(A^*)_{ij}=\overline{A_{ji}}$或者$A^*=(\overline{A})^T=\overline{A^T}$

## 行列式

一个 n×n 矩阵的行列式等于其任意行（或列）的元素与对应的代数余子式乘积之和，即：

$det(A)=a_{i1}A_{i1}+ \cdots +a_{in}A_{in}=\sum^n_{j=1}a_{ij}(-1)^{i+j}det(A_{ij})$

## 特征值与特征向量

n×n 的方块矩阵 A 的一个特征值和对应特征向量是满足：$Av=\lambda v$的标量以及非零向量。其中 v 为特征向量，$\lambda$为特征值。

A 的所有特征值的全体，叫做 A 的谱，记为$\lambda(A)$。矩阵的特征值和特征向量可以揭示线性变换的深层特性。

## 迹

nxn 矩阵 A 的对角元素之和称为矩阵 A 的迹(trace)，记作$tr(A)$，即：

$tr(A)=a_{1,1}+a_{2,2}+\cdots+a_{n,n}=\sum^n_{i=1}a_{i,i}$

## 正定性

n×n 的实对称矩阵**A**如果满足对所有非零向量$x\in R^n$ ，对应的二次型$Q(x)=x^TAx$ 。若$Q>0$ ，就称**A**为正定矩阵。若$Q<0$， 则**A**是一个负定矩阵，若$Q\geq 0$ ，则**A**为半正定矩阵，若**A**既非半正定，也非半负定，则**A**为不定矩阵 。对称矩阵的正定性与其特征值密切相关。矩阵是正定的当且仅当其特征值都是正数 。

## 分解

### 三角分解

设$A\in C^{nxn}_n$ ,则A可以唯一地分解为***A***=***U******1******R ,***其中***U1***是酉矩阵***，R***是正线上三角复矩阵***，***或***A***可以唯一地分解为其中***L***是正线上三角复矩阵***，***是酉矩阵$A=LU_2$

### 谱分解

谱分解（Spectral decomposition）是将矩阵分解为由其特征值和特征向量表示的矩阵之积的方法。需要注意只有对可对角化矩阵才可以施以特征分解。

### 奇异值分解

假设*M*是一个*m×n*阶矩阵，其中的元素全部属于[域](https://baike.baidu.com/item/域)*K*，也就是[实数](https://baike.baidu.com/item/实数)域或[复数](https://baike.baidu.com/item/复数)域。如此则存在一个分解使得

![img](https://bkimg.cdn.bcebos.com/formula/9dbe21bed59d66137bb8dc4380c48324.svg)

其中*U*是*m×m*阶[酉矩阵](https://baike.baidu.com/item/酉矩阵)；Σ是*m×n*阶[实数](https://baike.baidu.com/item/实数)[对角矩阵](https://baike.baidu.com/item/对角矩阵)；而*V**，即*V*的[共轭转置](https://baike.baidu.com/item/共轭转置)，是*n×n*阶酉矩阵。这样的分解就称作*M*的奇异值分解 [17] 。Σ对角线上的元素Σ*i*,*i*即为*M*的[奇异值](https://baike.baidu.com/item/奇异值)。常见的做法是将奇异值由大而小排列。如此Σ便能由*M*唯一确定了。

### 满秩分解

设

![img](https://bkimg.cdn.bcebos.com/formula/a57402447feb1a4206bbabe0bc591f2e.svg)

 ，若存在矩阵

![img](https://bkimg.cdn.bcebos.com/formula/d24f180a53248ca9162a9b60be024cf6.svg)

 及

![img](https://bkimg.cdn.bcebos.com/formula/5e99a58aeeaf062490e793c38d2247d5.svg)

 **，**使得***A\***=***FG\*****，**则称其为的***A\***一个满秩分解 [18] 。

### LUP分解

***LUP***分解的思想就是找出三个*n×n*矩阵***L\****,**U**,**P***，满足

![img](https://bkimg.cdn.bcebos.com/formula/8109a044453195c810942c107a17f533.svg)

 . 其中L是一个单位下三角矩阵，U是一个单位上三角矩阵，P是一个置换矩阵。 而满足分解条件的矩阵***L***,***U\***,***P***称为矩阵A的一个***LUP***分解 [19] 。

## 矩阵类别

### 对称矩阵

在[线性代数](https://baike.baidu.com/item/线性代数)中，对称矩阵是一个方形矩阵，其转置矩阵和自身相等 [8] 。即

![img](https://bkimg.cdn.bcebos.com/formula/7ed26b64a55aeaf576192ad84e3ddeb2.svg)

 .例如：

![img](https://bkimg.cdn.bcebos.com/formula/8b80c9a1e157c1f99a573fc2b9ae56b5.svg)

 .

### Hermitian矩阵

一个正方的复值矩阵

![img](https://bkimg.cdn.bcebos.com/formula/97b7035ff1fc25ca4b08ee8f279e437c.svg)

 称为Hermitian矩阵，若***A***=***AH***即其元素

![img](https://bkimg.cdn.bcebos.com/formula/51daa6d0919ab305082d4fe480de24fa.svg)

 ,换言之Hermitian矩阵是一种复共轭对称矩阵 [1] 。

对一个实值矩阵，Hermitian矩阵与对称矩阵等价。

### 正交矩阵

一个实的正方矩阵

![img](https://bkimg.cdn.bcebos.com/formula/90d1196842cf22278880b0cf0c18274c.svg)

 称为正交矩阵，若

![img](https://bkimg.cdn.bcebos.com/formula/9f8692e7f9dc8cd117168b9c451f860b.svg)

 .

### 酉矩阵

一个复值正方矩阵

![img](https://bkimg.cdn.bcebos.com/formula/6bab97445b7efee201c1c52191a3f832.svg)

 称为酉矩阵，若

![img](https://bkimg.cdn.bcebos.com/formula/69ae4547d2fd55279af2944e51732324.svg)

 .

### 带型矩阵

矩阵

![img](https://bkimg.cdn.bcebos.com/formula/97b7035ff1fc25ca4b08ee8f279e437c.svg)

 ，若矩阵满足条件aij=0,|i-j|>k，则矩阵***A***可以称为带型矩阵(banded matrix) [20] 。

### 三角矩阵

在[线性代数](https://baike.baidu.com/item/线性代数)中，三角矩阵是方形矩阵的一种，因其非零系数的排列呈三角形状而得名。三角矩阵分上三角矩阵和下三角矩阵两种。若

![img](https://bkimg.cdn.bcebos.com/formula/fbfd8d29e046ad852a075b923a79ab08.svg)

 ,则

![img](https://bkimg.cdn.bcebos.com/formula/6ea4d19d64e1f6f9da9bdcd0cf586273.svg)

 的矩阵称为上三角矩阵 [8] ，若

![img](https://bkimg.cdn.bcebos.com/formula/2d7a73a23f7a5075d2fd72e8d56d6099.svg)

 ,则

![img](https://bkimg.cdn.bcebos.com/formula/6ea4d19d64e1f6f9da9bdcd0cf586273.svg)

 的矩阵称为下三角矩阵 [8] 。三角矩阵可以看做是一般方阵的一种简化情形。

### 相似矩阵

在[线性代数](https://baike.baidu.com/item/线性代数)中，相似矩阵是指存在相似关系的[矩阵](https://baike.baidu.com/item/矩阵)。相似关系是两个矩阵之间的一种[等价关系](https://baike.baidu.com/item/等价关系)。两个*n*×*n*[矩阵](https://baike.baidu.com/item/矩阵)*A*与*B*为相似矩阵[当且仅当](https://baike.baidu.com/item/当且仅当)存在一个*n*×*n*的[可逆矩阵](https://baike.baidu.com/item/可逆矩阵)*P*，使得：

![img](https://bkimg.cdn.bcebos.com/formula/df2fb8938d71f9ff1db865816c648858.svg)

 或

![img](https://bkimg.cdn.bcebos.com/formula/94afc5861d725e9db09fbd4d85279a44.svg)

 。

### 相合矩阵

令

![img](https://bkimg.cdn.bcebos.com/formula/8c1cc3295beb1c2fc19b47e2b074b8ef.svg)

 ,并且***C***非奇异，则矩阵

![img](https://bkimg.cdn.bcebos.com/formula/b610967d11000a95357163ee65aafc72.svg)

 称为***A\***的相合矩阵。其中线性变换

![img](https://bkimg.cdn.bcebos.com/formula/dd19d4d743da9a00a6622dd68fcbbbcd.svg)

 称为相合变换 [1] 。

### Vandermonde矩阵

Vandermonde矩阵（范德蒙矩阵）的命名来自Alexandre-Théophile Vandermonde的名字，范德蒙矩阵是一个各列呈现出[几何级数](https://baike.baidu.com/item/几何级数)关系的[矩阵](https://baike.baidu.com/item/矩阵) [1] 。

例如：

![img](https://bkimg.cdn.bcebos.com/formula/2f497c2c3b091e7bd025b44fe096259e.svg)

或以第*i*行第*j*列的关系写作：

![img](https://bkimg.cdn.bcebos.com/formula/7cde36ec6560539c43516e74818930ff.svg)

### Hadamard矩阵

Hadamard矩阵（阿达马矩阵）是一个[方阵](https://baike.baidu.com/item/方阵)，每个元素都是 +1 或 −1，每行都是互相正交的 [17] 。

*n*阶的阿达马矩阵*H*满足：

![img](https://bkimg.cdn.bcebos.com/formula/d19c1ac4ed12992769b9d7c35c90cde3.svg)

 。这里*In*是*n*×*n*的[单位矩阵](https://baike.baidu.com/item/单位矩阵)。

### 对角矩阵

对于*m×m*的矩阵，当

![img](https://bkimg.cdn.bcebos.com/formula/88fad0bc140c02b9094d7f9967956d1b.svg)

 时，有

![img](https://bkimg.cdn.bcebos.com/formula/d37b0b6a2be776e490f198f66a8a9c0b.svg)

 ，此时所有非对角线上的元素均为0 [8] ，此时的矩阵称为对角矩阵。

### 分块矩阵

一个分块矩阵是将矩阵分割出较小的矩阵，这些较小的矩阵就称为子块 [21] 。例如：

![img](https://bkimg.cdn.bcebos.com/formula/4680e7f28375026c1bb15af06dc8a828.svg)

该矩阵可以分为四个*2×2*的矩阵：

![img](https://bkimg.cdn.bcebos.com/formula/0ba89504a70103b72c1286ae612b8ede.svg)

分块后的矩阵可以写为如下形式：

![img](https://bkimg.cdn.bcebos.com/formula/10b5a359ae9d42328505805adf3804c7.svg)

### Jacobian矩阵

Jacobian矩阵是函数的一阶[偏导数](https://baike.baidu.com/item/偏导数)以一定方式排列成的矩阵。

可表示为如下形式：

![img](https://bkimg.cdn.bcebos.com/formula/7335fba6dee907df68ed658d3dd9ddfa.svg)

### 旋转矩阵（Rotation matrix）

旋转矩阵（Rotation matrix）是在乘以一个向量的时候有改变向量的方向但不改变大小的效果的矩阵。旋转矩阵不包括反演，它可以把右手坐标系改变成左手坐标系或反之。所有旋转加上反演形成了正交矩阵的集合。

旋转矩阵是世界上著名的彩票专家、澳大利亚数学家底特罗夫研究的，它可以帮助您锁定喜爱的号码，提高中奖的机会。首先您要先选一些号码，然后，运用某一种旋转矩阵，将你挑选的数字填入相应位置。如果您选择的数字中有一些与开奖号码一样，您将一定会中一定奖级的奖。当然运用这种旋转矩阵，可以最小的成本获得最大的收益，且远远小于复式投注的成本。

旋转矩阵的原理在数学上涉及到的是一种组合设计：覆盖设计。而覆盖设计，填装设计，斯坦纳系，t-设计都是离散数学中的组合优化问题。它们解决的是如何组合集合中的元素以达到某种特定的要求。

## 范数

矩阵的范数主要包括三种主要类型：诱导范数，元素形式范数和Schatten范数 [13] 。

若映射

![img](https://bkimg.cdn.bcebos.com/formula/034644a1423c51c9e53161f948d4cdae.svg)

 满足以下要求：

![img](https://bkimg.cdn.bcebos.com/formula/ef2ba76655ad93207049189f4de63c9d.svg)

则称该映射为

![img](https://bkimg.cdn.bcebos.com/formula/91aa70f87f4e1330cd449f5e2f179788.svg)

 上的矩阵范数。

### 诱导范数

诱导范数又称

![img](https://bkimg.cdn.bcebos.com/formula/f72c08716ae9e17eea2d2fae19a40678.svg)

 矩阵空间上的[算子范数](https://baike.baidu.com/item/算子范数)(operator norm)，定义为： [22] 

![img](https://bkimg.cdn.bcebos.com/formula/16eb4892bd4c063f11c6067aab4797ee.svg)

常用的诱导范数为p-范数：

![img](https://bkimg.cdn.bcebos.com/formula/452fcec302f45431d79260881416ba4f.svg)

p范数也称为明克夫斯基 p范数或者

![img](https://bkimg.cdn.bcebos.com/formula/d7b96ace65bcba926278e7117b5a59dc.svg)

 范数。特别的，当

![img](https://bkimg.cdn.bcebos.com/formula/645db524aa712724bed8956475a9f27e.svg)

 时，对应的诱导范数分别为 [23] 

![img](https://bkimg.cdn.bcebos.com/formula/0a8c55ac330fb5f276bdccb8336e5a47.svg)

### 元素形式范数

将

![img](https://bkimg.cdn.bcebos.com/formula/f72c08716ae9e17eea2d2fae19a40678.svg)

 矩阵按照列的形式，排成一个

![img](https://bkimg.cdn.bcebos.com/formula/7511564a7cef7bb6a9358327c2466c6a.svg)

 的向量，然后采用向量范数的定义，即得到矩阵的元素形式范数 [24] ，表式如下：

![img](https://bkimg.cdn.bcebos.com/formula/404516385a1b4993712794b3ce9fb33a.svg)

### Schatten范数

Schatten范数是用矩阵的[奇异值](https://baike.baidu.com/item/奇异值)定义的范数，定义为：

![img](https://bkimg.cdn.bcebos.com/formula/17143876d757a0376c5aa9e0bc3db802.svg)

其中

![img](https://bkimg.cdn.bcebos.com/formula/29ecac7d98ef7b8b7d4399a961ff7b42.svg)

 为对应矩阵的奇异值 [25] 。