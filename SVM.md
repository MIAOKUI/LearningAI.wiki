## 1 线性可分情况

### 1.1 目标函数

&emsp;&emsp;有N个训练数据的正负样本，标记为<img src="https://latex.codecogs.com/svg.latex?\Large&space;\{X,Y\},y_i\in\{-1,1\},\hspace{0.2cm}x_i\in\Bbb{R^d}">，有一个超平面:

<img src="https://latex.codecogs.com/svg.latex?\Large&space;H:\omega^Tx+b=0">

可以正确无误的把这些样本按正负分割开来，同时还存在两个平行于<img src="https://latex.codecogs.com/svg.latex?\Large&space;H">的超平面<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_1">和<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_2">：
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_1:\omega^Tx+b=1">
<div/>
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_2:\omega^Tx+b=-1">
<div/>

使得离H最近的样本点刚好落在<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_1">和
<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_2">上，
<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_1">和<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_2">
上的样本点就是支持向量。那么其它的样本点都将落
于<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_1">和<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_2">之外，也就是满足如下约束：
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_1:\omega^Tx_i+b\geq1\quad{for}\quad{y_i=1}">
<div/>
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_2:\omega^Tx_i+b\leq-1\quad{for}\quad{y_i=1}">
<div/>

写成统一的式子就是：

<img src="https://latex.codecogs.com/svg.latex?\Large&space;y_i(\omega^Tx_i+b)-1{\geq}0">

由平行平面的距离公式可计算<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_1">和
<img src="https://latex.codecogs.com/svg.latex?\Large&space;H_2">之间的距离：

<img src="https://latex.codecogs.com/svg.latex?\Large&space;D_{H_1,H_2} = \frac {2} {||\omega||}">

目标问题即可转化为凸优化问题：
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\begin{cases}\qquad \arg \underset{\omega,b}{\max}{\frac {2} {||\omega||}} \\st. \quad y_i(\omega x_i + b) - 1 \geq 0\end{cases} (1)">
<div/>
为方便将该问题转化为拉格朗日条件极值问题，先将求max转化为求min问题，如下：
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\begin{cases}\qquad \arg \underset{\omega,b}{\min} {\frac {1} {2} ||\omega||^2} \\st. \quad y_i(\omega x_i + b) - 1 \geq 0\end{cases} (2)">
<div/>

其中<img src="https://latex.codecogs.com/svg.latex?\Large&space;\frac{1}{2}">和平方是因为后面需要求导，可以起到简化推导公式的作用。

### 1.2 拉格朗日方程

&emsp;&emsp;**拉格朗日方程的构造规则：** 给每一个约束方程乘以一个拉格朗日系数(也称拉格朗日乘子或对偶变量)，再用目标函数减去所有约束方程。

上述凸优化问题目标函数和约束条件可得如下拉格朗日方程：

<div>
<img src="https://latex.codecogs.com/svg.latex?\begin{aligned}L(\omega,b,\alpha_i) &= {\frac {1} {2} ||\omega||^2} - {\sum_{i=1}^n \alpha_i(y_i(\omega x_i + b) - 1)} \\&= {\frac {1} {2} ||\omega||^2} - {\sum_{i=1}^n \alpha_iy_i(\omega x_i + b)} + {\sum_{i=1}^n \alpha_i}\end{aligned} (3)">
<div/>

得如下严格的不等式约束的拉格朗日条件极值公式：

<div>
<img src="https://latex.codecogs.com/svg.latex?\underset{\omega, b}{\min} \underset{\alpha_i \geq 0}{ \max} L(\omega, b, \alpha_i)(4)">
<div/>

<font face="楷体">注：上面式子中的max可理解为对约束条件的保护</font>

### 1.3 对偶变换求解

&emsp;&emsp;（4）式是一个凸规划问题，其意义是先对<img src="https://latex.codecogs.com/svg.latex?\alpha">求偏导，
令其等于0消掉<img src="https://latex.codecogs.com/svg.latex?\alpha">，然后再对<img src="https://latex.codecogs.com/svg.latex?\omega">和
<img src="https://latex.codecogs.com/svg.latex?b">求
<img src="https://latex.codecogs.com/svg.latex?L(\omega, b, \alpha_i)">
的最小值。要直接求解（4）式是有难度的，通过消去拉格朗日系数来化简方程，对我们的问题无济于事。所幸这个问题可以通过拉格朗日对偶问题来解决，为此我们对（4）式做等价对偶变换：

<img src="https://latex.codecogs.com/svg.latex?\underset{\omega, b}{\min} \underset{\alpha_i \geq 0}{ \max} L(\omega, b, \alpha_i)=\underset{\alpha_i \geq 0}{ \max} \underset{\omega, b}{\min} L(\omega, b, \alpha_i)">

上式即为对偶变换，这样就把凸优化问题转化成了对偶问题：

<img src="https://latex.codecogs.com/svg.latex?\arg \underset{\alpha_i \geq 0}{ \max} \underset{\omega, b}{\min} L(\omega, b, \alpha_i) (5)">

&emsp;&emsp;其意义是：原凸优划问题可以转化为先对<img src="https://latex.codecogs.com/svg.latex?\omega">和<img src="https://latex.codecogs.com/svg.latex?b">求偏导，
令其等于0消掉<img src="https://latex.codecogs.com/svg.latex?\omega">和<img src="https://latex.codecogs.com/svg.latex?b">，
然后再对<img src="https://latex.codecogs.com/svg.latex?\alpha">求
<img src="https://latex.codecogs.com/svg.latex?L(\omega, b, \alpha_i)">的最大值。下面我们就来求解（5）式，
为此我们先计算<img src="https://latex.codecogs.com/svg.latex?\omega">和
<img src="https://latex.codecogs.com/svg.latex?b">的偏导数。由（3）式有：

<div>
<img src="https://latex.codecogs.com/svg.latex?\frac {\partial{L(\omega, b, \alpha_i)}}{\partial{\omega}} = \omega - \sum_{i=1}^n {\alpha_i y_i x_i} = 0 \Rightarrow \omega =  \sum_{i=1}^n {\alpha_i y_i x_i}(6)">
<div/>

<img src="https://latex.codecogs.com/svg.latex?\frac {\partial{L(\omega, b, \alpha_i)}}{\partial{b}} = -\sum_{i=1}^n{\alpha_i y_i} = 0 \Rightarrow \sum_{i=1}^n{\alpha_i y_i} = 0(7)">

将（6）（7）带入（3）式得：

<img src="https://latex.codecogs.com/svg.latex?\begin{aligned}\underset{\omega, b}{\min} {L(\omega,b,\alpha_i)} &= {\frac{1}{2}||\omega||^2} - \omega \sum_{i=1}^n {\alpha_i y_i x_i} - b\sum_{i=1}^n {\alpha_i y_i} + \sum_{i=1}^n {\alpha_i} &= {\frac{1}{2}||\omega||^2} - ||\omega||^2 + \sum_{i=1}^n {\alpha_i} &= \sum_{i=1}^n {\alpha_i} - {\frac{1}{2}||\omega||^2} &= \sum_{i=1}^n {\alpha_i} - {\frac{1}{2} \sum_{i=1}^n \sum_{j=1}^n {\alpha_i \alpha_j y_i y_j  \langle x_i, x_j \rangle}}\end{aligned} (8)">

所以有，

<img src="https://latex.codecogs.com/svg.latex?\arg \underset{\alpha_i \geq 0}{ \max} \underset{\omega, b}{\min} L(\omega, b, \alpha_i)=\begin{cases}\arg \underset{\alpha_i \geq 0}{\max}\{{\sum_{i=1}^n {\alpha_i} - {\frac{1}{2} \sum_{i=1}^n \sum_{j=1}^n {\alpha_i \alpha_j y_i y_j  \langle x_i, x_j \rangle}}}\} \\st. \quad \sum_{i=1}^n {\alpha_i y_j} = 0\end{cases} (9)">

（9）式得优化问题可以直接用数值求解的方式计算，可用SMO算法。

## 2 线性不可分情况

&emsp;&emsp;在线性不可分的情况下，支持向量机通过某种事先选择的非线性映射（核函数）将输入变量映射到一个高维空间中，在这个高维空间中构造最优分类超平面。

<img src="https://latex.codecogs.com/svg.latex?\arg \underset{\alpha_i \geq 0}{ \max} \underset{\omega, b}{\min} L(\omega, b, \alpha_i)=\begin{cases}\arg \underset{\alpha_i \geq 0}{\max}\{{\sum_{i=1}^n {\alpha_i} - {\frac{1}{2} \sum_{i=1}^n \sum_{j=1}^n {\alpha_i \alpha_j y_i y_j K(x_i, x_j)}}}\} \\st. \quad \sum_{i=1}^n {\alpha_i y_j} = 0\end{cases}(10)">

- 原始方法

  - （1）将特征数据非线性的映射到更高维的空间中。
  - （2）在此高维空间中用线性方法去解决问题

    问题：如果维度过高（维度爆炸），可能无法计算

- 核方法

    引入核函数也存在低维到高维的映射，但是避免了直接在高维空间中进行计算，而是在低维空间上进行计算，高维空间上呈现分类效果

## 3 SVM多分类问题

- <img src="https://latex.codecogs.com/svg.latex?K">分类问题上，可用SVM训练出<img src="https://latex.codecogs.com/svg.latex?K">个分类器，每个分类器将训练样本分成<img src="https://latex.codecogs.com/svg.latex?K_i">类和非<img src="https://latex.codecogs.com/svg.latex?K_i">类。此种方法会造成一个样本数据属于多个类别的情况，上左图阴影部分。

- 在<img src="https://latex.codecogs.com/svg.latex?K">分类的情况下，训练出<img src="https://latex.codecogs.com/svg.latex?\frac {K(K-1)}{2}">个分类器，即每两个类别训练出一个分类器，然后根据<img src="https://latex.codecogs.com/svg.latex?\frac {K(K-1)}{2}">个分类器的结果，采用投票方法给出预测结果。