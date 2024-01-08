# 引言

## 结论

给定一个视图更新的全集$U$：

1. the translations of the updates in U under a constant complement define a translator of V
2. to every translator of U, there corresponds a complement which remains invariant by the translations of the updates in U.





# 基础定义和概念

- **关系变量**：$R(A_1:V_1,A_2:V_2,...,A_n,V_n)$，或简化为$R(A_1,A_2,...,A_n)$。表示一个变量$R$，其值是$A$上的关系。
- **完整性约束**：

- **数据库**：包括关系变量集和被称为<u>完整性约束</u>的属性集
- **数据库状态**：用s表示，对关系变量进行赋值，该赋值需要满足完整性约束。
- **数据库模式**：用S表示，所有数据库状态的集合。
- **视图**：是一个数据库，其模式源自给定数据库的模式$S$。我们可以通过定义如下两者来定义视图。
    - 定义一个关系变量集
    - 定义一个映射$f$：称之为**视图定义映射**。
        - **key**:$s\in S$，即数据库模式$S$中的数据库状态
        - **value**：$f(s)$，即视图状态
        - 具体到语言，可通过SQL中的查询语句来定义这里的映射。

- $U_1$：表示所有数据库更新的集合
- $U_f$：表示所有视图更新的集合

## 例子

![](images/view-of-database.jpg)







# 3 视图更新问题

## 三个问题

1. 给定一个视图更新$U$，假设转化$U$的结果是数据库更新$T$，那么在$T$上的约束是什么？
2. 在视图上允许哪些更新操作集合？
3. 如何将每个视图更新与如何转化它的数据库更新相关联？

## 问题的形式化定义

- 视图$f$被某个视图更新$u\in U_f$所更新，得到了更新后的视图$u(f(s))$
- 我们需要找到一个数据库更新$t\in U_1$，来保持一致性，即$\forall s\in S,f(t(s))=u(f(s))$

## Definition 3.1

给定一个视图更新$u\in U_f$，一个数据库更新$T_u \in U_1$被称作 <u>$u$的一个转化</u> 当且仅当：

1. **consistent**:$f(T_u=u(f)$
2. **acceptable**:$u(f(s))=f(s)\Longrightarrow T_u(s)=s$

## Definition 3.2

一个视图更新的集合$U$被称作完全的，当且仅当：

1. $\forall u\in U,\forall v\in U,uv\in U$
2. $\forall s\in S,\forall u\in U,\exists v\in U,使得v(u(f(s)))=f(s)$

> 2并不意味着$v$是$u$的逆

## Definition 3.3

令$U\subset U_f$是一个完全集合，映射$T:U\rightarrow U_1$被称作转化器，当且仅当：

1. $\forall u\in U,T(u)是u的一个转化$
2. $\forall u\in U,\forall v\in U,T(uv)=T(u)T(v)$，即态射

## 问题定义

给定一个数据库视图和视图更新的全集$U$，找到$U$的转化器。

## 解决步骤

1. $\forall u\in U$，我们将$u$与一个数据库转化相关联，该转化可以保证“视图中不可见的信息”在底层数据库中保持不变。
2. 我们可以证明：满足上面条件的映射是一个转化器
3. 我们还可以进一步证明：这是得到转化器的唯一方法





# 4 视图补全

## $M(S)$

表示在$S$上的视图定义映射集合，我们假设$M(S)$包含以下两种特殊的试图定义映射：

- $1$：$S$上的恒等映射
- $0$：$S$上的常数映射



## Definition 4.1

令$f,g\in M(S)$，我们称$f确定g$(写做$f\geq g$)，当且仅当：
$$
\forall s\in S,\forall s'\in S,f(s)=f(s')\Longrightarrow g(s)=g(s')
$$

> 这个定义可以这样解释：$f\geq g$当且仅当我们知道状态$f(s)$时，我们可以计算状态$g(s)$。



## $S$的划分与细化

- $S/f$：读作$S$按$f$划分。$\forall s\in S,\forall s'\in S,s和s'在S/f中处于同一个集合\Longleftrightarrow f(s)=f(s')$
- $S/f是S/g的一个细化$：$S/f$中的每个成员都被包含在$S/g$的某个成员中

举例：{a,b,c,d,e}

- $S/0$:{a,b,c,d,e}

- 划分：{{a,b,c},{d,e}}
- 更细化的：{{a,b},{c},{d,e}}
- $S/1$:{{a},{b},{c},{d},{e}}



## Theorem 4.1

$f\geq g\Longleftrightarrow S/f是S/g的一个细化$

## Definition 4.2

$f\equiv g\Longleftrightarrow f\geq g且 g\geq f$

## Definition 4.3

令$f,g\in M(S)$，
$$
f\times g(s)=(f(s),g(s)),\forall s \in S
$$

> 我们有如下定理：

$$
\forall f,g\in M(S),f\leq f\times g且g\leq f\times g
$$



## Definition 4.4

令$f,g\in M(S)$，
$$
g是f的一个补全\Longleftrightarrow f\times g\equiv 1
$$

> 如果$f$和$g$是互补的，则数据库状态$s$和$(f(s), g(s))$之间存在一对一的对应关系。此时我们将$(f(s),g(s))$称作$s$的一个代表。



## Theorem 4.2

令$f,g\in M(S)$,
$$
g是f的一个补全\Longleftrightarrow \forall s,s'\in S,f(s)=f'(s)\Rightarrow g(s)\neq g(s')
$$

> - $g$是$f$的一个补全，当且仅当：针对$f$下的划分，$g$可以进一步区分映射到相同视图状态的数据库状态。
> - **存在定理**：给定任何视图 $f$，总是存在$f$的补全。

举例：{a,b,c,d,e}

- $f$：{{a,b,c},{d,e}}
- $g$：{{a,d},{b,e},{c}}



## Theorem 4.3

$$
g是f的一个补全，h\geq g\Longrightarrow h是f的一个补全
$$

## Definition 4.5

$g$是$f$的一个最小补全，当且仅当：

1. $g$是$f$的一个补全
2. 如果$h$是$f$的一个补全，且$h\leq g$，则$h\equiv g$

> - 最小补充提供了对视图中不可见信息的正式描述。
> - 最小补充似乎并不总是唯一的。



## Theorem 4.4

令$f\in M(S)$，
$$
f有一个独一无二的最小补全\Longleftrightarrow f\equiv 0或 f\equiv 1
$$


## 总结

1. 给定一个视图$f$，总是存在$f$的补全；
2. $f$的最小补全形式化描述了$f$中不可见信息；
3. 一般来说，最小补全不是唯一的。





# 常量补全下的转化

## 问题描述

给定视图$f$，视图更新$u\in U_f$，$f$的补全$g$，我们尝试定义$u$的转化，使$g$不变。

### theorem 5.1

令$g$是$f$的一个补全，$u\in U_f$，$t$是$u$的一个转化，其满足$g(t(s))=g(s)$，$h\leq g$，则我们可以推导出$h(t(s))=g(s)$



## Definition 5.1

令$u\in U_f$，$g是f的一个补全$，
$$
u被称作g-可转化\Longleftrightarrow \forall s\in S,\exists s'\in S,f(s')=u(f(s))且g(s')=g(s)
$$
![](images/update-semantic-2.jpg)



## Theorem 5.2

令$u\in U_f$，$g$是$f$的一个补全，
$$
u是g-可转化的\Longleftrightarrow \forall s\in S,g(f^{-1}(f(s)))\subset g(f^{-1}(u(f(s))))
$$

##  Theorem 5.3

令$g$是$f$的一个补全，$u,v\in U_f$是g-可转化的，则$uv$是g-可转化的

## Theorem 5.4

令$f,g,h,l\in M(S)$，$a$是一个数据库更新

1. $(f\times g)a=fa\times ga$
2. $f\times g=h\times l\Longrightarrow f=h且g=l$

## Theorem 5.5

令$g$是$f$的一个补全，$u\in U_f$是一个g-可转化的更新，定义$\gamma_u=(f\times g)^{-1}(uf\times g)$，其满足：

1. $\gamma_u是u的一个转化$
2. $g\gamma_u=g$

那么我们称$\gamma_u$是$u$的g-转化

## Theorem 5.6

令$g$是$f$的一个补全，$u\in U_f$，$t_u$是$u$的一个转化，其满足$g(t_u)=g$，则有：

1. $u$是g-可转化的
2. $t_u=(f\times g)^{-1}(uf\times g)$

##  例子

![](images/view-of-database.jpg)

---

![](images/update-semantic-3.jpg)

## 结论

对于一个三元组$(f,g,u)$，如果满足以下条件

1. $g$是$f$的一个补全
2. $u$是g-可转化的

那么$u$有且只有一个g-转化$\gamma_u$，可以保持$g$不变。





# 6 补全的计算

> - 一个给定的视图更新是否是可转化的，取决于视图补全的选择。
> - 视图补充对应于视图更新策略。多个视图补充的存在只是意味着有多个视图更新策略。

## 视图补全和更新集的关系

- 给定视图$f$，补全$f$的选择决定了$U_f$中满足g-可转化的集合$U\subset U_f$的大小。只有满足$g$-可转化的更新操作才被允许在视图$f$应用。
- 直观地说，我们希望随着补全$g$变小，集合$U_f$变得更大。
- 基于下述定理，当补全视图$g$最小时，$g$可翻译更新的集合$U$最大。

## Theorem 6.1

令$g,h$是$f$的两个补全，$h\leq h$，如果$u\in U_f$是g-可转化的，则有：

1. $u$是h-可转化的
2. $u$的h-转化和g-转化相等





# 7 一个通用属性

## Theorem 7.1

令$U\subset U_f$是一个完整集合，$g$是$f$的一个补全，如果满足$\forall y\in U,u$是g-可转化的。则映射$T:U\rightarrow U_1$是$U$的一个转化器，其满足$T_u=\gamma_u$

## Theorem 7.2

令$U\subset U_f$是一个完整集合，$T$是$U$的一个转化器，$S$上的以下关系是等价关系：
$$
\forall s,s'\in S,s\equiv s' \Longleftrightarrow \exists u\in U,s=T_u(s')
$$




# 总结

问题的解决方法

1. 选择给定视图$f$的补全视图$g$
2. 检查给定完整集合$U$中的视图更新是否能让$g$保持不变
3. $u\in U\longrightarrow T_u=(f\times g)^{-1}(uf\times g)$(update $\longrightarrow$ translation)
