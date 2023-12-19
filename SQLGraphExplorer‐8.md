# Simplifier

> 使用antlr4匹配各种布尔代数公式，简化并转换成SOP格式

1. **简化布尔代数**：(B=b AND B=b) -> (B=b)
2. **理论需要**：上次说的模糊之处，selection 的运算需要将过滤条件标准化成 sop
3. **冗余过滤**：无关项置为TRUE

# Spliter

> 使用antlr4匹配SOP格式，并进行切分





# CKTuples -> Sql

## CKTuples -> RA

> 简单地实现了一下，举个例子：

- **CKTuples**: $[(ax_B,x_Bc),x_B=b]$

- **RA**: $\Pi_{A,B}(\sigma_{A=a\ AND\ B=b}(R1))$ ; $\Pi_{A,B}(\sigma_{B=b\ AND\ C=c}(R2))$

## RA -> Sql

> 之前给的RA，是用旧的antlr来写的？我想稍微改造一下，具体讲可以不用连接数据库，直接实现relational algebra -> sql，但没成功，于是我想找个相似工具，于是找到了这个：

### [JITRAX](https://github.com/tteguayco/JITRAX)

- JITRAX(Java Interpretation Tool for Relational Algebra Expressions, 关系代数表达式的Java解释工具)是一个用Java编写的关系代数的解释器，旨在改善那些开始学习关系数据库的学生的学习过程。

- JITRAX没有在关系代数中实现任何查询引擎。为了可视化查询的结果，使用了一种更巧妙的技术：将用关系代数编写的表达式转换为SQL中的等价表达式，并在PostgreSQL管理系统上运行后者。这不是很棒吗？

- 该工具是拉古纳大学Tguayco Gutiérrez González在JesúS M.Jorge Santiso指导下在拉古纳大学研究生工作中开发的。
- 支持关系代数的下列运算符：projection、selection、union、diff、intersection、cartesian production、division。

![JITRAX.png](./images/JITRAX.png)

1. 它使用antlr4来解析Relational Algebra语法，并将其转换为sql语句。
2. 上面这部分被称为Realtional Algebra Interpreter，是我需要的，它是一个独立的模块，可以直接摘下来用。
3. 于是我将其摘下来，并进行了一些魔改后，放入Tools工具箱中。



### 修改后的简略介绍

```python
ra
│  CustomErrorListener.java		#ErrorListener
│  RelationalAlgebraInterpreter.java	#RA -> Sql，是一个Wrapper，封装了相关方法
│
├─adt	# DataBase的模拟
│      Attribute.java
│      Database.java
│      DataType.java
│      Datum.java
│      Query.java
│      Row.java
│      Table.java
│
└─grammar
        PreprocessingEvalVisitor.java		#将RA进行预处理
        RelationalAlgebra.g4			   #RA语法文件
        RelationalAlgebra.interp
        RelationalAlgebra.tokens
        RelationalAlgebraBaseListener.java
        RelationalAlgebraBaseVisitor.java
        RelationalAlgebraEvalVisitor.java	#执行RA -> Sql的具体转换
        RelationalAlgebraLexer.interp
        RelationalAlgebraLexer.java
        RelationalAlgebraLexer.tokens
        RelationalAlgebraListener.java
        RelationalAlgebraParser.java
        RelationalAlgebraVisitor.java
```



### Example

输入的Relational Algebra：

```ra
PROJECT [Course, Section] (
	Course *
	(PROJECT [InstructorID] (
		SELECT [name = "Bailes"] (
			(Instructor))))
);
```

执行转换的Java代码

```java
String ra = "PROJECT [Course, Section] (Course * (PROJECT [InstructorID] (SELECT [name = \"Bailes\"] ((Instructor)))));";
String sql = "SELECT Course, Section FROM Course NATURAL JOIN ((SELECT InstructorID FROM Instructor WHERE (name = 'Bailes'))) AS q1;";

RelationalAlgebraInterpreter interpreter = new RelationalAlgebraInterpreter(new Database("defaultDatabase"));
Assert.assertEquals(sql, interpreter.translate(ra));
```

得到的Sql结果：

```sql
SELECT Course, Section FROM Course NATURAL JOIN ((SELECT InstructorID FROM Instructor WHERE (name = 'Bailes'))) AS q1;
```





# Sql -> Expression

> 在原来的框架中加入了Expression生成过程。







# Test-Case

> 目前跑通所有 **(Sql -> Expression -> inverse() -> CKTuples -> RA -> Sql)** 的Test-Case:

## test-case-0

**输入：**

```sql
create table R1 
	A VARCHAR2(255),
	B VARCHAR2(255)
) tablespace USERS pctfree 10 initrans 1 maxtrans 255 storage (
    initial 64K next 1M minextents 1 maxextents unlimited\n
);
create table R2
	B VARCHAR2(255),
	C VARCHAR2(255)
) tablespace USERS pctfree 10 initrans 1 maxtrans 255 storage (
    initial 64K next 1M minextents 1 maxextents unlimited\n
);
create table R3
	A VARCHAR2(255),
	C VARCHAR2(255)
) tablespace USERS pctfree 10 initrans 1 maxtrans 255 storage (
    initial 64K next 1M minextents 1 maxextents unlimited\n
);

SELECT A,C FROM R1 JOIN R2 WHERE B=b;
```

**输出：**

```sql
SELECT R1.A, R1.B FROM R1 WHERE (R1.A = R3.A) AND (B = b);
SELECT R2.C, R2.B FROM R2 WHERE (R2.C = R3.C) AND (B = b);
```

