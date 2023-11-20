# 1. 目前的整体框架

<img src="images/structure.png" alt="structure" style="zoom: 67%;" />



# 2. Graph 优化

1. 区分表和列(颜色和箭头格式)
2. 原样获取文本，避免粘连

- [![PE5_YGB](images/PE5_YGB.png)](./images/PE5_YGB.png)

- [![PE5_YGB4](images/PE5_YGB4.png)](./images/PE5_YGB4.png)



# 3. Visitor的进展

## 3.1 整体进度

<img src="images/progress4.png" style="zoom:90%;" />

## 3.2 表

- create
- merge
- from muti-tables
- order by
- group by

## 3.3 列

- select \*
- select table.\*

## 3.4 数据





# 4. ER Diagram in Sql

> Peter Pin-Shan Chen于1975年发表《The Entity-Relationship Model-Toward a Unified View of Data》，介绍了实体-关系模型（Entity-Relationship Model）在数据领域的应用。文章首先讨论了信息检索请求基于实体-关系模型的情况，然后详细介绍了实体和关系的组织方式以及与之相关的信息结构。接着，文章对当前的三种主要数据模型进行了比较，分析了它们各自的优点和不足，并提出了实体-关系模型作为三种模型的综合的解决方案。最后，文章介绍了使用实体-关系模型进行数据库设计的方法和步骤。
>
> —— AI辅读

## 4.1 相关产品

- SSMS Diagram tool

- dbForge Studio’s SQL Designer

## 4.2 特性

1. Database Diagram Visualization Tools
2. Tracking logical relations between tables
3. Creating and editing database objects on a diagram

<img src="images/QV-and-VQL.jpg" alt="QV-and-VQL" style="zoom: 80%;" />



# 5. bug

希望的图是： case -> SFGG ; case -> NBJGH

```plsql
  --有bug
  CASE
    WHEN A.A01AN IN ('01', '02', '03', '04', '05', '06', '07', '09') THEN '是'
    ELSE '否'
  END SFGG,
  --没bug
  CASE
    WHEN A.B0110 = '0101' THEN B.B010A
    ELSE B.B01AA
  END AS NBJGH,
```

```ex
select_list_elements
    : tableview_name '.' ASTERISK
    | expression column_alias?
    ;

column_alias
    : AS? (identifier | quoted_string)
    | AS
    ;

// expression -> ... -> simple_case_statement
simple_case_statement
    : label_name? ck1=CASE expression simple_case_when_part+  case_else_part? END CASE? label_name?
    ;
```

> 由于antlr对于二义性匹配采用左优先，即前面匹配上了就直接采用。
>
> - SFGG -> lable_name
>
> - NBJGH -> column_alias

这块也是头疼了好一阵：

- 改Visitor吧，属于将错就错，因为语法文件就匹配错了，而且也很不好改
- 改语法文件吧，不敢。。。
- 最后采用暴力方式，改sql文件。(寄希望于写sql写的规范点。。。。)
