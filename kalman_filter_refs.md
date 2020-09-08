# Kalman filter资料

- Kalman filter - wikipedia <!--文档-->

  > https://en.wikipedia.org/wiki/Kalman_filter

- The Extended Kalman Filter: An Interactive Tutorial for Non-Experts <!--交互动画--><!--matlab代码和C++代码--><!--文档-->

  > https://home.wlu.edu/~levys/kalman_tutorial/

- Tutorial: The Kalman Filter - MIT <!--MIT课程tutorial--><!--文档-->

  > http://web.mit.edu/kirtley/kirtley/binlustuff/literature/control/Kalman%20filter.pdf

- Kalman Filter For Dummies <!--博客-->

  > http://bilgin.esme.org/BitsAndBytes/KalmanFilterforDummies

- How a Kalman filter works, in pictures - Bzarg <!--很漂亮的图示-->

  > http://www.bzarg.com/p/how-a-kalman-filter-works-in-pictures/

- An Introduction to the Kalman Filter <!--文档-->

  > https://www.cs.unc.edu/~welch/media/pdf/kalman_intro.pdf

- Understanding the Basis of the Kalman Filter Via a Simple and Intuitive Derivation <!--文档-->

  > https://courses.engr.illinois.edu/ece420/sp2017/UnderstandingKalmanFilter.pdf

- Kalman Filter Derivation <!--推导--><!--文档-->

  > https://www.aticourses.com/kalman_filter.pdf

- Introduction to Mobile Robotics Bayes Filter – Kalman Filter <!--文档-->

- Interactive course on EKF and Slam <!--该课程授课教师为MATLAB SLAM TOOLBOX的作者--><!--稀疏矩阵，反向深度，反向模型--><!--Matlab代码以及对应视频-->

  > http://www.iri.upc.edu/people/jsola/JoanSola/eng/course.html

  - Simulataneous localization and mapping with the extended Kalman filter <!--EKF slam及Matlab代码实现--><!--文档-->

- On the performance of Kalman filtering with intermittent observations: a geometric approach with fractals <!--文档-->

  > https://censi.science/research/estimation/kf-fractals/

- Kalman filter推导 - 白巧克力亦唯心 <!--中文推导-->

  > https://blog.csdn.net/heyijia0327/article/details/17487467

- 理解Kalman滤波的使用 <!--调整噪声协方差矩阵-->

  > http://www.cnblogs.com/jcchen1987/p/4371439.html#commentform

- Kalman filter噪声协方差矩阵参数讨论

  > http://muchong.com/html/201212/5295017.html

  - 由于kalman滤波器的前提条件是系统误差和测量噪声服从均值为零的高斯分布，且各噪声分量相互独立，所以噪声协方差矩阵都为对角阵。对角值为各噪声分量的方差。滤波结果不理想，可以看看是否系统模型不适合或者噪声均值不为零。
  - 两个对角阵，如果啥信息都没有，就自己试，大概合理的区间里找一个效果好的值
  - 记录量测数据，分析下均值和方差，大体可以提供给量测误差方差阵；系统模型建立，考虑所有系统误差项，考虑各种误差影响大小，平方求和，大致得到系统噪声方差。

- 123

# IMU相关的Kalman filter资料

有关使用Kalman filter对IMU的加速度计、陀螺仪、磁力计进行融合的相关资料。

- A practical approach to Kalman filter and how to implement it <!--卡尔曼滤波器实现6轴姿态估计-->

  > http://blog.tkjelectronics.dk/2012/09/a-practical-approach-to-kalman-filter-and-how-to-implement-it/

  - Kalman filter in IMU <!--代码-->

    > https://github.com/TKJElectronics/KalmanFilter

- Kalman filter vs Complementary filter <!--对比KF和互补滤波器-->

  > https://robottini.altervista.org/kalman-filter-vs-complementary-filter

- 123



