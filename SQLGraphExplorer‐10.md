# 说明

1. 我先读完了[《Translating View Updates Using Inversion of Relational Algebra》](https://www.researchgate.net/publication/2322329_Translating_View_Updates_Using_Inversion_of_Relational_Algebra)的后半部分。但是一开始读完有点晕。
2. 该论文结尾处提到了此问题的相关论文，于是我又去读了[《Efficiently Updating Materialized Views》](https://dl.acm.org/doi/abs/10.1145/16856.16861)。

   - 该论文在 Introduntion 部分提及了**传统的视图更新问题(逆向问题)**：将  <u>对数据库视图的修改 </u> 翻译为 <u>对底层数据库的修改 </u>。
   - 但令人心寒的是，这篇解决的问题是正向的效率问题：当修改底层数据库时，我们更新数据库视图的传统方式是重新跑一遍关系表达式，但这效率很低，于是该论文目标是寻找一种有效率的算法来让数据库视图与底层数据库保持同步。(莫名联想到修改源代码时加快重新编译的速度)
   - 总而言之，这篇论文方向歪了，于是我读完 Introduntion 就放弃了。并以“view update problem”为关键字去找了半天。

3. 找到了关于“view update problem”的一篇论文——[《Relational lenses: a language for updatable views》](https://dl.acm.org/doi/10.1145/1142351.1142399)。读这篇文章有两个目标：

   - 基础目标：了解这个问题的背景，辅助理解论文 1
   - ~~没实现的目标~~：看懂解决视图更新问题的另一种方法，但是读到一半就全晕了。。。







# Translating View Updates Using Inversion of Relational Algebra

## View Update Tranlations

### Definition 3.1

#### transaction 定义

- 一个 transaction 是一系列更新(update)的有限序列 $T=u_1,...,u_m$
- $u_i$是一个更新(update)，该更新将一个元组集合(tuple set)插入$R_i$，或者从$R_i$中删除一个元组集合
- 将一个元组集合$\tau$插入$R$可形式化表示为：$ins(\tau,R)$
- 将一个元组集合$\tau$从$R$中删除可形式化表示为：$del(\tau,R)$

#### 其它术语

> $T$是一个 tranaction，$\tau$是一个元组集合，$\mathcal{R}$是 relation schema，$r$是关系$R$的一个实例

1. 如果$u=ins(\tau,R)$是在关系 R 上的一个更新，那么$ins(\tau,r)$的效果是：$r:=r\cup\tau$。即将$\tau$插入到关系$r$中。
2. 如果$u=del(\tau,R)$是在关系 R 上的一个更新，那么$del(\tau,r)$的效果是：$r:=r-\tau$。即将$\tau$从关系$r$中删除。
3. $T'=u_1',u_2',...,u_k'$是$T=u_1,u_2,...,u_k$的子-transaction，如果满足以下条件：
   - $u_i=upd(\tau_i,R_i),u_i'=upd(\tau_i',R_i')$
   - $R_i'=R_i,\tau_i'\subseteq\tau_i$
4. $T_R$：读作$T$的 R-transaction，实际上就是对$T$的一系列更新进行过滤(只挑出关系 R 上的更新)
   - $T_R$是$T$的子-transaction
   - $T_R$包含了$T$中所有在$R$之上的更新(update)
   - $\forall R_i\neq R,u_i=upd(\tau_i,R_i)表示\tau_i=\emptyset$
5. $eff(T_R,r)$：表示$T_R$作用于$r$上所产生的效果，代表在$r$上应用$T_R$之后关系$r$的新状态。
6. 如果一个 transaction 只包含插入(或删除)更新，那么该 transaction 可被称作插入-transaction(或删除-transaction)

### Definition 3.2

```math
E(R_1,...,R_n):关系表达式  \\
\mathcal{U}(t,E):在E之上的元组t的视图更新\\
\mathcal{U}(t,E)的一个tranlation是一个transaction:T=u_1,u_2,...,u_n
```

1. $u_i=upd(\tau_i,R_i)$，$upd=ins/del$

   > - 这表明作用在关系$r_1\cup\tau_1,...,r_n\cup\tau_n$(或$r_1-\tau_1,...,r_n-\tau_n$)之上的表达式 E 会生成元组 t

2. 两个形式化定义：

   - 如果$\mathcal{U}(t,E)$是插入，那么$t\in \mathcal{E}(eff(T_{R_1},r_1),...,eff(T_{R_n},r_n))$
   - 如果$\mathcal{U}(t,E)$是删除，那么$t\notin \mathcal{E}(eff(T_{R_1},r_1),...,eff(T_{R_n},r_n))$
   - > 这表明每个试图更新的转化都是一个实现该更新的“最小”-transaction

3. 对于$T$的每个子-transaction $T’$，上面的第 1 点不成立

> 表达式 E 不含 difference 操作符，$\mathcal{U}(t,E)$的每个转化可以写作：$T=upd((\tau_1,R_1),...,(\tau_n,R_n))$

### Example

- **Relation**:

  - employee relation —— **emp** : \<Ename, Pname\>
  - department relation —— **dept** : \<Ename, Dname\>

- **View** : v
- **insert view udpate** : $\mathcal{U}(<Mary,CS>,E)$ , 作用于视图 v 上
- **Transaction** : $T=ins((\{<Mary,P>\},emp),(\{<Mary,CS>\},dept))$

## Problem To Be Solved

给定一个数据库的视图更新$\mathcal{U}$，找到$\mathcal{U}$的所有转换(translation)的集合。解决方法基于逆像(inverse image)

## View Update Tranlations using Inverse

### Transltion 和 Inverse 之间的关系

#### Proposition 5.1

```math
如果\mathcal{U}(t,E)是插入，那么：  \\
T=ins((t_1,R_1),...,(t_n,R_n))是\mathcal{U}(t,E)的一个translation\Longleftrightarrow (t_1,...,t_n)\in Inv(t,E)
```

#### Definition 5.1

```math
Inv_i=\{N\in Inv(t,E)\ |\ \tau_i\neq\emptyset,N_i\in\tau_i\}
```

#### Proposition 5.2

```math
T=del((\tau_1,r_1),...,(\tau_n,r_n)是\mathcal{U}(t,E)的一个转化 \Longleftrightarrow \{Inv_i\ | \ i=1,...,n\}是Inv(t.E)的一个划分
```

#### Example 5.2

- **Relation**:

  - employee relation —— **emp** : \<Ename, Pname\>

    - | Ename | Pname |
      | :---: | :---: |
      | John  |   P   |

  - department relation —— **dept** : \<Ename, Dname\>

    - | Ename | Dname |
      | :---: | :---: |
      | John  |   M   |

- **View** : v，是如下表达式 E 的视图

  - $E=\Pi_{Ename,Dname}(\sigma_{Pname=P}(Emp\bowtie Dept))$

    - | Ename | Dname |
      | :---: | :---: |
      | John  |   M   |

- **delete view update** : $Del(<John,M>,E)$

  - $Del(<John,M>,E)$的两个转换为：
    - $T=del((<John,P>,Emp),(\emptyset,Dept))$
    - $T'=del((\emptyset,Emp),(<John,M>,Dept))$
    - $T''=del((<John,P>,Emp),(<John,M>,Dept))$，由于$T''$不是 minimal change，故不考虑。
  - $Inv(<John,M>,E)=\{(<John,P>,<John,M>)\}$

1. 对于$T$：$Inv_1=\{(<John,P>,<John,M>)\}$，$\{Inv_1\}$是$Inv$的一个划分
2. 对于$T'$：$Inv_2=\{(<John,P>,<John,M>)\}$，$\{Inv_2\}$是$Inv$的一个划分



### 从 Inverse 中计算 Translation

> - 给定一个关系表达式 $E(R_1,...,R_n)$
> - 一个定义在 sch(E)上的元组 t
> - 一个视图更新$\mathcal{U}(t,E)$
> - 那么$\mathcal{U}(t,E)$的一个转化(translation)可以按以下方式，从集合$Inv(t,E)$中构建：

1. $\mathcal{U}(t,E)$是插入视图更新：根据 Proposition 5.1，$Inv(t,E)$中的每个计算结果，对应于$\mathcal{U}(t,E)$的每个 translation。
2. $\mathcal{U}(t,E)$是删除视图更新：根据 Proposition 5.1，$Inv(t,E)$的每个划分(形式化写做$\{Inv_1,...,Inv_n\}$)，对应于$\mathcal{U}(t,E)$的每个 translation(形式化写做$del((\tau_1,R_1),...,(\tau_n,R_n))$)。

> 集合$\tau_i$可以按照下面的规则，从集合$Inv(t,E)$中构建出来：

#### Proposition 5.3

版本一(new version)：

1. $Inv_{i-1}:=\{N\in Inv(t,E)\ |\ N_{i-1}\in\tau_{i-1}\}$
2. $Inv(t,E):=Inv(t,E)-Inv_{i-1}$
3. $\tau_i=\{N_i\ |\ N\in Inv(t,E),N_i\neq \epsilon \}$

版本二(old version)：

![](images/del-algorithm.jpg)



#### Example 5.4

- **Relation**:
  - **R1** : \<A,B\>
  
      - |  A   |  B   |
          | :--: | :--: |
          |  a   |  b   |
          |  a   |  b’  |
  - **R2** : \<B,C\>
  
      - |  B   |  C   |
          | :--: | :--: |
          |  b   |  c   |
          |  b’  |  c   |
  - **R3** : \<A,C\>
  
      - |  A   |  C   |
          | :--: | :--: |
          |  a’  |  c’  |
- **Expression** : $E=\Pi_{AC}(\sigma_{B\ge b}(R_1\bowtie R_2))\cup R_3$

    - |  A   |  C   |
        | :--: | :--: |
        |  a   |  c   |
        |  a’  |  c’  |

- $dom_B=\{b,b'\}$
- **Inverse** : $Inv(ac,E)=\{(ab,bc,\epsilon),(ab',b'c,\epsilon),(\epsilon,\epsilon,ac)\}$

> 我们按照以下方式，选择$Del(ac,E)$的两个转化( $del((\tau_1,R_1),...,(\tau_n,R_n))$ )

1. 选择 $(ab',b'c,\epsilon)$ 中的第二个元组$b'c$，并将其放入$\tau_2$。即$b'c\in\tau_2$

   - $\tau_2=\{b'c\}$ , $Inv_2=\{(ab',b'c,\epsilon)\}$
     - $Inv(t,E)=\{(ab,bc,\epsilon),(\epsilon,\epsilon,ac)\}$
   - $\tau_3=\{ac\}$ , $Inv_3=\{(\epsilon,\epsilon,ac)\}$
     - $Inv(t,E)=\{(ab,bc,\epsilon)\}$
   - $\tau_1=\{ab\}$ , $Inv_1=\{(ab,bc,\epsilon)\}$
     - $Inv(t,E)=\emptyset$
   - $T=del((\{ab\},r_1),(\{b'c\},r_2),(\{ac\},r3))$

2. 选择 $(ab,bc,\epsilon)$ 中的第一个元组$ab$，并将其放入$\tau_1$。即$ab\in\tau_1$

   - $\tau_1=\{ab\}$ , $Inv_1=\{(ab,bc,\epsilon)\}$
     - $Inv(t,E)=\{(ab',b'c,\epsilon),(\epsilon,\epsilon,ac)\}$
   - $\tau_1=\{ab,ab'\}$ , $Inv_1=\{(ab,bc,\epsilon),(ab',b'c,\epsilon)\}$
     - $Inv(t,E)=\{(\epsilon,\epsilon,ac)\}$
   - $\tau_3=\{ac\}$ , $Inv_3=\{(\epsilon,\epsilon,ac)\}$
     - $Inv(t,E)=\emptyset$
   - $T=del((\{ab,ab'\},r_1),(\emptyset,r_2),(\{ac\},r_3))$

### View Update Determinism

- **强确定性更新**：与数据库状态无关的确定性更新
- **弱确定性更新**：与数据库状态有关的确定性更新

#### 强确定性视图更新

> 一个视图更新 $\mathcal{U}(t,E)$ 是强确定性的，如果它有一个单独的转化。但有一些例外情况如下：

1. 如果$E=R\cup R$，那么$Ins(t,E)$有两个转化：$T_1=ins((\epsilon,t),(t,\epsilon));T_1=ins((t,\epsilon),(\epsilon,t))$
2. 如果$E=R\cap R$，那么$Del(t,E)$有两个转化：$T_1=del((\epsilon,t),(t,\epsilon));T_1=del((t,\epsilon),(\epsilon,t))$

##### Definition 5.2

$\mathcal{U}(t,E)$是强确定性的，如果对于关系$(R_1,...,R_n)$的所有实例($r_1,...,r_n$)和$\mathcal{U}(t,E)$的所有转化$T,T'$，$eff(T_{R_i},r_i)=eff(T'_{R_i},r_i)$。

限制条件：

1. 关系表达式是正向的
2. 关系表达式不包含同一关系符号的多次出现

##### Proposition 5.4

如果对于所有的$i\neq j,R_i\neq R_j$，那么$Ins(t,E)$是强确定性的 **当且仅当** $|Inv(t,E)|=1$

##### Lemma 5.1

如果$t_i\in N,t_i\neq\epsilon,N\in Inv(t,E)$，那么存在属于$Del(t,E)$的一个转化$T=del((\tau_1,r_1),...,(\tau_n,r_n))$，使得$t_i\in\tau_i$

##### Proposition 5.5

如果对于所有的$i\neq j,R_i\neq R_j$，那么$Del(t,E)$是强确定性的 **当且仅当** $Inv(t,E)$中的每个$N$都是一元的

#### 弱确定性视图更新

> 在给定数据库上的变化数量：具体地说就是，当针对数据库的当前实例处理给定视图更新的转换时，实际上被插入或删除的元组数量。

##### Definition 5.3

$T=upd((\tau_1,R_1),...,(\tau_n,R_n))$的程度可定义为：

- **upd=ins**: $\phi(T)=|\tau_1-r_1|+...+|\tau_n-r_n|$
- **upd=del**: $\phi(T)=|\tau_1\cap r_1|+...+|\tau_n\cap r_n|$

##### Definition 5.4

如果$\mathcal{T}$是$\mathcal{U}(t,E)$的所有转化的集合，$I=(r_1,...,r_n)$，那么我们可以定义最小变化如下：

if $\forall T\in\mathcal{T},\phi(T_0)\leq\phi(T)$, 那么$T_0$保证了在$I$上的最小变化(minimal change)

##### Example 5.6

- **relational expression**: $E=\Pi_{AC}(\sigma_{B\geq b}(R_1\bowtie R_2))$
- $Inv(ac,E)=\{(ab,bc),(ab',b'c)\},dom_B=\{b',b\}$

> 假设$r_1=\{ab\},r_2=\{\emptyset\}$

1. $Ins(ac,E)$的两个转化为：
   - $T_1=ins((ab,R_1),(bc,R_2))\Longrightarrow\phi(T_1)=|\{ab\}-r_1|+|\{bc\}-r_2|=1$
   - $T_2=ins((ab',R_1),(b'c,R_2))\Longrightarrow\phi(T_2)=|\{ab'\}-r_1|+|\{b'c\}-r_2|=2$
   - $\phi(T1)<\phi(T_2)\Longrightarrow T_1是关系实例I=(r_1,r_2)上的保障最小变化的转化$
2. $Del(ac,E)$的四个转化为：
   - $T_1=del((\{ab,ab'\},R_1),(\emptyset,R_2))\Longrightarrow\phi(T_1)=|\{ab,ab'\}\cap r_1|+|\emptyset \cap r_2|=1$
   - $T_2=del((\{ab\},R_1),(\{b'c\},R_2))\Longrightarrow\phi(T_2)=|\{ab\}\cap r_1|+|\{b'c\} \cap r_2|=1$
   - $T_3=del((\{ab'\},R_1),(\{bc\},R_2))\Longrightarrow\phi(T_3)=|\{ab'\}\cap r_1|+|\{bc\} \cap r_2|=0$
   - $T_4=del((\emptyset,R_1),(\{bc,b'c\},R_2))\Longrightarrow\phi(T_4)=|\emptyset\cap r_1|+|\{bc,b'c\} \cap r_2|=0$
   - $T_3和T_4$是关系实例$I=(r_1,r_2)$上的保障最小变化的转化

##### Definition 5.5

$\mathcal{U}(t,E)$是与关系实例$I=(r_1,...,r_n)$关联的弱确定性 **当且仅当** 对于$\mathcal{U}(t,E)$的所有可以保证最小变化的转化都相等

### Performing View Updates: an Overview

1. 强确定性的视图更新：

   - $\mathcal{U}(t,E)=Ins(t,E)$: 如果$|Inv(t,E)|=1$，不妨设$Inv(t,E)=\{(t_1,...,t_n)\}$，则我们可以执行如下的数据库更新:$ins((t_1,R_1),...,(t_n,R_n))$
   - $\mathcal{U}(t,E)=Del(t,E)$: 如果$Inv(t,E)$中的每个 k-元组都是一元(unary)的，那么我们可以使用 **从 Inverse 中计算 Translation** 中提及的算法来计算转化，最后我们可以执行如下的数据库更新:$del((\tau_1,R_1),...,(\tau_n,R_n))$

> 补充：一个k-元组是一元的，如果其满足以下形式：
>
> - $(t)$
> - $(\epsilon,...,\epsilon,t,\epsilon,...,\epsilon)$

1. 弱确定性的视图更新：

   - 如果存在一个独一无二的视图更新转化 $T$，$T$ 可保证数据库实例$(r_1,...,r_n)$的最小变化，那么我们可以再数据库上执行 $T$

2. 如果 1 和 2 的条件都不满足，则使用 **\[BL97\](没找到)** 中提及的方法。还有另外两篇相关论文介绍了视图维护的问题。







# [Efficiently Updating Materialized Views](https://dl.acm.org/doi/abs/10.1145/16856.16861)(~~读完 Introduction 发现方向歪了，遂放弃~~)

在一个关系数据库系统中，一个数据库由 **基础关系** 和 **派生关系** 组成：

- **基础关系**：可以看作源关系
- **派生关系**：由一个关系表达式(例如一个在基本关系上执行的查询)定义的关系

派生关系可以是：

- **虚拟的(virtual)**：对应于传统概念中的视图
- **实例化的(materialized)**：结果关系实际上被存储

当更新基础关系时，实例化视图可能也需要修改。通过重新计算定义实例化视图的关系表达式，就可以始终使实例化视图保持最新。但是完全地重新计算关系表达式的代价是无法接受的。

- **传统的视图更新问题**：允许用户直接向视图进行更新，困难点在于：如何将根据 <u>视图表达的更新</u> 转换为 <u>对基础关系的更新</u> 。
- **本文的视图更新问题**：用户只可以更新基础关系，对视图的直接更新不予考虑。

> 因此，本文不是为了找到派生关系上的更新的转化，而是着眼于寻找有效的方法，将实例化视图保持与基本关系同步。

> **Abstract**: 将经常访问的用户视图具体化可以加快查询处理速度。然而，只有充分维护实体化视图，才能避免在响应查询时访问基础关系的需要。我们提出了一种方法，首先对基础关系的所有数据库更新进行过滤，剔除那些不可能影响视图的更新。检测这类更新（称为无关更新）的条件是必要且充分的，并且与数据库状态无关。对于其余的数据库更新，可以采用差分算法来重新评估视图表达式。所提出的算法利用了视图定义表达式和数据库更新操作所提供的知识。







# [Relational lenses: a language for updatable views](https://dl.acm.org/doi/10.1145/1142351.1142399)

## 摘要

- 视图更新问题源于这样一个事实：对数据库视图的修改可能不会唯一地对应于对底层数据库的修改；我们需要一种确定“更新策略”的方法，以指导 <u>视图更新如何反映在底层数据库中</u>。
- 我们的方法是定义一个双向查询语言，其中的表达式有以下两种读取顺序：
  - 从左到右读取：作为 <u>视图定义</u> 
  - 从右到左读取：作为 <u>更新策略</u> 
- 该语言的原语基于 <u>标准的关系运算符</u> 。
- 整体而言，这篇文章展示了如何使用<u>具有函数依赖的模式</u>来描述基于传统关系原语的具有<u>完整、行为良好的镜头</u>的有用域。

## 引言

### Harmony：之前的工作

> ~~和 Huawei Harmony 同名？？？初看到愣了半天~~

- 在这篇论文之前，作者完成了一个“通用数据的同步器”(被称为 Harmony)，然后它们将 Harmony 中的解决方案搬到视图更新问题中并尝试解决它。
- 对 Harmony 的大部分工作都集中在开发**双向编程语言**的基础，该语言中的每个程序表示为一对函数：

  - 一个用于提取一些复杂数据结构视图
  - 另一个用于将更新视图放回原始结构中
  - 我们称这些程序为**Lenses**

- Harmony 的 Lense 编程语言可以看作是一般视图更新问题的特定实例的解决方案，Harmony 中所涉及的数据结构是树。

### Harmony 的问题

- 作者发现 Harmony 的面向树的 Lense 编程语言不适用于在关系数据上执行的各种转换
- 对于熟悉的关系原语（例如连接），Lense 编程语言的类型规则过于严格。

### 目标

> 设计一种新的双向语言，它基于 Lense 的抽象框架，但具有一组特定于关系数据的原语和类型系统。

### 视图更新问题的描述

> 这部分对我个人而言非常重要，因为他把要解决的问题——**视图更新问题**讲清楚了

![view-update-problem-description](images/view-update-problem-description.png)

- 现在我们在基础关系 R 和 S 之上，得到了表达式$R\bowtie S$的视图 T
- 如果我们如下更新视图 T：删除唯一的一行。此时我们想要将这个更新反映到原始关系中，我们期望的效果有如下三种：
  1. 删除 R 中的唯一一行
  2. 删除 S 中的唯一一行
  3. R 和 S 全删了
- 这些选项中的每一个被称为：**更新策略的具体实例**
- 因此，视图更新问题的目标就是：将“合理”的更新策略与视图相关联

### 视图更新问题的解决方法

- 基于关系代数设计一个新的查询语言，其中每个表达式都表示 <u>视图定义(正向)</u> 和 <u>视图更新策略(逆向)</u> 。
- 该查询语言的每个原语都用足够的参数进行注释，以指导在一系列合理的更新策略中进行选择，并通过组合其成分的更新策略来计算复合表达式的更新策略。

### 举例

> 作者举了个例子，来说明他们的解决方法的基本特征。

![](images/Composite-Lens-1.png)

![](images/Composite-Lens-2.png)

#### 实线箭头：视图状态的（标准）逐步计算

> 原始数据库的两张表 Tracks,Albums 经过三个阶段，产生底部的视图状态。

##### join*dl \_Tracks*, _Albums_ as _Tracks1_

- 第一个椭圆:将原始数据库状态中的两张表 Tracks 和 Albums join 起来，得到拥有表 Tracks1 的新数据库状态。
- **join_dl** 操作本身就是一个完整的 <u>视图定义(view definition</u> ，而且它有自己的 <u>更新转化策略(update translation policy)</u>  。
  - 注：dl(delete left)表示该策略从其左侧参数中删除行。

##### drop _Date_ determined by _(Track,unknown)_ from _Tracks1_ as _Tracks2_

- 第二个椭圆：将 Date 属性从表 Tracks1 中 project 出来，产生拥有表 Track2 的新数据库状态。
- 同样的，**_(Track,unknown)_**将确定该 lens 的更新策略。

##### **select from _Tracks2_ where _Quantity>2_ as _Tracks3_**

- 第三个椭圆：选择满足谓词 _Quantity>2_ 的 Tracks2 中的行，生成拥有表 Tracks3 的数据库最终状态。

> - 上述组合中的每个阶段都构建了一个包含其结果的新表，并删除了它用作输入的表
> - 这确保了每个表在计算最终视图时最多只被使用一次，这避免了需要引入复杂的模式来跟踪视图中的重复信息。

#### 虚线箭头：更新反向转播回原始数据库

> 我们在底部的视图状态上执行更新(删除和修改)，产生右下角的新视图状态。为了将更新传播回原始数据库，我们依次应用每个 lense 的 putback 函数，用虚线箭头表示。

##### **select from _Tracks2_ where _Quantity>2_ as _Tracks3_**

- **select**的 lense 的*putback*使用函数依赖 $Track\rightarrow Rating$ 来更新不可见的“Lullaby”。

##### drop _Date_ determined by _(Track,unknown)_ from _Tracks1_ as _Tracks2_

- **drop**的 lense 的*putback*使用原始状态和更新状态中的信息来恢复 Date 属性中的值。
- 此外，使用功能依赖，包含“Lovesong”的新行推断日期“1989”。

##### join*dl \_Tracks*, _Albums_ as _Tracks1_

- **join_dl**的 lense 的*putback*，包含看不见的信息的记录，例如（“Paris”、“4”）被正确恢复到表 Albums。
- 对于删除，例如“Trust”的记录
- 对于修改，例如“Disintegration”的“Quantity”被正确传播。

### 技术贡献

1. 我们的语言为数据库和视图合并了相当丰富的模式概念，包括示例中的功能依赖关系以及记录级谓词。
2. 在谓词和功能依赖存在的情况下，我们的自然 lense 对许多基本关系操作的视图更新行为进行了详细的分析。

## 背景

### 属性(attribute)

$A,B,C$

### 属性集合(attribute set)

$U,V,X,Y,Z$

### 值(value)

$a,b,c$

### 记录(record)

#### 定义

从属性到值的部分函数

- 明确指定映射：$\{A=a_1,B=b_1\}$
- 在上下文明确时：$(a_1,b_1)$

#### dom(m)

记录 m 的定义域，是一个属性集合

#### m(A)

如果$A\in dom(m)$，$m(A)$表示记录 m 中与属性 A 相关联的值

#### extension:$m[A\mapsto a]$

定义域为$dom(m)\cup A$，并添加从 A 到 a 的映射。

#### projection:$m[X]$

定义域为$dom(m)\cap X$。

#### rename:$m[B/A]$

$m[B/A]=m[U-A][B\mapsto m(A)]$，将属性A重命名为B。

### 关系(relation)

$M,N,L$，拥有相同定义域的记录集合

- $M:U$ 表示 M 是在定义域 U 上的关系
- $M[X]=\{m[X]\ |\ m\in M\}$
- **natural join**: $对于M:U和N:V$
  - $M\bowtie N=\{l\ |\ l:UV,l[U]\in M,l[V]\in N \}$

### 谓词(predicate)

$P,Q$，形式上简单地将谓词视为具有相同域的记录的集合

- $\top_U$：所有在 U 之上的记录的集合
- $\neg_UM$：对应于$\top_U\setminus M$，谓词的否定对应补集
- **谓词 P 忽略属性集合 X(“P _ignore_ X”)**：对于记录 m，如果我们可以在忽略$m[X]$的情况下，就可以判断出$m\in P$的真假，那么我们说“P 忽略 X”。形式化表达如下：

  - $如果m[dom(m)-X]=[dom(n)-X]，那么m\in P\Longleftrightarrow n\in P$

### 函数依赖(_functional dependencies_)

函数依赖是一对属性集，写作 $X \rightarrow Y$。

- 如果$X\subseteq U,Y\subseteq U$，我们称函数依赖$X\rightarrow Y$在域$U$之上，写做$X\rightarrow Y:U$
- 如果 $X \rightarrow Y$ 是 $U$ 上的函数依赖，$M$ 是 $U$ 上的关系。对于所有的 $m_1,m_2\in M$，如果$m_1[X] = m_2[X]$可以推导出$m_1[Y] = m_2[Y]$，那么我们说 $M$ 满足 $X \rightarrow Y$ ，写做 $M \models X \rightarrow Y$ 。
- $M \models X \rightarrow Y\Longleftrightarrow \forall m_1,m_2\in M,\{m_1,m_2\}\models F$

### 函数依赖集合

用$F$表示

- 如果$\forall X\rightarrow Y\in F,都有X\rightarrow Y:U$，称$F$是在$U$上的函数依赖集合，写做$F:U$
- 如果$\forall X\rightarrow Y\in F,都有M \models X \rightarrow Y$，我们写做$M \models F$
- 如果$F,F'$是在$U$上的函数依赖集合：
  - $F\models_UF'(F蕴含F')$：如果对于任意的$U$上的$M$，$M\models F$ **implies** $M\models F'$
  - $F\equiv_UF'(F等价F')$：如果$F\models_UF',F'\models_UF$

### 关系名(relation names)

$R,S$

- **sort**函数：为每个关系名赋一个元组$(U,P,F)$。$U$是属性域；$P$是$U$上的谓词；$F$是$U$上的函数依赖集合。形式化写做：$sort(R)=(U,P,F)\Longrightarrow dom(R)=U,pred(R)=P,fd(R)=F$
- 如果$M:U,M\subseteq P,M\models F$，我们说 $M满足(U,R,F)$。

### 数据库实例(database instances)

$I,J$，数据库$I$是一个从 <u>关系名</u> 到 <u>关系</u> 的有限映射，形式化表述为：

- 如果$I(R)=M$，则$M$满足$sort(R)$
- **数据库模式(database schema)**：$\Sigma,\Delta$，是关系名的集合
- 如果$dom(I)=\Sigma$，我们称数据库$I$符合模式$\Sigma$，写做$I\models \Sigma$

## 透镜(Lenses)

Lenses 是下面两者之间的双向映射：

- **具体域(concrete domain)**：可视作一组数据库状态
- **抽象域(abstract domain)**：可视作一组视图状态

> 之所以将一组视图状态称作抽象域，是因为一般而言，抽象状态包含的信息少于具体状态 ———— 即视图通常小于原始数据库

### Definition [Lenses]

给定数据库模式$\Sigma,\Delta$，从$\Sigma$到$\Delta$的透镜(lens) $v$ 是一对函数，写做$v\in \Sigma\leftrightarrow\Delta$

- $v\nearrow(读作v\ get)$：透镜的 get 分量对应于 <u>视图定义</u> 

  - $v\nearrow\in\Sigma\rightarrow\Delta$

- $v\searrow(读作v\ putback)$：透镜的 putback 分量对应于 <u>更新转化策略</u> ，可以看作是一类从 $\Delta$ 到 Σ 的逆函数，它将抽象域中的状态(更新的结果)映射到具体域上。

  - $$
    v\searrow\in\Delta×\Sigma\rightarrow\Sigma
    $$

> 两者互为逆函数，并且由于视图可能会丢弃来自具体域的信息，因此通常有多种方法可以反转 get 函数。

### Definition [Well-behaved lenses]

$v$ 是良表现的镜头，写做$v\in \Sigma\Leftrightarrow\Delta$，如果它满足 GETPUT 律和 PUTGET 律：

- **GETPUT**：$\forall I\in\Sigma,v\searrow(v\nearrow(I),I)=I$
- **PUTGET**：$\forall (J,I)\in\Delta ×\Sigma,v\nearrow(v\searrow(J,I))=J$

> 我们使用以上两种定律来确保透镜的get和putback函数是彼此合适的逆。

### Example：$v_\bowtie$，一个不令人满意的镜头

$v_\bowtie\in\{R,S\}\leftrightarrow\{T\}$，其 get 函数和 putback 函数定义如下：

- $v_\bowtie\nearrow(I)=I\setminus_{R,S}[T\mapsto I(R)\bowtie I(S)]$
- $v_\bowtie \searrow(J,I)=J\setminus_T[R\mapsto J(T)[dom(R)]][S\mapsto J(T)[dom(S)]]$

注：

- 在 get 方向上：该透镜形成了表$R$和$S$的自然连接，得到结果$T$，并从数据库中删除$R$和$S$。
- 在 putback 方向上：该透镜计算$T$在$R$域和$S$域上的投影来重建这些表，并从数据库中删除$T$

> $v_\bowtie$不满足 GETPUT 律：
>
> ![](images/GETPUT-example.jpg)

> $v_\bowtie$不满足 PUTGET 律：
>
> ![](images/PUTGET-example.jpg)

## 修订(Revision)

### 在函数依赖上的函数

- $left(F)$：$F$中左侧出现的所有属性的集合
    - $left(F)=\bigcup_{X\rightarrow Y\in F}X$

- $right(F)$：$F$中右侧出现的所有属性的集合
    - $right(F)=\bigcup_{X\rightarrow Y\in F}Y$

- $names(F)=left(F)\cup right(F)$
- $inputs(F)=\{A\in U\ |\ \exist M,a,M\models F且M[A\mapsto a]\not\models F\}$
    - 该函数以基本的方式返回出现在函数依赖左侧的所有属性的集合
    - 如果我们可以选择一个关系满足函数依赖F，可以通过给属性A的赋予一个常量，使得修改后的关系不满足函数依赖F

- $outputs(F)=\{A\in U\ |\ \exists X\subseteq U,A\not\in X且 F\models X\rightarrow A\}$
  - 该函数以基本的方式返回出现在函数依赖右侧的所有属性的集合
  - $outputs(F)$是实际上受到关系中其他字段的约束的领域

### 树形式

#### 定义

具有树形式的$F$表示具有特殊形状的函数依赖集合。其定义如下：

- 存在一组成对不相交的属性集：$X_1,...,X_n$，如果$X\rightarrow Y\in F$，则有$X,Y\in \{X_1,...,X_n\}$
- 且：$F$可以表示为一个有向无环图(森林)

#### 一些结论

假设$F$中有两个函数依赖：$X_1\rightarrow Y_1,X_2\rightarrow Y_2$

1. 以下两者非此即彼：
   - $X_1=X_2$
   - $X_1\cap X_2=\emptyset且Y_1\cap Y_2=\emptyset$
2. 以下两者非此即彼：
   - $X_1=X_2且Y_1=Y_2$
   - $Y_1\cap Y_2=\emptyset$
3. 如果$\underline{\{X\rightarrow Y\}\notin F}$ **且** $\underline{F\cup\{X\rightarrow Y\}是树形式的}$ ，则有$Y\cap right(F)=\emptyset$

#### Example

- 符合树形式：$\{A\rightarrow B,A\rightarrow C,C\rightarrow D\}$
- 不符合树形式：$\{A\rightarrow BC,C\rightarrow D\}$

#### 叶和根

- $leaves(F)=\{Y\ |\ \exists X,X\rightarrow Y\in F且Y\cap left(F)=\emptyset\}$
- $roots(F)=\{X\ |\ \exists Y,X\rightarrow Y\in F且X\cap right(F)=\emptyset\}$

#### $F\vdash_U X\rightarrow Y$

使用以下推理规则来定义关系$F\vdash_UX\rightarrow Y$(读作$F在句法上满足X\rightarrow Y$)

![](images/functional-dependency-rules.jpg)

### 集合和关系修订

- $M\leftarrow_F L$：计算类似于$M$的新关系，并且该新关系中的记录与函数依赖$F$上的$L$的记录不冲突。
- $M\stackrel{U}{\leftarrow_F} L$：$M\leftarrow_F L\cup L$

#### Example

![](images/revision-1.jpg)

---

![](images/revision-2.jpg)

---

![](images/revision-3.jpg)

#### 右偏组合

m 和 n 的右偏组合可表示为 m←+n，其结果先和 n 一致，剩余的部分再和 m 一致

#### 单依赖记录修订(_single-dependency record revision_)

该操作的输入：

- $m$：一个记录
- $X\rightarrow Y$：一个单函数依赖
- $N$：一个满足$X\rightarrow Y$的关系

该操作的返回值：

- $m'$：修改后的记录，使得$\{m'\}\cup N$满足$X\rightarrow Y$
