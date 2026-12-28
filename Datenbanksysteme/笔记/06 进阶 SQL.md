## 一. 怎样匹配、替换和汇总字符串？

| 工具 | 用法 | 讲义示例 |
| --- | --- | --- |
| **模式匹配（LIKE）** | 在 `WHERE` 中匹配字符串。`%` 匹配零个或多个任意字符，`_` 匹配恰好一个字符 | `'%Trader%'` 表示包含 Trader，`'T%'` 表示以 T 开头，`'%s'` 表示以 s 结尾，`'S_o Paulo'` 可匹配 Sao Paulo 和 São Paulo |
| **正则匹配（Regex Match）** | DuckDB 的 `REGEXP_MATCHES` 检查字符串是否含有匹配片段 | `NOT REGEXP_MATCHES(Adresse, '[0-9]+')` 找出不含数字的地址 |
| **正则替换（Regex Replace）** | DuckDB 的 `REGEXP_REPLACE` 替换匹配片段，选项 `'g'` 表示替换所有匹配 | `REGEXP_REPLACE(Adresse, '[^0-9]', '*', 'g')` 将所有非数字字符替换为星号。若要只保留数字，将替换值改为 `''` |
| **字符串聚合（String-Aggregation）** | `STRING_AGG(列, 分隔符)` 将多行字符串连接成一个值，也可以按组汇总 | `STRING_AGG("E-Mail", ', ')` 把邮箱地址拼成一份列表 |

第 4 页的替换代码用星号遮盖非数字字符。同页注释描述的“只保留数字”可以用空字符串实现。 [DuckDB 正则表达式](https://duckdb.org/docs/current/sql/functions/regular_expressions)

## 二. 怎样把行转成列？

**透视（Pivotierung）** 把某列的不同值展开成结果列，再按分组计算单元格。例如按国家汇总城市人口，把 `Jahr` 中的 2000、2010、2020 展开成三个结果列。美国 2000 年一列的值为 Seattle 的 564 加上 New York City 的 8015，即 8579。反向把多个列转成行称为 **逆透视（UNPIVOT）**。

| 写法 | 如何工作 |
| --- | --- |
| **条件聚合（FILTER）** | `SUM(Bevoelkerung) FILTER (WHERE Jahr = 2000)` 只把满足年份条件的行送入这一项聚合。同一查询中的其他聚合可使用不同条件 |
| **条件表达式（CASE WHEN）** | `SUM(CASE WHEN Jahr = 2000 THEN Bevoelkerung END)` 将其他年份映射为 `NULL`，由 `SUM` 忽略 |
| **DuckDB PIVOT** | `PIVOT Staedte ON Jahr USING SUM(Bevoelkerung) GROUP BY Land`。`ON` 决定新列，`USING` 决定计算规则，`GROUP BY` 决定结果的行 |

```sql
SELECT Land,
       SUM(Bevoelkerung) FILTER (WHERE Jahr = 2000) AS "2000",
       SUM(Bevoelkerung) FILTER (WHERE Jahr = 2010) AS "2010",
       SUM(Bevoelkerung) FILTER (WHERE Jahr = 2020) AS "2020"
FROM Staedte
GROUP BY Land;
```

`FILTER` 只作用于它修饰的聚合，`WHERE` 会先筛掉整个查询的输入行。数据库方言决定可用的透视写法。 [DuckDB PIVOT](https://duckdb.org/docs/current/sql/statements/pivot) · [DuckDB UNPIVOT](https://duckdb.org/docs/current/sql/statements/unpivot)

## 三. 怎样用 CTE 和视图拆分复杂查询？

| 特性 | **公用表表达式（Common Table Expression，CTE）** | **视图（Sicht／View）** |
| --- | --- | --- |
| 定义 | `WITH 名称 [(列名列表)] AS (查询)` | `CREATE VIEW 名称 AS 查询` |
| 作用域 | 在当前 SQL 语句内有效，可以在同一语句中多次引用 | 定义保存在数据库中，可以在多条语句中引用 |
| 常见用途 | 给中间结果命名。可定义多个 CTE，后续 CTE 可引用前面定义的 CTE，也可嵌套 | 复用查询逻辑、封装底层表结构，也可通过权限向用户开放指定数据 |
| 执行方式 | 是否内联或物化由数据库和查询决定 | 普通视图保存查询定义，具体优化方式因数据库而异 |

讲义用 `WITH AVERAGE(AvgPrice) AS (...)` 给平均价格命名，用于筛选价格在均价上下 10% 内的产品。下例把“先按客户汇总消费，再取前五名”拆成两个容易阅读的步骤。

```sql
WITH CustomerTotalSpending AS (
    SELECT K.K_ID, K.Name, SUM(B.Gesamtbetrag) AS Gesamtbetrag
    FROM KUNDEN K
    JOIN BESTELLUNGEN B ON B.K_ID = K.K_ID
    GROUP BY K.K_ID, K.Name
)
SELECT K_ID, Name, Gesamtbetrag
FROM CustomerTotalSpending
ORDER BY Gesamtbetrag DESC, K_ID
LIMIT 5;
```

若订单、客户及供应商的连接结果需要反复查询，可以用 `CREATE VIEW OrderDetailsView AS ...` 保存定义，再通过 `SELECT ... FROM OrderDetailsView` 添加金额筛选或排序。 [PostgreSQL 的 WITH 查询](https://www.postgresql.org/docs/14/queries-with.html)

## 四. 怎样写递归查询并保证它结束？

**递归查询（rekursive Anfrage）** 适合查物料清单、树形分类和图上的可达性（transitiver Abschluss）。`WITH RECURSIVE` 先运行 **初始项（Initialisierung）**，再让 **递归项（Rekursionsschritt）** 用上一轮的结果产生下一批行。没有新行进入下一轮时结束。外层查询读取递归结果。

- **已知最大步数** 时，可用多个自连接和 `UNION` 分别列举 1、2、3 段航程。递归 CTE 可用一个表达式重复扩展路线。也可在每轮随状态累加总飞行时间。
- **斐波那契序列** 从状态 `(0, 1)` 出发，每轮从 `(a, b)` 变到 `(b, a + b)`。讲义用 `b < 100` 限制继续递推，并输出每个状态的第一列。

```sql
WITH RECURSIVE Trip(Abflug, Ankunft, Umstiege) AS (
    SELECT Abflug, Ankunft, 0
    FROM Fluege
    WHERE Abflug = 'FRA'
    UNION ALL
    SELECT T.Abflug, F.Ankunft, T.Umstiege + 1
    FROM Trip T
    JOIN Fluege F ON F.Abflug = T.Ankunft
    WHERE T.Umstiege < 2
)
SELECT DISTINCT Abflug, Ankunft, Umstiege
FROM Trip;
```

直达航班算 0 次中转，最多 2 次中转即最多 3 段航程。加入 `HNL → LHR` 后会形成环，所以还要考虑 **递归的有限性（Endlichkeit der Berechnung）**。

| 方法 | 如何停止扩展 |
| --- | --- |
| **限制深度（Rekursionstiefe）** | 给每条路径记录步数，达到上限后停止扩展该路径 |
| **检测环（Zykluserkennung）** | 记录当前路径，只加入路径中未出现的节点。DuckDB 例子用 `node2id <> ALL(path)` 检查，用 `array_append` 追加 |
| **CYCLE 子句** | 如 PostgreSQL 14 的 `CYCLE Ankunft SET FoundCycle USING cycle_path`。按所选列检查路径，标记闭环行、记录路径，并停止沿闭环行扩展。若输出只需无环行，可加 `WHERE NOT FoundCycle` |
| **递归阶段去重** | `UNION` 按完整结果行去重，在只存有限个节点或可达对时可帮助终止。若状态还包含不断变化的深度或时间，须另外设计终止条件。外层 `SELECT DISTINCT` 只对输出去重 |

- **树遍历（Baumtraversierung）** 从 `subclassof IS NULL` 的根出发，通过父子 ID 连接。每到子节点用 `list_prepend` 将它放在路径开头，例如得到 `[Oasis, Rock, Music, Art]`。
- **图遍历（Graphtraversierung）** 每轮沿边扩展当前终点。枚举简单路径时检查当前路径中是否已访问该节点。找 **无权最短路径** 时按边数逐层扩展，跳过已被更短路径到达的节点。最终的 `ORDER BY length(path)` 负责排列输出。 [DuckDB 递归 CTE](https://duckdb.org/docs/sql/query_syntax/with) · [PostgreSQL 递归、搜索顺序与环检测](https://www.postgresql.org/docs/14/queries-with.html)

## 五. 怎样用窗口函数做排名、累计和邻行比较？

**窗口函数（Fensterfunktion）** 为每个输入行计算一个结果值，保留输入行的粒度。带 `GROUP BY` 的聚合为每组生成一行。窗口函数通过 `OVER (...)` 指定计算所用的行。

| `OVER` 的组成 | 决定什么 |
| --- | --- |
| `PARTITION BY` | 按地区等键拆成独立分区。省略时，全部输入行属于同一分区 |
| `ORDER BY` | 决定分区内的计算顺序和同排序值的行组（Peer-Gruppe）。查询最终的展示顺序由外层 `ORDER BY` 决定 |
| **窗口框架（Fensterrahmen／Frame）** | 按当前行划定参与计算的子集，边界不会跨出分区。典型写法为 `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` |
| `WINDOW` | 为反复使用的窗口取名，例如 `WINDOW w AS (PARTITION BY region ORDER BY datum)`，然后写 `SUM(amount) OVER w` |

| 框架类型 | 偏移量怎样计算？ | `CURRENT ROW` 作为边界时 |
| --- | --- | --- |
| **ROWS** | 按排序后的位置数行 | 以当前这一行作为边界 |
| **RANGE** | 按排序值的距离计算。日期排序可用时间间隔，例如 `INTERVAL '1 day'` | 以同排序值组的第一行或最后一行作为起点或终点 |
| **GROUPS** | 以排序值相同的行组成一个组，按组数计算距离 | 以当前同排序值组的第一行或最后一行作为起点或终点 |

- **常用边界** 有 `UNBOUNDED PRECEDING`（分区开头）、`UNBOUNDED FOLLOWING`（分区末尾）、`CURRENT ROW`（当前位置）和 `n PRECEDING`／`n FOLLOWING`（向前／向后偏移）。可以用 `BETWEEN ... AND ...` 给出两个边界，也可只给起点，此时终点默认为 `CURRENT ROW`。
- **默认框架**。聚合窗口写 `OVER ()` 时覆盖全部输入行，只有 `PARTITION BY` 时覆盖当前分区。加了窗口 `ORDER BY` 且省略框架时，默认从分区开头累计到当前行所在同值组的末尾，相当于 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`。要逐行稳定累计，用 `ROWS` 并给并列日期加唯一排序键。 [PostgreSQL 窗口语法与框架](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
- **用讲义数据比较**。12 月 1 日有 100、150 两笔。按日期的默认累计让两行都得到 250，按 `ROWS` 且先排 100 则依次得到 100、250。12 月 12 日只有 700，前后 1 天的 `RANGE` 得到 700，前后 1 个同值组的 `GROUPS` 还纳入前一个有记录的日期 12 月 4 日的 300，合计 1000。

| 函数类型 | 常见用法 |
| --- | --- |
| **聚合函数** | `SUM`、`MAX`、`COUNT` 加 `OVER` 可做按地区累计或跨若干行的滑动汇总 |
| **排名函数** | `RANK` 并列后跳号，`DENSE_RANK` 并列后连续编号，`ROW_NUMBER` 逐行编号。并列时排名分别可能是 `1, 1, 3`、`1, 1, 2` 和 `1, 2, 3` |
| **取值函数** | `LAG`、`LEAD` 读取分区中的前一行或后一行，`FIRST_VALUE` 读取当前框架的首值。比较前一条记录的金额时，可先计算 `LAG(amount)`，再在外层用 `CASE` 分类 |

地区内取前两笔销售时，在 CTE 中按金额降序编号，再由外层筛选。当前查询块的 `WHERE` 先于窗口函数处理，因此筛选窗口结果需要在外层完成。若要按地区和日期分别排名，将分区键改为 `region, datum`。

```sql
WITH ranked_sales AS (
    SELECT datum, region, amount,
           ROW_NUMBER() OVER (
               PARTITION BY region
               ORDER BY amount DESC, sale_id
           ) AS row_num
    FROM sales
)
SELECT datum, region, amount
FROM ranked_sales
WHERE row_num <= 2
ORDER BY region, row_num;
```

第 52 页的题意是销售额最高优先，排名可写成 `RANK() OVER (PARTITION BY region, datum ORDER BY amount DESC)`。上面的前两名例子引入 `sale_id` 打破金额并列。第 56 页的 `LAG` 取前一条记录。若要比较前一个日历日，可先按日汇总，并核对是否有缺失日期。

按幻灯片右下角页码，第 3–5 页讲字符串，第 6–9 页讲透视，第 10–15 页讲 CTE 与视图，第 16–29 页讲递归及树和图遍历，第 30–58 页讲窗口函数。末页另外点到 `LATERAL JOIN`、行模式匹配和图查询。 [讲义 6 · Fortgeschrittenes SQL](../讲义/kapitel-6-with-animations.pdf)
