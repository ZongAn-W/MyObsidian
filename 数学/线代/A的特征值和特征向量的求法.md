## A的特征值和特征向量的求法
如果$\boldsymbol A_{n\times n}$是一个具体矩阵,可通过特征方程法来计算其特征值和特征向量.
**Step1.** 求解方程$|\boldsymbol A-\lambda\boldsymbol E|=0$,其复数范围内的$n$个根$\lambda_1,\lambda_2,\cdots,\lambda_n$即为$\boldsymbol A$的$n$个特征值,其中
$$
|\boldsymbol A-\lambda\boldsymbol E|=\begin{vmatrix}a_{11}-\lambda&a_{12}&\cdots&a_{1n}\\a_{21}&a_{22}-\lambda&\cdots&a_{2n}\\\vdots&\vdots&&\vdots\\a_{n1}&a_{n2}&\cdots&a_{nn}-\lambda\end{vmatrix}
$$
是关于$\lambda$的$n$次多项式,称为方阵$\boldsymbol A$的特征多项式,方程$|\boldsymbol A-\lambda\boldsymbol E|=0$是关于$\lambda$的$n$次方程称为方阵$\boldsymbol A$的特征方程.
**Step2.** 对于每个特征值$\lambda_i$,齐次方程组$(\boldsymbol A-\lambda_i\boldsymbol E)\boldsymbol x=\boldsymbol 0$的全体非零解即为$\lambda_i$的全部特征向量.一般先求出$(\boldsymbol A-\lambda_i\boldsymbol E)\boldsymbol x=\boldsymbol 0$的基础解系$\boldsymbol\alpha_1,\boldsymbol\alpha_2,\cdots,\boldsymbol\alpha_{n-r}$,即$\boldsymbol A$的属于$\lambda_i$的全部线性无关的特征向量,其中$r$为矩阵$\boldsymbol A-\lambda_i\boldsymbol E$的秩,则$k_1\boldsymbol\alpha_1+k_2\boldsymbol\alpha_2+\cdots+k_{n-r}\boldsymbol\alpha_{n-r}$就是$\boldsymbol A$的属于$\lambda_i$的全部特征向量,其中$k_1,k_2,\cdots,k_{n-r}$是不全为零的任意常数.

> [!note] 注
> 对于每个特征值$\lambda$,都有无穷多特征向量.如果$\boldsymbol\alpha_1,\boldsymbol\alpha_2$都是属于$\lambda$的特征向量,那么$k\boldsymbol\alpha_1$及$k_1\boldsymbol\alpha_1+k_2\boldsymbol\alpha_2$(不为$\boldsymbol 0$向量)仍然是属于$\lambda$的特征向量.
