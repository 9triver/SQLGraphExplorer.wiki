> 说明：该论文也有两个版本，版本1更为详细，我参考此版：
>
> 1. [https://www.cis.upenn.edu/~bcpierce/papers/dblenses-tr.pdf](https://www.cis.upenn.edu/~bcpierce/papers/dblenses-tr.pdf)
> 2. [https://www.cis.upenn.edu/~bcpierce/papers/dblenses-pods.pdf](https://www.cis.upenn.edu/~bcpierce/papers/dblenses-pods.pdf)

# 摘要

- 视图更新问题源于这样一个事实：对数据库视图的修改可能不会唯一地对应于对底层数据库的修改；我们需要一种确定“更新策略”的方法，以指导 <u>视图更新如何反映在底层数据库中</u>。
- 我们的方法是定义一个双向查询语言，其中的表达式有以下两种读取顺序：
  - 从左到右读取：作为 <u>视图定义</u>
  - 从右到左读取：作为 <u>更新策略</u>
- 该语言的原语基于 <u>标准的关系运算符</u> 。
- 整体而言，这篇文章展示了如何使用<u>具有函数依赖的模式</u>来描述基于传统关系原语的具有<u>完整、行为良好的透镜</u>的有用域。

# 1 引言

## 1.1 Harmony：之前的工作

> ~~和 Huawei Harmony 同名？？？初看到愣了半天~~

- 在这篇论文之前，作者完成了一个“通用数据的同步器”(被称为 Harmony)，然后它们将 Harmony 中的解决方案搬到视图更新问题中并尝试解决它。
- 对 Harmony 的大部分工作都集中在开发**双向编程语言**的基础，该语言中的每个程序表示为一对函数：

  - 一个用于提取一些复杂数据结构视图
  - 另一个用于将更新视图放回原始结构中
  - 我们称这些程序为**Lenses**

- Harmony 的 Lense 编程语言可以看作是一般视图更新问题的特定实例的解决方案，Harmony 中所涉及的数据结构是树。

## 1.2 Harmony 的问题

- 作者发现 Harmony 的面向树的 Lense 编程语言不适用于在关系数据上执行的各种转换
- 对于熟悉的关系原语（例如连接），Lense 编程语言的类型规则过于严格。

## 1.3 目标

> 设计一种新的双向语言，它基于 Lense 的抽象框架，但具有一组特定于关系数据的原语和类型系统。

## 1.4 视图更新问题的描述

> 这部分对我个人而言非常重要，因为他把要解决的问题——**视图更新问题**讲清楚了

![view-update-problem-description](images/view-update-problem-description.png)

- 现在我们在基础关系 R 和 S 之上，得到了表达式$R\bowtie S$的视图 T
- 如果我们如下更新视图 T：删除唯一的一行。此时我们想要将这个更新反映到原始关系中，我们期望的效果有如下三种：
  1. 删除 R 中的唯一一行
  2. 删除 S 中的唯一一行
  3. R 和 S 全删了
- 这些选项中的每一个被称为：**更新策略的具体实例**
- 因此，视图更新问题的目标就是：将“合理”的更新策略与视图相关联

## 1.5 视图更新问题的解决方法

- 基于关系代数设计一个新的查询语言，其中每个表达式都表示 <u>视图定义(正向)</u> 和 <u>视图更新策略(逆向)</u> 。
- 该查询语言的每个原语都用足够的参数进行注释，以指导在一系列合理的更新策略中进行选择，并通过组合其成分的更新策略来计算复合表达式的更新策略。

## 1.6 举例

> 作者举了个例子，来说明他们的解决方法的基本特征。

![](images/Composite-Lens-1.png)

![](images/Composite-Lens-2.png)

### 实线箭头：视图状态的（标准）逐步计算

> 原始数据库的两张表 Tracks,Albums 经过三个阶段，产生底部的视图状态。

##### join*dl \_Tracks*, _Albums_ as _Tracks1_

- 第一个椭圆:将原始数据库状态中的两张表 Tracks 和 Albums join 起来，得到拥有表 Tracks1 的新数据库状态。
- **join_dl** 操作本身就是一个完整的 <u>视图定义(view definition</u> ，而且它有自己的 <u>更新转化策略(update translation policy)</u> 。
  - 注：dl(delete left)表示该策略从其左侧参数中删除行。

##### drop _Date_ determined by _(Track,unknown)_ from _Tracks1_ as _Tracks2_

- 第二个椭圆：将 Date 属性从表 Tracks1 中 project 出来，产生拥有表 Track2 的新数据库状态。
- 同样的，**_(Track,unknown)_**将确定该 lens 的更新策略。

##### **select from _Tracks2_ where _Quantity>2_ as _Tracks3_**

- 第三个椭圆：选择满足谓词 _Quantity>2_ 的 Tracks2 中的行，生成拥有表 Tracks3 的数据库最终状态。

> - 上述组合中的每个阶段都构建了一个包含其结果的新表，并删除了它用作输入的表
> - 这确保了每个表在计算最终视图时最多只被使用一次，这避免了需要引入复杂的模式来跟踪视图中的重复信息。

### 虚线箭头：更新反向转播回原始数据库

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

## 1.7 技术贡献

1. 我们的语言为数据库和视图合并了相当丰富的模式概念，包括示例中的功能依赖关系以及记录级谓词。
2. 在谓词和功能依赖存在的情况下，我们的自然 lense 对许多基本关系操作的视图更新行为进行了详细的分析。

# 2 背景

## 属性(attribute)

$A,B,C$

## 属性集合(attribute set)

$U,V,X,Y,Z$

## 值(value)

$a,b,c$

## 记录(record)

### 定义

从属性到值的部分函数

- 明确指定映射：$\{A=a_1,B=b_1\}$
- 在上下文明确时：$(a_1,b_1)$

### dom(m)

记录 m 的定义域，是一个属性集合

### m(A)

如果$A\in dom(m)$，$m(A)$表示记录 m 中与属性 A 相关联的值

### extension:$m[A\mapsto a]$

定义域为$dom(m)\cup A$，并添加从 A 到 a 的映射。

### projection:$m[X]$

定义域为$dom(m)\cap X$。

### rename:$m[B/A]$

$m[B/A]=m[U-A][B\mapsto m(A)]$，将属性 A 重命名为 B。

## 关系(relation)

$M,N,L$，拥有相同定义域的记录集合

- $M:U$ 表示 M 是在定义域 U 上的关系
- $M[X]=\{m[X]\ |\ m\in M\}$
- **natural join**: $对于M:U和N:V$
  - $M\bowtie N=\{l\ |\ l:UV,l[U]\in M,l[V]\in N \}$

## 谓词(predicate)

$P,Q$，形式上简单地将谓词视为具有相同域的记录的集合

- $\top_U$：所有在 U 之上的记录的集合
- $\neg_UM$：对应于$\top_U\setminus M$，谓词的否定对应补集
- **谓词 P 忽略属性集合 X(“P _ignore_ X”)**：对于记录 m，如果我们可以在忽略$m[X]$的情况下，就可以判断出$m\in P$的真假，那么我们说“P 忽略 X”。形式化表达如下：

  - $如果m[dom(m)-X]=[dom(n)-X]，那么m\in P\Longleftrightarrow n\in P$

## 函数依赖(_functional dependencies_)

函数依赖是一对属性集，写作 $X \rightarrow Y$。

- 如果$X\subseteq U,Y\subseteq U$，我们称函数依赖$X\rightarrow Y$在域$U$之上，写做$X\rightarrow Y:U$
- 如果 $X \rightarrow Y$ 是 $U$ 上的函数依赖，$M$ 是 $U$ 上的关系。对于所有的 $m_1,m_2\in M$，如果$m_1[X] = m_2[X]$可以推导出$m_1[Y] = m_2[Y]$，那么我们说 $M$ 满足 $X \rightarrow Y$ ，写做 $M \models X \rightarrow Y$ 。
- $M \models X \rightarrow Y\Longleftrightarrow \forall m_1,m_2\in M,\{m_1,m_2\}\models F$

## 函数依赖集合

用$F$表示

- 如果$\forall X\rightarrow Y\in F,都有X\rightarrow Y:U$，称$F$是在$U$上的函数依赖集合，写做$F:U$
- 如果$\forall X\rightarrow Y\in F,都有M \models X \rightarrow Y$，我们写做$M \models F$
- 如果$F,F'$是在$U$上的函数依赖集合：
  - $F\models_UF'(F蕴含F')$：如果对于任意的$U$上的$M$，$M\models F$ **implies** $M\models F'$
  - $F\equiv_UF'(F等价F')$：如果$F\models_UF',F'\models_UF$

## 关系名(relation names)

$R,S$

- **sort**函数：为每个关系名赋一个元组$(U,P,F)$。$U$是属性域；$P$是$U$上的谓词；$F$是$U$上的函数依赖集合。形式化写做：$sort(R)=(U,P,F)\Longrightarrow dom(R)=U,pred(R)=P,fd(R)=F$
- 如果$M:U,M\subseteq P,M\models F$，我们说 $M满足(U,R,F)$。

## 数据库实例(database instances)

$I,J$，数据库$I$是一个从 <u>关系名</u> 到 <u>关系</u> 的有限映射，形式化表述为：

- 如果$I(R)=M$，则$M$满足$sort(R)$
- **数据库模式(database schema)**：$\Sigma,\Delta$，是关系名的集合
- 如果$dom(I)=\Sigma$，我们称数据库$I$符合模式$\Sigma$，写做$I\models \Sigma$

# 3 透镜(Lenses)

Lenses 是下面两者之间的双向映射：

- **具体域(concrete domain)**：可视作一组数据库状态
- **抽象域(abstract domain)**：可视作一组视图状态

> 之所以将一组视图状态称作抽象域，是因为一般而言，抽象状态包含的信息少于具体状态 ———— 即视图通常小于原始数据库

## 3.1 Definition [Lenses]

给定数据库模式$\Sigma,\Delta$，从$\Sigma$到$\Delta$的透镜(lens) $v$ 是一对函数，写做$v\in \Sigma\leftrightarrow\Delta$

- $v\nearrow(读作v\ get)$：透镜的 get 分量对应于 <u>视图定义</u>

  - $v\nearrow\in\Sigma\rightarrow\Delta$

- $v\searrow(读作v\ putback)$：透镜的 putback 分量对应于 <u>更新转化策略</u> ，可以看作是一类从 $\Delta$ 到 Σ 的逆函数，它将抽象域中的状态(更新的结果)映射到具体域上。

  - $$
    v\searrow\in\Delta×\Sigma\rightarrow\Sigma
    $$

> 两者互为逆函数，并且由于视图可能会丢弃来自具体域的信息，因此通常有多种方法可以反转 get 函数。

## 3.2 Definition [Well-behaved lenses]

$v$ 是良表现的透镜，写做$v\in \Sigma\Leftrightarrow\Delta$，如果它满足 GETPUT 律和 PUTGET 律：

- **GETPUT**：$\forall I\in\Sigma,v\searrow(v\nearrow(I),I)=I$
- **PUTGET**：$\forall (J,I)\in\Delta ×\Sigma,v\nearrow(v\searrow(J,I))=J$

> 我们使用以上两种定律来确保透镜的 get 和 putback 函数是彼此合适的逆。

### Example：$v_\bowtie$，一个不令人满意的透镜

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

# 4 记录修订(Record Revision)

## 4.1 在函数依赖上的函数

- $left(F)$：$F$中左侧出现的所有属性的集合

  - $left(F)=\bigcup_{X\rightarrow Y\in F}X$

- $right(F)$：$F$中右侧出现的所有属性的集合

  - $right(F)=\bigcup_{X\rightarrow Y\in F}Y$

- $names(F)=left(F)\cup right(F)$
- $inputs(F)=\{A\in U\ |\ \exists M,a,M\models F且M[A\mapsto a]\not\models F\}$

  - 该函数以基本的方式返回出现在函数依赖左侧的所有属性的集合
  - 如果我们可以选择一个关系满足函数依赖 F，可以通过给属性 A 的赋予一个常量，使得修改后的关系不满足函数依赖 F

- $outputs(F)=\{A\in U\ |\ \exists X\subseteq U,A\not\in X且 F\models X\rightarrow A\}$
  - 该函数以基本的方式返回出现在函数依赖右侧的所有属性的集合
  - $outputs(F)$是实际上受到关系中其他字段的约束的领域

## 4.2 树形式

### 定义

具有树形式的$F$表示具有特殊形状的函数依赖集合。其定义如下：

- 存在一组成对不相交的属性集：$X_1,...,X_n$，如果$X\rightarrow Y\in F$，则有$X,Y\in \{X_1,...,X_n\}$
- 且：$F$可以表示为一个有向无环图(森林)

### 一些结论

假设$F$中有两个函数依赖：$X_1\rightarrow Y_1,X_2\rightarrow Y_2$

1. 以下两者非此即彼：
   - $X_1=X_2$
   - $X_1\cap X_2=\emptyset且Y_1\cap Y_2=\emptyset$
2. 以下两者非此即彼：
   - $X_1=X_2且Y_1=Y_2$
   - $Y_1\cap Y_2=\emptyset$
3. 如果$\underline{\{X\rightarrow Y\}\notin F}$ **且** $\underline{F\cup\{X\rightarrow Y\}是树形式的}$ ，则有$Y\cap right(F)=\emptyset$

### Example

- 符合树形式：$\{A\rightarrow B,A\rightarrow C,C\rightarrow D\}$
- 不符合树形式：$\{A\rightarrow BC,C\rightarrow D\}$

### 叶和根

- $leaves(F)=\{Y\ |\ \exists X,X\rightarrow Y\in F且Y\cap left(F)=\emptyset\}$
- $roots(F)=\{X\ |\ \exists Y,X\rightarrow Y\in F且X\cap right(F)=\emptyset\}$

### $F\vdash_U X\rightarrow Y$

使用以下推理规则来定义关系$F\vdash_UX\rightarrow Y$(读作$F在句法上满足X\rightarrow Y$)

![](images/functional-dependency-rules.jpg)

> 注：
>
> - 4.3：单个函数依赖，单个记录
> - 4.4：函数依赖集合(树状)，单个记录
> - 4.5：函数依赖集合，关系(记录集合)

## 4.3 单依赖记录修订(_single-dependency record revision_)

### 左偏组合

m 和 n 的右偏组合可表示为 m←+n，其结果先和 n 一致，剩余的部分再和 m 一致，形式化表述为：

- 一个定义域为$dom(m)\cup dom(n)$的记录
- 该记录在$dom(n)$上的部分与 n 相一致
- 在$dom(m)-dom(n)$上的部分与 m 相一致

### 单依赖记录修订

> 该操作是通过对元组$(X \rightarrow Y, N, m, m')$给出数学关系来定义的。

- 该操作的输入：

  - $m$：一个记录

  - $X\rightarrow Y$：一个单函数依赖

  - $N$：一个满足$X\rightarrow Y$的关系

- 该操作的返回值：

  - $m'$：修改后的记录，使得$\{m'\}\cup N$仍然满足$X\rightarrow Y$

> 以下两个推理规则定义了所谓的数学关系：

![](images/c-match.jpg)

- **C-MATCH**：如果在关系$N$中，存在一个记录$n$，$m$和$n$在属性$X$上的值是一致的，那么我们需要将$m[Y]$重写(overwrite)为值$n[Y]$，使得修改后的$\{m'\}\cup N$仍满足函数依赖。
- **C-NOMATCH**：或者在关系$N$中，$m[X]$的值是独一无二的，那么无需修改直接将$m$插入$N$，$\{m\}\cup N$仍满足函数依赖。

> 相关引理如下：

### 4.3.1 引理：

$$
m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m',U=dom(m)\Longrightarrow N:U,X\rightarrow Y:U,N\models X\rightarrow Y
$$

### 4.3.2 引理：存在定理

$$
m:U,N:U,X\rightarrow Y:U,N\models X\rightarrow Y\Longrightarrow \exists m',m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'
$$

## 4.3.3 引理：唯一定理

$$
m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m',m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m''\Longrightarrow m'=m''
$$

### 4.3.4 引理：定义域定理

$$
m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'\Longrightarrow dom(m)=dom(m')
$$

### 4.3.5 引理

$$
m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'\Longrightarrow \forall A\in dom(m),要么m'[A]=m[A],要么m'[A]\in N[A]
$$

### 4.3.6 引理

$$
m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'\Longrightarrow m[X\cap Y]=m'[X\cap Y]
$$

### 4.3.7 引理：无法修改的部分必定相等

$$
m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'\Longrightarrow m[U-Y]=m'[U-Y]
$$

### 4.3.8 引理：无法修改的部分必定相等

$$
m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'\Longrightarrow m[X]=m'[X]
$$

### 4.3.9 引理

$$
m_1 \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'_1,m_2 \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'_2,\exists n\in N,m_1[X]=m_2[X]=n[X] \Longrightarrow m'_1[Y]=m'_2[Y]
$$

### 4.3.10 引理

$$
m_1 \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'_1,m_2 \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'_2,m_1[XY]=m_2[XY]\Longrightarrow m'_1[XY]=m'_2[XY]
$$

### 4.3.11 引理：“一步到位”性

$$
m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m',m' \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m''\Longrightarrow m'=m''
$$

### 4.3.12 引理

$$
m\in M,M\models X\rightarrow Y,N\subseteq M,m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m'\Longrightarrow m=m'
$$

### 4.3.13 引理

$$
M,m\models X\rightarrow Y\Longrightarrow m \overset{X\rightarrow Y}{\underset{N}{\longrightarrow}}m
$$

## 4.4 通用记录修订

### 确定性与树形式

我们要定义一个记录修订操作，该操作可以使用一组函数依赖来使记录符合关系。但是，我们需要小心：对于一组函数依赖，没有明确的方法来做到这一点。举个例子来说明一下这里的“不明确性”：

- **relation**:$N=\{(a_1,b_2),(a_2,b_1)\}$
- **functional dependency set**:$\{A\rightarrow B,B\rightarrow A\}$
- 修订记录$(a_1,b_1)$有两种结果：
  - $(a_1,b_2)$
  - $(a_2,b_1)$

幸运的是，如果函数依赖是树状的，那么修订操作的效果就很清楚了：我们应该将更新从根传播到叶。

### 通用修订操作的形式化定义

形式上，通用修订操作是在以下推理规则下的最小闭包关系：

![](images/fc-step.jpg)

> 相关引理如下：

### 4.4.1 引理

$$
假设m \overset{F}{\underset{L}{\Longrightarrow}}n,可推导出L:U,F:U,U=dom(m),F是树状的，L\models F
$$

### 4.4.2 引理

$$
m \overset{F}{\underset{L}{\Longrightarrow}}n \Longrightarrow dom(m)=dom(n)
$$

### 4.4.3 引理

$$
m \overset{F}{\underset{L}{\Longrightarrow}}m'\Longrightarrow \forall A\in dom(m),要么m'[A]=m[A],要么m'[A]\in L[A]
$$

### 4.4.4 引理

$$
m:U,L:U,F:U,F是树状的,L\models F\Longrightarrow \exists n,m\overset{F}{\underset{L}{\Longrightarrow}}n
$$

### 4.4.5 引理

$$
m\overset{F}{\underset{L}{\Longrightarrow}}n,Z\cap outputs(F)=\emptyset\Longrightarrow m[Z]=n[Z]
$$

> 4.3.7 的简单推导

### 4.4.6 引理

$$
m\overset{F}{\underset{L}{\Longrightarrow}}n,X\rightarrow Y\in F\Longrightarrow n\overset{X\rightarrow Y}{\underset{L}{\longrightarrow}}n
$$

### 4.4.7 引理

$$
m\in M,M\models F,L\subseteq M,m \overset{F}{\underset{L}{\Longrightarrow}}n\Longrightarrow m=n
$$

### 4.4.8 引理

$$
m \overset{F}{\underset{L}{\Longrightarrow}}m'\Longrightarrow \forall l\in L,\{l,m'\}\models F
$$

### 4.4.9 引理

$$
m \overset{F}{\underset{L}{\Longrightarrow}}m'\Longrightarrow \exists X_1\rightarrow Y_1,...,X_n\rightarrow Y_n,\exists l_0,...,l_n,满足:
$$

- $F=\{X_1\rightarrow Y_1,...,X_n\rightarrow Y_n\}$
- $Y_i\cap names(\{X_1\rightarrow Y_1,...,X_{i-1}\rightarrow Y_{i-1}\})=\emptyset$
- $l_0=m,l_n=m'$
- $l_{i-1} \overset{X_i\rightarrow Y_i}{\underset{L}{\longrightarrow}}l_{i}$
- $l_0[Y_i]=l_{i-1}[Y_i],l_i[Y_i]=l_n[Y_i]$

### 4.4.10 引理

$$
l \overset{X\rightarrow Y}{\underset{M}{\longrightarrow}}l',l'[Y]\not\in M[Y]\Longrightarrow l'[Y]=l[Y]
$$

### 4.4.11 引理

$$
m \overset{F}{\underset{L}{\Longrightarrow}}n,X\rightarrow Y\in F,F是树状的,n[X]\not\in M[X]\Longrightarrow m[X]=n[X]
$$

### 4.4.12 引理

$$
m_1 \overset{F}{\underset{L}{\Longrightarrow}}m_1',m_2\overset{F}{\underset{L}{\Longrightarrow}}m_2',F是树状的,\{m_1,m_2\}\models F\Longrightarrow \{m_1',m_2'\}\models F
$$

### 4.4.13 引理

$$
M,m\models F,m\overset{F}{\underset{L}{\Longrightarrow}}m'\Longrightarrow m=m'
$$

## 4.5 关系修订(Relation Revision)

### 定义

$M\leftarrow_F L=\{m'\ |\ m\overset{F}{\underset{L}{\Longrightarrow}}m', 对于部分m\in M\}$

> 关系修订操作会计算一种类似于$M$的关系，该关系中的记录如果放入到$L$中，仍会使$L$满足函数依赖$F$，举个例子如下：

$F=\{A\rightarrow B,B\rightarrow C\}$

![](images/revision-1.jpg)

---

![](images/revision-2.jpg)

---

![](images/revision-3.jpg)

### 关系合并操作(relational merge)

$M\overset{\cup}{\leftarrow}_F N=(M\leftarrow_F N)\cup N$



### 4.5.1 引理：定义域不变定理

$$
M:U\Longrightarrow M\leftarrow_F L:U
$$

### 4.5.2 引理

$$
M:U,A\in U,m'\in M\leftarrow_F L\Longrightarrow要么 m'[A]\in M[A],要么m'[A]\in L[A]
$$

### 4.5.3 引理

$$
Z\cap outputs(F)=\emptyset\Longrightarrow (M\leftarrow_F L)[Z]\subseteq M[Z]
$$

### 4.5.4 引理

$$
M\subseteq P,P忽略outputs(F)\Longrightarrow M\leftarrow_F L\subseteq P
$$

### 4.5.5 引理

$$
M\models F\Longrightarrow M\leftarrow_F L\models F
$$

### 4.5.6 引理

$$
M:U,N:U,M\models F,L\models F,N\subseteq L\Longrightarrow (M\leftarrow_F L)\cup N\models F
$$

### 4.5.7 引理

$$
M:U,N:U,M\models F,N\models F\Longrightarrow M\overset{\cup}{\leftarrow}_F N\models F
$$

> 4.5.6的推论

### 4.5.8 引理

$$
M\models F,M'\subseteq M\Longrightarrow M'\models F
$$

### 4.5.9 引理

$$
M\models F,N\models G,N\subseteq M,F是树状的\Longrightarrow M\overset{\cup}{\leftarrow}_F N=M
$$







# 5 关系透镜原语

> 我们现在继续为可更新的关系视图描述我们的原始透镜。

## 5.1 Selection

### 定义

$$
v=select\ from\ R\ where\ P\ as\ S
$$

### get & putback

> 

$$
v\nearrow(I)=I\setminus_R=[S\mapsto P\cap I(R)] \\
v\searrow(J,I)=J\setminus_S[R\mapsto M_1\setminus N_\#] \\
M_1=(\neg P\cap I(R))\overset{\cup}{\leftarrow}_F J(S) \\
N_\#=(P\cap M_1)\setminus J(S) \\
F=fd(R)
$$

- **get**函数：从数据库实例$I$中提取关系$R$，根据谓词$P$选择，并将结果关系与名称$S$相关联

- **putback**函数：
    1. 形成表$R$的近似$M_1$：将下面两个记录集合进行关系合并
        - 具体数据库中不满足谓词的记录
        - 抽象数据库中的记录
    2. $M_1$中会存在部分记录$N_\#$，如果将这些记录放入具体数据库中，将导致违反PUTGET，但是我们可以将这些记录安全地从具体数据库中删除

### 定型规则

> 下面的定型规则(typing rule)描绘了在怎样的域(*数据库模式*和*视图模式*)上，可以保证**select** 透镜是表现良好的。

![](images/t-select.jpg)

### 例子-1

- $v$ = select from $R$ where $C=c_2$ as $S$
- $sort(R)=(ABC,\top,\{A\rightarrow B\})$
- $sort(S)=(ABC,C=c_2,\{A\rightarrow B\})$

#### get方向

> 将get-透镜应用于包含表$R$的数据库$I$

![](images/get1.jpg)

#### putback方向

> 对表$S$进行一些修改并得到一个新的数据库$J'$。将putback-透镜应用于$J'$，得到更新后的具体数据库$I'$

![](images/putback1.jpg)

> - $R$中的第一行记录$(a_1,b_1,c_1)$被替换为记录$(a_1,b_2,c_1) $，以满足函数依赖$A \rightarrow B$，即使在抽象视图中该记录不可见
> - $N_\#=\emptyset$

### 例子-2

- $v$ = select from $R$ where $B=b_2$ as $S$
- $sort(R)=(ABC,\top,\{A\rightarrow B\})$
- $sort(S)=(ABC,C=c_2,\{A\rightarrow B\})$

#### get方向

> 将get-透镜应用于包含表$R$的数据库$I$

![](images/get2.jpg)

#### putback方向

> 将记录$(a_1,b_2,c_2)$插入表$S$中，得到一个新的数据库$J'$。将putback-透镜应用于$J'$，得到更新后的具体数据库$I'$

##### $M_1$

![](images/putback2-wrong.jpg)

> - 这里发现不满足PUTGET律，这是由于$N_\#=\{(a_1,b_2,c_1)\}$，我们还未剔除不满足PUTGET律的这部分。
> - 剔除后的正确结果如下：

##### $M_1\setminus N_\#$

![](images/putback2-correct.jpg)

> 一般来说，从具体数据库中删除违反GETPUT和PUTGET的冲突值虽然有点违反直觉，但这是安全的。



### 5.1.1 定理

![](images/theorem-5-1-1.jpg)





## 5.2 Simple Join

> Join透镜有很多变体，它们共享相同的get组件，却有不同的更新策略

### 定义

我们给出以下透镜：
$$
join\underline{}dl\ R,S\ as\ T
$$

- get方向：实现了natural join
- putback方向：可以对R和S添加记录，但只可以从R中删除记录(deleting from the left table)

### get & putback

$$
v\nearrow(I)=I\setminus _{R,S}[T\mapsto I(R)\bowtie I(S)] \\
v\searrow(J,I)=J\setminus _T[R\mapsto M][S\mapsto N] \\
sort(R)=(U,P,F) \\
sort(S)=(V,Q,G) \\
M_0=I(R)\overset{\cup}{\leftarrow}_F J(T)[U] \\
L=(M_0\bowtie N)\setminus J(T) \\
M=M_0\setminus L[U] \\
N=I(S)\overset{\cup}{\leftarrow}_G J(T)[V]
$$

- **get**函数：计算$R$和$S$的join后的结果
- **putback**函数：
    - $M_0和N$：将 <u>具体关系$R,S$</u> 与 <u>$J(T)$的projection</u> 进行合并。
    - 但如果仅有这种合并:$v\searrow(J,I)=J\setminus _T[R\mapsto M_0][S\mapsto N]$，仍会出现不恰当的结果，于是针对关系$R$，我们添加了额外的补丁$L,M$
    - $L$：将$M_0$和$N$执行get方向，并从结果中剔除视图中的记录
    - $M$：从$M_0$中剔除$L$

### 定型规则

> 下面的定型规则(typing rule)描绘了在怎样的限制条件下，可以保证 **join_dl** 透镜是表现良好的。

![](images/t-join_dl.jpg)

### 例子

![](images/simple-join-example.jpg)





## 5.3 Parameterized Join

> - parameterized join($join\underline{}template$) 有两个参数：
>     - $\overset{\cup ?}{\leftarrow}操作$：该操作被用于putback方向中，使用一个抽象关系和一组函数依赖来更新具体关系中的记录。
>     - $\phi(U,P,F)$：在定型规则中使用该伴随布尔函数，来检查$join\underline{}template$的是否满足相应约束，从而使透镜表现良好。
> - simple join 是 parameterized join 的一个特例:
>     - $\overset{\cup ?}{\leftarrow}=\overset{\cup}{\leftarrow}$
>     - $\phi(U,P,F)=(P忽略outputs(F))且(F是树状的)$

### 定义

$$
join\underline{}template_{\overset{\cup ?}{\leftarrow},\phi}\ (R,P_d)\ (S,Q_d)\ as\ T
$$

> - $R,S$：被join的关系
> - $T$：join的结果
> - $P_d,Q_d$：用于控制“歧义删除”处理的谓词

### 一些限制

> 显然我们不能用一个随意的更新操作来实例化 $\overset{\cup ?}{\leftarrow}$，我们需要施加一些限制

我们说 $\overset{\cup ?}{\leftarrow}$ 和 $\phi$ 在$U$上是适合的，如果$\forall M:U,N:U,F:U,P:U(M\models F,N\models F,\phi(U,P,F)$，我们有：

1. $N\subseteq M\overset{\cup ?}{\leftarrow}_F N$
2. $N\subseteq M\Longrightarrow M\overset{\cup ?}{\leftarrow}_F N = M$
3. $M\overset{\cup ?}{\leftarrow}_F N:U$
4. $M\subseteq P\wedge N\subseteq P\Longrightarrow M\overset{\cup ?}{\leftarrow}_F N\subseteq P$
5. $M\overset{\cup ?}{\leftarrow}_F N\models F$

### get & putback

$$
v\nearrow (I)=I\setminus _{R,S}[T\mapsto I(R)\bowtie I(S)] \\
v\searrow (J,I)=J\setminus _T[R\mapsto M][S\mapsto N] \\
sort(R)=(U,P,E) \\
sort(S)=(V,Q,G) \\
M_0=I(R)\overset{\cup ?}{\leftarrow}_F J(T)[U] \\
N_0=I(S)\overset{\cup ?}{\leftarrow}_G J(T)[V] \\
L=M_0\bowtie N_0\setminus J(T) \\
L_l=L\bowtie (J(T)[U\cap V]) \\
L_a=L\setminus L_l \\
M=(M_0\setminus (L_a\cap P_d)[U])\setminus L_l[U] \\
N=N_0\setminus (L_a\cap Q_d)[V]
$$

- **get**函数：和join\_dl一致
- **putback**函数：join\_template允许两边删除
    - $P_d和Q_d$：为模棱两可的删除指定一个策略
    - $L_l和L_a$：$L$的一个划分
        - $L_l$：表示必须从左表$M_0$中取出的删除
        - $L_a$：表示模棱两可的情况

### 定型规则

> 下面的定型规则(typing rule)描绘了在怎样的限制条件下，可以保证 **join_template** 透镜是表现良好的。

![](images/t-join_template.jpg)

### 例子

![](images/join_template-example0.jpg)

---

![](images/join_template-example1.jpg)

### 5.3.1 定理

![](images/theorem-5-3-1.jpg)





## 5.4 Derived Join

> - 使用template_join，我们可以定义各种具有不同更新策略的具体join透镜及其对可以应用的情况的不同限制。
> - 我们首先介绍一些使用关系合并的更新操作，然后引入一个更简单的更新操作，称为**squash**，它产生更严苛的更新策略，但可用于更广泛的情况。





## 5.5 Projection

> 我们不定义一般的projection透镜，而是考虑一个更基本的drop透镜，它将单个列扔掉。
>
> - 这种简化很有用，因为这可以确保安全地重建缺失列中的值。
> - 在一般的projection有意义的情况下，可以通过按顺序组合几个drop来实现相同的效果。

### 定义

$$
v=drop\ A\ determined\ by\ (X,a)\ from\ R\ as\ S
$$

### get & putback

$$
v\nearrow (I)=I\setminus _R[S\mapsto I(R)[U-A]] \\
v\searrow (J,I)=J\setminus _S[R\mapsto M\leftarrow_{X\rightarrow A} I(R)] \\
M=(I(R)\bowtie J(S))\cup (N_+\bowtie \{\{A=a\}\}) \\
N_+=J(S)\setminus I(R)[U-A] \\
U=dom(R)
$$

- **get**函数：简单的扔掉字段A，等价于投影$U-A$
- **putback**函数：其行为表现为重建确实列中的值：
    - $I(R)\bowtie J(S)$：视图中未更改的记录，我们仍保证接收其原始值
    - $N_+\bowtie \{\{A=a\}\}$：视图中添加的记录($N_+$)首先与默认值配对
    - 最后通过使用函数依赖 $X \rightarrow A$ 的关系修订操作来覆盖上述两者

### 定型规则

> 下面的定型规则(typing rule)描绘了在怎样的限制条件下，可以保证 **drop** 透镜是表现良好的。

![](images/t-drop.jpg)

### 5.5.1 定理

![](images/theorem-5-5-1.jpg)





## 5.6 透镜组合

### get & putback

> 给定两个透镜$v$和$w$，它们的组成$(v;w)$具有以下行为的输入和输出分量：

$$
(v;w)\nearrow(I)=v\nearrow(w\nearrow(I)) \\
(v;w)\searrow(J,I)=w\searrow(v\searrow(J,w\nearrow(I)),I)
$$

- **get**函数：$I\rightarrow w\nearrow(I)\rightarrow J$
- **putback**函数：$I\leftarrow v\searrow(J,w\nearrow(I))\leftarrow J$

### 定型规则

> 组合的定型规则表明：第一个透镜的抽象域必须与第二个透镜的具体域重合

![](images/t-compose.jpg)



## 5.7 其它透镜

- 即使没有对模式的限制，我们定义视图的语言也大大弱于一般关系代数。
- 为了表达外部连接等操作，必须开发新的基本透镜。我们研究了提供广泛的灵活的外部连接版本。







# 6 相关工作

> - 视图更新问题涉及将视图的更新转换为底层数据库上的“合理”更新。
> - 视图更新问题可以分解为以下三个问题：

## 如何定义“合理的”更新转化？

虽然有很多种关于“合理更新”的定义，但普遍应用的有以下两种：

- **视图补语(更为严格)**：该补语至少包含视图中缺少的所有信息。当补语固定时，底层数据库最多存在一个更新，该更新反映了视图上的给定更新，同时保持补语未被修改 —— 即“常数补语下的更新转化”。
    - Hegner为更严格的常数补语引入了“封闭视图”
    - 当用户应该从底层数据库的存在中分离出来时，封闭世界更可取，即使代价是为用户提供更受限制的更新集
- **动态视图(更为宽松)**：所有良表现的透镜的集合与一组动态视图同构。
    - Hegner为更宽松的动态视图引入了“开放视图”
    - 当用户意识到他们“真的”在使用视图，并将其作为一种编辑底层数据库的方便的方式时，开放世界很有用

> 老师之前提到的一个问题：一个在视图上的添加(删除)转化到底层数据库，会不会包含删除(添加)
>
> Hegner形式化了合理性的附加条件，其中包括：
>
> - **更新转化的单调性(monotonicity)**：只从视图中添加记录的更新应该只转化成底层数据库的添加（同样对于删除）

## 如何处理某些更新没有合理转化的情况？

- **终止转化**：最简单的响应是让更新转化失败。
    - <u>优点</u>：逐个确定更新的合理性，一般情况下可以给出合理结果的翻译，但在罕见条件下可能会失败。
    - <u>缺点</u>：失去了离线执行视图更新的能力——我们需要具体的数据库来判断是否需要更新。
- **限制操作集**：将操作集限制为只能保证相关合理转化的操作集。
- **限制视图模式**：保证任意更新是有意义的。

## 如何处理给定更新有多个合理转化的情况？

- **限制条件过滤**：以某种方式限制合理的转化集，以便不会出现多个合理转化。

    - <u>补语限定</u>：在常数补语下，对于特定补语的视图更新，最多会有一种转化

    - <u>单调性</u>：Hegner对单调性的附加条件确保对于仅由插入/删除组成的更新，其转化是唯一的。

- **排序**：对更新的所有合理转化进行排序，并选择最小的那个转化

## 总结

本工作的关键思想是允许程序员同时描述更新策略与视图定义，通过具有足够注释的关系原语在各种合理的更新策略中进行选择。
