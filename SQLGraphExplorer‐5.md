# 问题

## 问题的形式化表示

1. **输入**：
    - 目标表中的<u>某行(tuple)</u>（不妨称之为**t**）
    - 表示<u>关系表达式(Relational Expression)</u>的sql语句（不妨称之为**E**）
2. **输出**：
    - 可以找到**t**的逆像的“逆关系表达式”（不妨称之为**InvE(t,E)**）
    - “逆关系表达式”( **InvE(t,E)** )的“执行结果”是：t的逆像集**Inv(t,E)**=$\{t_1,t_2,...,t_n\}$

## 最基本的数学知识(~~特别简单，用来解释上面~~)

### 逆像(not goal[x])

![](images/inverse-image-definition.png)

<img src="images/Picture-of-%20f.jpg" style="zoom:80%;" />

![image-20231125195914676](images/example1-34.png)

### 逆函数(goal[√])

![](images/inverse-function.jpg)

<img src="images/Picture-of-g.png" style="zoom:80%;" />





# 论文

**链接**：[Translating View Updates Using Inversion of Relational Algebra](https://www.researchgate.net/publication/2322329_Translating_View_Updates_Using_Inversion_of_Relational_Algebra)

## 定义 1

全集 U 中的元素名为属性, U 的每个属性 A 和一个域 $dom_A$ 相关联,也和一个变量集合 $var_A$ 相关联.

$$
dom_A=\{v_A,v'_A,v^1_A...\}
$$

$$
var_A=\{x_A,x'_A,x^1_A,...\}
$$

$$
\sum_A = dom_A\cup var_A
$$

$$
dom=\bigcup_{A\in U}dom_A
$$

$$
var=\bigcup_{A\in U}var_A
$$

$$
\sum=dom \cup var
$$

## 定义 2

在模式 X 之上的元组 t 是一个从 X 到 $\bigcup_{A\in X}\sum_A$ 的应用,形式化表示如下:

$$
\forall A\in X,t(A)\in\sum_A   \\
t(A) \leftrightarrow t.A   \\
X \leftrightarrow sch(t)   \\
\epsilon : 空元组
$$

## 定义 3

- 一个定义在全集 U 上的数据库 $D$ 是一系列关系符号的集合 — $\{R_1,R_2,...,R_n\}$ .每个$R_i$ 和一个关系模式 $\mathcal{R}_i$ 相关联.
- $D$ 的一个实例就是一系列关系实例的集合 — $\{r_1,r_2,...,r_n\}$ ,其中每个 $r_i$ 都是 $R_i$ 的一个实例.
- 一个关系表达式 $E$ 可以根据一系列关系符号( $R_1,R_2,...,R_n$ )来定义 : $E(R_1,...,R_n)$ .该关系表达式的结果则可根据一系列关系实例($r_1,r_2,...,r_n$)来定义 : $\varepsilon(r_1,r_2,...,r_n)$

定义 4

- **k-元组** : $(t_1,t_2,...,t_n), t_i$ 是一个元组.
- 一个 k-元组是一阶的,如果它只包含一个非空元组 : ($\epsilon,...,\epsilon,t,\epsilon,...,\epsilon$)

## 定义 5

- 一个基本限制是一个布尔表达式:
- $$
  c = \top(true)/-(false)/x\theta y   \\
  \theta \in \{<,\le,>,\ge,=\}   \\
  x,y \in \sum
  $$
- 一个限制是一个复杂布尔表达式 :
- $$
  C=c_1\wedge c_2\wedge ...\wedge c_n   \\
    c_i是一个基本限制
  $$

## 定义 6

一个限制 k-元组(c-k-元组)可表示为:

$$
P=[N,C]   \\
N是一个k元组, C是N上的一个限制
$$

## 定义 7

逆像集合的定义如下:

$$
E(R_1,R_2,...,R_n)是一个关系表达式   \\
t是在sch(E)上的一个元组   \\
t的逆像集Inv(t,E)=\{t_1,t_2,...,t_n\}满足下面两式   \\
\varepsilon(\{t_1\},\{t_2\},...,\{t_n\})=\{t\}   \\
如果t_i\ne \epsilon,则\varepsilon(\{t_1\},...,\{t_{i-1}\},\{\},\{t_{i+1}\},...,\{t_n\})\ne\{t\}
$$

## 定义 8

- 四种操作符(**projection**, **extension**, **append**, **completion**)

> 操作数是 c-k 元组

$$
P=[(t), C] 是一个一阶c-k元组，其中t在\mathcal{R}上定义   \\
\mathcal{R}是一个关系模式
$$

$$
proj(P,\mathcal{R'})=[(t,\mathcal{R'}),C]   \\
关系模式\mathcal{R'}满足\mathcal{R'}\subseteq \mathcal{R}
$$

$$
ext(P,\mathcal{R'})=[(N\overline{N}),C]   \\
关系模式R'满足R\subseteq \mathcal{R'}   \\
N=(t),N'=(t'),t'是定义在\mathcal{R'}-\mathcal{R}上变量的元组
$$

$$
P\odot P'=[(N,N'),C\wedge C']   \\
P=[N,C],P'=[N',C']   \\
N=(t_1,t_2,...,t_m),N'=(t'_1,,t'_2,...,t'_n)   \\
(N,N')=(t_1,t_2,...,t_m,t'_1,t'_2,...,t'_n)
$$

$$
P\diamond P'=\{[(N,\epsilon),C],[(\epsilon,N'),C']\}   \\
=\{[(t_1,t_2,...,t_m,\underbrace{\epsilon,...,\epsilon)}_n,C],[(\underbrace{\epsilon,...,\epsilon}_m,t'_1,t'_2,...,t'_n),C']\}
$$

> 操作数是 c-k 元组集合

$$
\mathcal{P},\mathcal{P'}是两个c-k元组集合，\mathcal{R}是一个关系模式   \\
Proj(\mathcal{P,R})=\{proj(P,\mathcal{R})|P\in \mathcal{P}\}   \\
Ext(\mathcal{P,R})=\{ext(P,\mathcal{R})|P\in \mathcal{P}\}   \\
\mathcal{P}\odot\mathcal{P'}=\{P\odot P'|P\in \mathcal{P},P'\in\mathcal{P'}\}   \\
\mathcal{P}\diamond\mathcal{P'}=\{P\diamond P'|P\in \mathcal{P},P'\in \mathcal{P'}\}
$$

## 定义 9

$E$ 是一个关系表达式，$\mathcal{P}$ 是一个一阶 c-k 元组集合。$\widetilde{E}(\mathcal{P})$ 表示 $\mathcal{P}$ 相对于 $E$ 的逆，其定义如下：

$$
\widetilde{E}(\mathcal{P})=
\begin{cases}
\widetilde{E}(\mathcal{P})=\mathcal{P}, & E=R   \\
\widetilde{E}(\mathcal{P})=\widetilde{E'}(\{\ [N,C\wedge\overline{\Gamma_i}]\ |\ [N,C]\in\mathcal{P},\overline{\Gamma_i}\in\overline{\Gamma}\}), & E=\sigma_\Gamma(E')   \\
\widetilde{E'}(Ext(\mathcal{P},sch(E'))), & E=\Pi_X(E')    \\
\widetilde{E'}(Proj(\mathcal{P},sch(E')))\odot\widetilde{E''}(Proj(\mathcal{P},sch(E''))), & E=E'\bowtie E''   \\
\widetilde{E'}(\mathcal{P})\odot\widetilde{E''}(\mathcal{P}), & E=E'\cap E''   \\
\widetilde{E'}(\mathcal{P})\diamond \widetilde{E''}(\mathcal{P}), & E=E'\cup E''
\end{cases}   \\
R是关系符号,   \\
E'和E''是一个关系表达式,   \\
\Gamma=\Gamma_1\vee\Gamma_2\vee...\vee\Gamma_k,   \\
\overline{\Gamma}=\{\overline{\Gamma_1},...,\overline{\Gamma_k}\}
$$

**例子**：

```plsql
--sch(R1)=AB ; sch(R2)=BC
SELECT A,C FORM R1 JOIN R2 WHERE B=b
```

> $E=\Pi_{AC}(\sigma_{B=b}(R1\bowtie R2))$, 假设执行的结果是$\mathcal{P}=\{[(ac),\top]\}$ ，推导过程如下

$$
\begin{align}
& \widetilde{E}(\mathcal{P})   \\
& =\widetilde{E'}(Ext(\mathcal{P},sch(E'))) & E'=\sigma_{B=b}(R1\bowtie R2)   \\
& =\widetilde{E'}(Ext([(ac),\top],ABC)) & \mathcal{P}=\{[(ac),\top]\},sch(E')=ABC   \\
& =\widetilde{E'}([(ax_Bc),\top])   \\
& =\widetilde{E''}[(ax_Bc),\top \wedge x_B=b] & E''=R1\bowtie R2   \\
& =\widetilde{R1}(Proj(\mathcal{P'},sch(R1)))\odot\widetilde{R2}(Proj(\mathcal{P'},sch(R2))) & \mathcal{P'}=[(ax_Bc),x_B=b]    \\
& =\widetilde{R1}(Proj(\mathcal{P'},AB))\odot\widetilde{R2}(Proj(\mathcal{P'},BC)) & sch(R1)=AB,sch(R2)=BC   \\
& =\widetilde{R1}([(ax_B), x_B=b])\odot\widetilde{R2}([(x_Bc),x_B=b])   \\
& =[(ax_B,x_Bc),x_B=b]
\end{align}
$$

```plsql
-- 假设目标表为R3,sch(R3)=AC,输入tuple(行)为ac
SELECT A FROM R1 WHERE R1.A=a AND R1.B=b
SELECT C FROM R2 WHERE R2.B=b AND R2.C=c
```





# 理论->代码

