# 修修补补

## procedure生成

针对每一个源表，生成一个procedure，其参数是tuple



## table alias优化

- 将表别名的映射关系抽象成 TableAlias 类，并交给Tools工具箱管理
- 之前不支持表别名，会将条件中的表别名识别为不是该表，从而发生错误的消除
- 目前通过 TableAlias 可以进行正确识别



## Simplifier

增加了重复律的简化：B AND/OR B -> B