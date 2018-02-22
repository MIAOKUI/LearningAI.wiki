### 1. 梯度下降法
梯度下降法选择的梯度方向为一阶偏导数的方向。这方向是局部下降最快的方法。 具体数学形式如下：

Repeat until convergence {

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta_j:=\theta_j+\alpha\frac{\partial{J(\theta,b)}}{\partial{\theta_j}}"/> ( for every j )
<div/>
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;b:=b+\alpha\frac{\partial{J(\theta,b)}}{\partial{b}}"/> 
<div/>

}


### 2. 牛顿法
牛顿法与最速梯度下降法在搜索下降方向的方式上有所区别。 梯度下降法每次只是从当前位置选一个上升速度最大的方向走一步。 而牛顿法在选择方向时，
不仅仅开率上升速度是否足够大， 还会考虑走了一步以后，升升速度是否会更大。 具体表现形式就是考虑二阶偏导数。 

下图中红色的是牛顿法的迭代路径，绿色的是梯度下降法的迭代路径:

![](images/newton_1.png)

以图形的方式解释牛顿法：
![](images/newton_3.png)
假设代价函数为<img src="https://latex.codecogs.com/svg.latex?\Large&space;l(\theta)"/>, 为了求小值点， 我们需要
<img src="https://latex.codecogs.com/svg.latex?\Large&space;l^{'}(\theta)=f(x)=0"/>所对应的点。画成上图中的曲线， 为了最快到达0点，
可以通过使用代价函数的二阶导数求出最合适的变化方向。 写成数学形式如下：

<img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta:=\theta - \frac{l^{'}(\theta)}{l^{''}(\theta)}"/>

由于如果权值是高维， 二节导数将会变成一个矩阵，所谓海森矩阵：
![](images/hasen_matrix.png)
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta:=\theta - H^{-1}\bigtriangledown_{\theta}(\theta)"/>
<div/>
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;H^{-1}=\frac{\partial^{2}{\theta}}{\partial{\theta_i}\partial{\theta_j}}"/>
<div/>

牛顿法由于使用的全局最优的方向，因此梯度下降速度较快，但是缺点在于需要存储和计算海森矩阵， 如果用在深度神经网络上面开销巨大。 

### 3. BFGS/L-BFGS
由于牛顿法的海森矩阵计算开销和存储开销巨大。 这就产生了BFGS/L-BFGS两个方法。 基本思想就是使用近似的二阶导数来代替真正的二阶导数。 使用近似
海森矩阵代替。 





