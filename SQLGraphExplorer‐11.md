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

> $Ins(<Mary,CS>,E)$

- **Inverse Image**: $Inv(<Mary,CS>,E)=\{([<Mary,Pname>,Pname=P],[<Mary,CS>,\top])\}$
- $|Inv(<Mary,E>,E)|=1$：满足Insert的强确定性。
- **Translation**: 
    - $T=ins((\{<Ename=Mary,Pname=P>\},emp),(\{Ename=Mary,Dname=CS\},dept))$

### Delete View Update

> $Del(<John,M>,E)$

- **Inverse Image**: 
    - $Inv(<John,M>,E)=\{([<John,Pname>,Pname=P],[<John,M>,\top])\}$

- 不满足Delete的强确定性，实际上有以下三种**Translation**：
    - $T=del((<John,P>,Emp),(\emptyset,Dept))$
    - $T'=del((\emptyset,Emp),(<John,M>,Dept))$
    - $T''=del((<John,P>,Emp),(<John,M>,Dept))$，由于$T''$不是 minimal change，故不考虑。
- **Translation**: 算法得到其中一种：
    - $T=del((\{<Ename=John,Pname=P>\},emp),(\emptyset,dept))$



## test-case-1

### Relation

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

### View

v，是如下表达式 E 的视图：

- $E=\Pi_{AC}(\sigma_{B\ge b}(R_1\bowtie R_2))\cup \Pi_{AC}(R_3)$

    - |  A   |  C   |
      | :--: | :--: |
      |  a   |  c   |
      |  a’  |  c’  |

### Delete View Update

> $Del(ac,E)$

- **Inverse Image**：
    - 论文中的结果是在线的(与数据库状态相关)：$Inv(ac,E)=\{(ab,bc,\epsilon),(ab',b'c,\epsilon),(\epsilon,\epsilon,ac)\}$
    - 实际上的结果是离线的(与数据库状态无关)：$Inv(ac,E)=\{([aB,B\geq b],[Bc,B\geq b],\epsilon),(\epsilon,\epsilon,[ac,\top])\}$
- 不满足Delete的强确定性，有多个**Translation**，例如：
    - $T=del((\{ab\},r_1),(\{b'c\},r_2),(\{ac\},r3))$
    - $T=del((\{ab,ab'\},r_1),(\emptyset,r_2),(\{ac\},r_3))$
- **Translation**: 算法得到其中一种：
    - $T=del((\{[aB,B\geq b]\},r_1),(\emptyset,r_2),(\{ac\},r_3))$





