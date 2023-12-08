# Test-Case

## test-case-1

```plsql
-- sch(A1)=A11,A12,A13,A14,A15,A16,B11
-- sch(A2)=A21,A22,A23,A24,A25,A26,B21
-- sch(B)= B01,B02,B03,B04
-- sch(C)=GH,XM,GJ
SELECT
  A1.A11 AS GH, /*工号*/
  A1.A12 AS XM, /*姓名*/
  A1.A13 AS GJ, /*国籍*/
FROM
  A1 /*在职人员基本信息*/
  JOIN B /*机构基本情况*/
  ON A1.B11 = B.B01
  AND B.B02 <= '#{ETL_DT}'
  AND B.B03 > '#{ETL_DT}'
WHERE
  LENGTH (NVL (A1.A11, '')) > 0 /*员工编号有值的数据*/
  AND A1.A14 <= '#{ETL_DT}'
  AND A1.A15 > '#{ETL_DT}'

UNION ALL --从减员人员基本信息表中获取除了状态为'非正常在岗'的人员信息

SELECT
  A2.A21 AS GH, /*工号*/
  A2.A22 AS XM,/*姓名*/
  A2.A23 AS GJ, /*国籍*/
FROM
  A2
  JOIN B /*机构基本情况*/
  ON A2.B21 = B.B01
  AND B.B02 <= '#{ETL_DT}'
  AND B.B03 > '#{ETL_DT}'
WHERE
  LENGTH (NVL (A2.A21, '')) > 0 /*员工编号有值的数据*/
  AND A2.A24 <= '#{ETL_DT}'
  AND A2.A25 > '#{ETL_DT}'
  AND A2.A26 <> '0101';
```

<div>

$$
E=\Pi_{A11,A12,A13}(\sigma_{selection1}(\sigma_{selection2}(A1\bowtie B)))\cup\Pi_{A21,A22,A23}(\sigma_{selection3}(\sigma_{selection4}(A2\bowtie B)))
$$

</div>

```plsql
-- selection1=
LENGTH(NVL(A1.A11,'')) > 0
AND A1.A14 <= '#{ETL_DT}'
AND A1.A15 > '#{ETL_DT}'
-- selection2=
A1.B11 = B.B01
AND B.B02 <= '#{ETL_DT}'
AND B.B03 > '#{ETL_DT}'
-- selection3=
LENGTH(NVL(A2.A21,'')) > 0
AND A2.A24 <= '#{ETL_DT}'
AND A2.A25 > '#{ETL_DT}'
AND A2.A26 <> '0101';
-- selection4=
A2.B21 = B.B01
AND B.B02 <= '#{ETL_DT}'
AND B.B03 > '#{ETL_DT}'
```

> 假设执行结果是$\mathcal{P}=\{[(gh,xm,gj),\top]\}$ ，推导过程如下：

<div>

$$
\begin{align}
& \widetilde{E}(\mathcal{P})    \\\\\\
& =\widetilde{E_1}(\mathcal{P})\diamond \widetilde{E_2}(\mathcal{P})       \\\\\\
& E_1=\Pi_{A11,A12,A13}(\sigma_{selection1}(\sigma_{selection2}(A1\bowtie B)))   \\\\\\
& E_2=\Pi_{A21,A22,A23}(\sigma_{selection3}(\sigma_{selection4}(A2\bowtie B)))   \\\\\\
\\\\\\

& =\widetilde{E_3}(Ext(\mathcal{P},sch(E_3)))\diamond\widetilde{E_4}(Ext(\mathcal{P},sch(E_4)))   \\\\\\
& =\widetilde{E_3}([tuple_3,\top]) \diamond \widetilde{E_4}([tuple_4,\top])   \\\\\\
& E_3=\sigma_{selection1}(\sigma_{selection2}(A1\bowtie B))   \\\\\\
& E_4=\sigma_{selection3}(\sigma_{selection4}(A2\bowtie B))   \\\\\\
& sch(E_3)=A11,A12,A13,A14,A15,A16,B11,B01,B02,B03,B04    \\\\\\
& sch(E_4)=A21,A22,A23,A24,A25,A26,B21,B01,B02,B03,B04    \\\\\\
& tuple_3=(gh,xm,gj,A14,A15,A16,B11,B01,B02,B03,B04)   \\\\\\
& tuple_4=(gh,xm,gj,A24,A25,A26,B21,B01,B02,B03,B04)   \\\\\\
\\\\\\

& =\widetilde{E_5}([tuple_3,\top \wedge selection1])\diamond \widetilde{E_6}([tuple_4,\top \wedge selection3])   \\\\\\
& E_5=\sigma_{selection2}(A1\bowtie B)    \\\\\\
& E_6=\sigma_{selection4}(A2\bowtie B)  \\\\\\
\\\\\\

& =\widetilde{E_7}([tuple_3,\top \wedge selection1 \wedge selection2]) \diamond \widetilde{E_8}([tuple_4,\top \wedge selection3 \wedge condtion4])   \\\\\\
& E_7=A1\bowtie B    \\\\\\
& E_8=A2\bowtie B    \\\\\\
\\\\\\

& =\{\widetilde{A1}(Proj(\mathcal{P}_1, sch(A1))) \odot \widetilde{B}(Proj(\mathcal{P}_1, sch(B)))\}      \\\\\\
& \diamond \{\widetilde{A2}(Proj(\mathcal{P}_2, sch(A2))) \odot \widetilde{B}(Proj(\mathcal{P}_2, sch(B)))\} 	  \\\\\\
& \mathcal{P}_1=[tuple_3,selection1 \wedge selection2]    \\\\\\
& \mathcal{P}_2=[tuple_4,selection3 \wedge condtion4]    \\\\\\
\\

& =\{\widetilde{A1}([(gh,xm,gj,A14,A15,A16,B11),selection1 \wedge selection2]) \odot \widetilde{B}([(B01,B02,B03,B04),selection1 \wedge selection2])\}      \\\\\\
& \diamond \{\widetilde{A2}([(gh,xm,gj,A24,A25,A26,B21),selection3 \wedge selection4]) \odot \widetilde{B}([(B01,B02,B03,B04),selection3 \wedge selection4])\} 	  \\\\\\
\\\\\\

& =\{[(gh,xm,gj,A14,A15,A16,B11),selection1 \wedge selection2],       \\\\\\
& [(B01,B02,B03,B04),selection1 \wedge selection2],      \\\\\\
& [(gh,xm,gj,A24,A25,A26,B21),selection3 \wedge selection4],         \\\\\\
& [(B01,B02,B03,B04),selection3 \wedge selection4]\}
\end{align}
$$

</div>

```plsql
-- A1
SELECT
  A11,
  A12,
  A13
FROM
  A1
WHERE
  A1.A11 = gh
  AND A1.A12 = xm
  AND A1.A13 = gj

  AND LENGTH(NVL(A1.A11,'')) > 0
  AND A1.A14 <= '#{ETL_DT}'
  AND A1.A15 > '#{ETL_DT}'

  AND A1.B11 = B.B01
  AND B.B02 <= '#{ETL_DT}'
  AND B.B03 > '#{ETL_DT}'

-- A2
SELECT
  A21,
  A22,
  A23
FROM
  A2
WHERE
  A2.A21 = gh
  AND A2.A22 = xm
  AND A2.A23 = gj

  AND LENGTH(NVL(A2.A21,'')) > 0
  AND A2.A24 <= '#{ETL_DT}'
  AND A2.A25 > '#{ETL_DT}'
  AND A2.A26 <> '0101';

  AND A2.B21 = B.B01
  AND B.B02 <= '#{ETL_DT}'
  AND B.B03 > '#{ETL_DT}'
```
