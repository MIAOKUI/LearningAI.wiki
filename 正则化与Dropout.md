### 1. 高偏差(high bias)与高方差(high variance)
在说正则化理论之前， 先说一说模型训练过程中可能遇到的问题。 也就是所谓的高偏差(high bias)问题和高方差(high variance)问题。对应的就是
欠拟合(under fitting)和过拟合（over fitting）。

#### 1.2 机器学习项目的数据分割
拿到数据集后通常会对数据集分割成, train/dev/test三部分或者train/test两部分。 

train主要对模型进行训练。
test/dev主要是使用陌生样本对模型进行测试。 具体如何分割更加科学， 会在后面单独写一篇文章来总结一些套路。 

#### 1.1 高偏差和高方差直观理解
![high bias variance](images/high_bias_high_varance.png)

第一张图为高偏差欠拟合。 表现出来的特征就是训练集预测准确率低，测试值通常也会比较低。

第二张图模型训练良好。 既保证模型有一定的解释力，又不会过拟合。 

第三张图为高方差过拟合。 模型对训练集解释度过好， 但是对于陌生样本很可能普遍性较差。 表现出来就是训练集准确率高，测试集结果较差。 

### 2. 正则化惩罚项（Regularization）
#### 2.1 L2正则化
数学形式如下：
逻辑回归中表现为
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;J(w,b)=\frac{1}{m}\sum_{i=1}^{m}L(y^{(i)},\hat{y}^{(i)})+\frac{\lambda}{2m}||w||^{2}_2"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;||w||^{2}_2=\sum_{j=1}^{n_x}w^2_j=w^Tw"/>
<div/>
神经网络中表现为：
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;J(w,b)=\frac{1}{m}\sum_{l=1}^{L}L(y^{(i)},\hat{y}^{(i)})+\frac{\lambda}{2m}||w^{[l]}||^{2}_F"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;||w||^{2}_2=\sum_{i=1}^{n^{[l-1]}}\sum_{j=1}^{n^{[l]}}w^2_{ij}"/>
<div/>

可以这么理解， 通过调整lambda的值可以间接调整权值w的取值。 如果lambda很大，就可以使得w取值很小，也就削弱掉w对模型的影响。是的模型结果变得
简单。 如果lambda很小时， 权值w会变大，使得w对模型控制变强。 

图形方面的解释如下：

![L1](images/L2.png)

L2范数可以理解为为损失函数增加了一个以坐标轴为心得椭圆形约束条件，使得损失函数必须同时满足约束时候约束条件和损失函数加起来最小的时候才能收敛。

经过L2正则化的线性回归成为Ridge回归


#### 2.2 L1正则化
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;J(w,b)=\frac{1}{m}\sum_{i=1}^{m}L(y^{(i)},\hat{y}^{(i)})+\frac{\lambda}{2m}||w||_1"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;||w||^{2}_2=\sum_{j=1}^{n_x}|w_j|"/>
<div/>
神经网络中表现为：
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;J(w,b)=\frac{1}{m}\sum_{l=1}^{L}L(y^{(i)},\hat{y}^{(i)})+\frac{\lambda}{2m}||w^{[l]}||_1"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;||w||^{2}_2=\sum_{i=1}^{n^{[l-1]}}\sum_{j=1}^{n^{[l]}}|w_{ij}|"/>
<div/>

L1正则化与L2正则化区别是可以有更大的概率使得w权值变为0， 也就是所谓使得权值变得稀疏（sparse）。 这个通过两张图来解释。 

![L1](images/L1_L2.png)

可以比较清楚地看到， L1的约束区域是一个菱形， 增大了在坐标轴上与损失函数相交取得共有最小值的可能，而L2约束是个椭圆， 相对取0概率就没那么大
因此L1可以用来对权值进行压缩。 

经过L1正则化修饰的线性回归成为lasso回归

### 2 Dropout 调节
Dropout是针对深度神经网络，随机削弱一些权值的的方式。 简单理解就是训练过程中让某些层网络的某些神经元的权值失效。 具体操作就是随机使得一部分
神经元前一层激活函数输出的结果对应位置与0相乘，使得这一部分前一层的输出结果为0，当再次与这一层相应的权值相乘时自然结果还是0，这一个神经元
便失效。 使用一个系数(keep prob)控制多大比例神经元失效，归零后的输出结果为了与没归零之前的结果大体上均值一致，需要把其他未归零的部分除以调整系数。

![L1](images/Dropout.png)

Dropout使得训练过程不能依赖特定的特征，而是把权重分摊到不同特征上去。 与正则化惩罚项不同的是， 正则化惩罚项是对所有权重都进行削弱，而dropout
是随机削弱权重。
