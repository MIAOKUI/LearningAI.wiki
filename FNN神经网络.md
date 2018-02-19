### 1. 简单的理解FNN神经网络
上一篇提到线性回归和逻辑回归， 我们其实可以把逻辑理解为不含hiden layer的单层神经网络，而线性回归可以理解为单层神经网络，并且不包含激活函数。
 而包含隐藏层的FNN即为多次线性变换并通过激活函数进行非线性变换。激活函数在这里主要起到非线性变换的作用。 虽然每一层网络的进行的非线性变换相
 对简单，但是经过多次变换后产生的非线性决策曲面将变得非常复杂，从而可以胜任复杂的分类和回归问题。 
 
逻辑回归：

![logistic](images/logistic.png)

包含一个hiden layer的神经网络： 

![logistic](images/fnn_2layer.png)

如果W是多组权值形成的矩阵， 那么每一层网络将包含所谓多组神经元。 其实本质来说就是多次线性变换。而所谓的正向传播（Forward Propagation）
就是特征信息从左向右的传播过程。 其实就是一层一层的进行矩阵运算，其中产生的中间值可以使用数据结构记录下来，为反向传播过程的计算做准备。 

### 2. 反向传播（Back Propagation）
反向传播是对深度神经网络梯度求解的算法。本质来说就对在最终的损失函数上对里面隐藏参数求导。 

#### 2.1 对单层神经网络通过反向传播求梯度
![logistic](images/bp_logistic.png)
此时我们换了一种方式理解梯度求解， 从损失函数开始，对其内部的变量分级求导：

<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(a)=\frac{\partial{L(a,y)}}{\partial{a}}=\frac{\partial{(-ylog(a)-(1-y)log(1-a))}}{\partial{a}}=-\frac{y}{a}+\frac{1-y}{1-a}"/> 


<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(z)=d(a).\frac{\partial{a}}{\partial{z}}=\frac{\partial{(\frac{1}{1+e^{-z}}})}{\partial{(z)}}=(-\frac{y}{a}+\frac{1-y}{1-a}).a(1-a)=a-y"/>
 
 
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(w)=d(z).\frac{\partial{z}}{\partial{w}}=\frac{\partial{(W^Tx+b)}}{\partial{(z)}}=(a-y)*x"/>


<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(b)=d(z).\frac{\partial{z}}{\partial{w}}=\frac{\partial{(W^Tx+b)}}{\partial{(z)}}=(a-y)"/>

至此我们通过反向传播的方式获得了权值向量w和b的梯度。 


#### 2.2 对于含有一个隐藏层的神经网络求梯度
![logistic](images/bp_2layers.png)


<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(a[2])=-\frac{y}{a[2]}+\frac{1-y}{1-a[2]}"/> 
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(z[2])=y-a[2]"/>  
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(w[2])=d(z[2])g(a[1])^{'}"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(b[2])=d(z[2])"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(a[1])=W[1]d(z[2])"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(z[1])=W[1]d(z[2])*g[1](z[1])^{'}"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(W[1])=d(z[1])x^T"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(b[1])=d(z[1])"/>
<div/>

总体而言， BP算法求梯度，就是链式求导法则的应用。 但是值得注意的是，如果使用numpy矩阵运算库实现需要把每一步向前传播和向后传播
的中间结果记录下来以便方便运算。 

如果把三层网络拓展为n层， 每一层**l**的各项梯度为：
<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(a^{[l-1]})=W^{[l]}^Td(z^{[l]})"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(z^{[l]})=d(a^{[l]})*g(z^{[l]})^{'}"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(W^{[l]})=d(z[l])a^{[l-1]}^T"/>
<div/>

<div>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;d(b[l])=d(z[l])"/>
<div/>

最终通过梯度下降迭代直至收敛与线性回归和逻辑回归相同。



### 总结
1. 正向传播是信息从特征传向预测结果的过程。
2. 反向传播是损失从结果传向各个权值的过程， 具体表现为链式求导求各个梯度。 



