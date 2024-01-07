# Test-Case

## test-case-0

### Relation

- employee relation —— **emp** : \<Ename, Pname\>

  - | Ename | Pname |
    | :---: | :---: |
    | John  |   P   |

- department relation —— **dept** : \<Ename, Dname\>

  - | Ename | Dname |
    | :---: | :---: |
    | John  |   M   |

### View

v，是如下表达式 E 的视图：

- $E=\Pi_{Ename,Dname}(\sigma_{Pname=P}(Emp\bowtie Dept))$

  - | Ename | Dname |
    | :---: | :---: |
    | John  |   M   |

### Insert View Update

> $Ins(\langle Mary,CS\rangle,E)$

- **Inverse Image**: $Inv(\langle Mary,CS\rangle,E)=\{([\langle Mary,Pname\rangle,Pname=P],[\langle Mary,CS\rangle,\top])\}$
- $|Inv(\langle Mary,E\rangle,E)|=1$：满足 Insert 的强确定性。
- **Translation**:
  - $T=ins((\{\langle Ename=Mary,Pname=P\rangle\},emp),(\{\langle Ename=Mary,Dname=CS\rangle\},dept))$

### Delete View Update

> $Del(\langle John,M\rangle,E)$
>

- **Inverse Image**:

  - $Inv(\langle John,M\rangle,E)=\{([\langle John,Pname\rangle,Pname=P],[\langle John,M\rangle,\top])\}$

- 不满足 Delete 的强确定性，实际上有以下三种**Translation**：

  - $T=del((\langle John,P\rangle,Emp),(\emptyset,Dept))$
  - $T'=del((\emptyset,Emp),(\langle John,M\rangle,Dept))$
  - $T''=del((\langle John,P\rangle,Emp),(\langle John,M\rangle,Dept))$，由于$T''$不是 minimal change，故不考虑。

- **Translation**: 算法得到其中一种：

  - $T=del((\{\langle Ename=John,Pname=P\rangle\},emp),(\emptyset,dept))$

## test-case-1

### Relation

- **R1** : \<A,B\>

  - |  A  |  B  |
    | :-: | :-: |
    |  a  |  b  |
    |  a  | b’  |

- **R2** : \<B,C\>

  - |  B  |  C  |
    | :-: | :-: |
    |  b  |  c  |
    | b’  |  c  |

- **R3** : \<A,C\>

  - |  A  |  C  |
    | :-: | :-: |
    | a’  | c’  |

### View

v，是如下表达式 E 的视图：

- $E=\Pi_{AC}(\sigma_{B\ge b}(R_1\bowtie R_2))\cup \Pi_{AC}(R_3)$

  - |  A  |  C  |
    | :-: | :-: |
    |  a  |  c  |
    | a’  | c’  |

### Insert View Update

> $Ins(a,c,E)$

- **Inverse Image**：

    - 论文中的结果是在线的(与数据库状态相关)：$Inv(ac,E)=\{(ab,bc,\epsilon),(ab',b'c,\epsilon),(\epsilon,\epsilon,ac)\}$

    - 实际上的结果是离线的(与数据库状态无关)：$Inv(ac,E)=\{([aB,B\geq b],[Bc,B\geq b],\epsilon),(\epsilon,\epsilon,[ac,\top])\}$

- 不满足 Insert 的强确定性，$|Inv|=2$
- **Translation**：算法得到其中一种：
    - $T=ins((\{[aB,B\geq b]\},r_1),([Bc,B\geq b],r_2),(\emptyset,r_3))$
    - 但这不是最小变化，和论文中期望的不符
    - 并且和Delete相比，Insert还存在一个问题就是B的值无法确定



### Delete View Update

> $Del(ac,E)$

- **Inverse Image**：
  - 论文中的结果是在线的(与数据库状态相关)：$Inv(ac,E)=\{(ab,bc,\epsilon),(ab',b'c,\epsilon),(\epsilon,\epsilon,ac)\}$
  - 实际上的结果是离线的(与数据库状态无关)：$Inv(ac,E)=\{([aB,B\geq b],[Bc,B\geq b],\epsilon),(\epsilon,\epsilon,[ac,\top])\}$
- 不满足 Delete 的强确定性，有多个**Translation**，例如：
  - $T=del((\{ab\},r_1),(\{b'c\},r_2),(\{ac\},r3))$
  - $T=del((\{ab,ab'\},r_1),(\emptyset,r_2),(\{ac\},r_3))$
- **Translation**: 算法得到其中一种：
  - $T=del((\{[aB,B\geq b]\},r_1),(\emptyset,r_2),(\{ac\},r_3))$
