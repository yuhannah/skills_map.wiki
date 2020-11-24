## k-means
从n个数据中（集合为X），选择k个中心，集合为C，最小化势函数（potential function）。
$\theta=\sum_{x \in \X}\min_{c \in C} || x-c||^2$ 
NP-hard问题。不提供任何近似保证。
算法步骤：
1. 任意选择k个初始中心点
2. 遍历所有点，将每个点划归到距离最近的中心点所在的集合中
3. 遍历每个类的集合，根据集合内的点计算新的中心点（质心）
4. 重复步骤2和3，直到没有变化

## k-means++
同时在速度和解决质量上提高。专注于初始化中心位置。
设D(x)表示从一个数据点到我们已经选择的最近中心的最短距离。
算法步骤：
1a. 从数据集X中随机一致选一个中心点c1
1b. 选一个新中心ci，通过概率选择x点
1c. 重复步骤1b，直到选择k个中心
2-4. 继续标准k-means算法

## refs
[1](BATS-Means.pdf) K-MEANS++:THE ADVANTAGES OF CAREFUL SEEDING 
[2](2006-13.pdf) K-MEANS++:THE ADVANTAGES OF CAREFUL SEEDING 