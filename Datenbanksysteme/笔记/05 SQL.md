## 一. 怎样用 SQL 读取和筛选数据？

**SQL** 源于 IBM Research 的 SQUARE 和 SEQUEL，由 Don Chamberlin 与 Ray Boyce 等人开发。它以关系运算为基础，默认保留重复行，因此普通查询结果是元组的 **多重集（Tupel-Multimenge）**。

从 SQL-86 的首个 ANSI 标准到 SQL-92 的修订，之后的标准逐步加入递归查询、窗口函数、XML／XQuery、`MERGE`、时态数据、行模式识别、JSON、多维数组及属性图查询。具体功能和语法取决于数据库方言。

讲义的例库包括 `KUNDEN`（客户）、`LIEFERANTEN`（供应商）、`PRODUKTE`（产品）、`BESTELLUNGEN`（订单）和 `ANGEBOTE`（报价）。订单通过 `K_ID`、`L_ID` 关联客户和供应商，报价通过 `L_ID`、`P_ID` 关联供应商和产品。

| 子句 | 对应运算 | 用法 |
| --- | --- | --- |
| `SELECT` | **投影（Projektion）** | 指定输出列，`*` 输出所有列，`K.*` 输出别名 `K` 对应的所有列。也可输出常量、算术表达式或函数结果，用 `AS` 给输出列命名 |
| `FROM` | **数据来源或笛卡尔积** | `FROM R, S` 先定义两表行的所有组合。用表别名和限定列名区分同名列，例如 `K.Telefon` 和 `L.Telefon` |
| `WHERE` | **选择（Selektion）** | 按比较条件筛行。可用 `=`、`<>`、`<`、`<=`、`>`、`>=`，并用 `AND`、`OR`、`NOT` 组合 |
| `DISTINCT` | **去重** | `SELECT DISTINCT` 按整组输出列去重。例如 `SELECT DISTINCT Land FROM KUNDEN` 得到不同的客户所在国家 |

例如 `CAST(REPLACE(Telefon, '-', '') AS BIGINT) AS Nummer` 先用 `REPLACE` 删除连字符，再用 `CAST` 转换类型，最后给结果列起名。

**`NULL` 与三值逻辑（dreiwertige Logik）**。`NULL` 表示未知、缺失或不适用，列可用 `NOT NULL` 禁止空值。普通算术和比较遇到 `NULL` 通常得到 `NULL`，检查空值用 `IS NULL` 或 `IS NOT NULL`。`WHERE` 只保留条件为 `TRUE` 的行，`FALSE` 和 `UNKNOWN` 都会被过滤。`NOT UNKNOWN` 仍是 `UNKNOWN`，`FALSE AND UNKNOWN` 为假，`TRUE OR UNKNOWN` 为真。 [PostgreSQL 逻辑运算符](https://www.postgresql.org/docs/current/functions-logical.html)

## 二. 怎样连接表、合并查询结果并排序？

| 连接写法 | 结果 |
| --- | --- |
| `JOIN ... ON 条件` | 按显式条件匹配，普通 `JOIN` 是内连接，只保留匹配成功的组合 |
| `JOIN ... USING (L_ID)` | 按两侧的 `L_ID` 等值匹配，输出中的连接列合为一列 |
| `NATURAL JOIN` | 自动按所有同名列等值匹配。没有同名列时得到笛卡尔积 |
| `LEFT JOIN`／`RIGHT JOIN` | 保留左侧／右侧未匹配的行，另一侧用 `NULL` 补齐 |
| `FULL OUTER JOIN` | 保留两侧未匹配的行。可以用左连接加上反向左连接中未匹配的右行，再用 `UNION ALL` 合并 |
| **自连接（Self-Join）** | 同一张表用两个别名。例如找同城客户对，用 `K1.Stadt = K2.Stadt AND K1.K_ID < K2.K_ID` 避免与自己配对及反向重复 |

也可以写 `FROM R, S WHERE R.id = S.id` 表达内连接。外连接中，`ON` 决定哪些行匹配，`WHERE` 在补齐 `NULL` 后筛选结果。例如要保留没有供应商的订单，可用 `BESTELLUNGEN B LEFT JOIN LIEFERANTEN L ON B.L_ID = L.L_ID`。模拟客户与订单的全外连接时，反向左连接可用 `WHERE K.K_ID IS NULL` 只取无匹配客户的订单，因为 `K.K_ID` 是非空主键。

**集合运算（Mengenoperationen）** 接收两个查询结果，要求列数相同、按位置对应的列类型兼容。对应的列名可以不同，比较按整行进行。

| 运算 | 默认结果 | 带 `ALL` 时的行数规则 |
| --- | --- | --- |
| `UNION` | 任一边出现的行，去重 | 同一行在两边的出现次数相加 |
| `INTERSECT` | 两边都出现的行，去重 | 取两边出现次数的较小值 |
| `EXCEPT` | 左边出现、右边未出现的行，去重 | 左边次数减右边次数，最少为 0 |

例如客户和供应商的城市都含 `London`，`UNION` 只保留一次，`UNION ALL` 保留两次。`INTERSECT ALL` 和 `EXCEPT ALL` 的支持取决于数据库。 [PostgreSQL SELECT 与集合运算](https://www.postgresql.org/docs/current/sql-select.html)

**排序（Sortierung）** 用 `ORDER BY`。没有指定时，结果行序没有保证。`ORDER BY val1, val2 DESC` 表示先按 `val1` 升序，再对并列行按 `val2` 降序。默认设置下，升序时 PostgreSQL 和 DuckDB 将 `NULL` 放末尾，MySQL 放开头。降序时 PostgreSQL 放开头，MySQL 和 DuckDB 放末尾。PostgreSQL 和 DuckDB 支持显式写 `NULLS FIRST` 或 `NULLS LAST`。 [PostgreSQL 排序](https://www.postgresql.org/docs/current/queries-order.html) · [DuckDB 排序](https://duckdb.org/docs/current/sql/query_syntax/orderby) · [MySQL NULL 值](https://dev.mysql.com/doc/refman/8.4/en/null-values.html)

## 三. 怎样分组、汇总并取前几名？

| 操作 | 用途 |
| --- | --- |
| **聚合（Aggregation）** | `MIN`、`MAX`、`SUM`、`AVG`、`COUNT` 可汇总整表或每组数据。`COUNT(*)` 数行，`COUNT(列)` 数非空值，`COUNT(DISTINCT 列)` 数不同的非空值。这里的 `MIN`、`MAX`、`SUM` 和 `AVG` 忽略空值 |
| `GROUP BY` | 按一列或多列分组。例如 `GROUP BY K_ID, Status` 按客户和订单状态统计。通常应把 `SELECT` 中未聚合的列写入分组键 |
| `WHERE` 与 `HAVING` | `WHERE` 在分组前筛行，`HAVING` 在分组后筛组，可用 `HAVING SUM(Gesamtbetrag) > 300` 筛客户消费总额 |
| **前 k 名（Top-k）** | 按目标指标 `ORDER BY ... DESC`，再用 `LIMIT k` 截取。如果指标并列，添加第二排序键可使选取结果确定 |

例如查找消费总额超过 300 的客户，并返回金额最高的三位。

```sql
SELECT K_ID, SUM(Gesamtbetrag) AS GesamtAusgabe
FROM BESTELLUNGEN
GROUP BY K_ID
HAVING SUM(Gesamtbetrag) > 300
ORDER BY GesamtAusgabe DESC, K_ID
LIMIT 3;
```

- 想按客户输出所有状态，可聚合为 `STRING_AGG(Status, ',')`。若要每种状态单独统计，则用 `GROUP BY K_ID, Status`。
- `MAX(Bestelldatum)` 只返回最大日期。要取最新订单的编号，用 `WHERE Bestelldatum = (SELECT MAX(Bestelldatum) FROM BESTELLUNGEN)`，可保留最新日期并列的订单。
- **书写顺序** 是 `SELECT [DISTINCT] → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT`。 **逻辑处理顺序** 是 `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`，因此 `ORDER BY` 可用上例中的输出别名。

## 四. 怎样用子查询表达“属于”“存在”和“所有”？

**子查询（Unterabfrage）** 是嵌入另一个语句的查询，可出现在 `WHERE`、`FROM`、`SELECT` 或 `HAVING`。放在 `FROM` 中可作为临时输入表。作为 **标量子查询** 时，查询须返回一列、至多一行。零行得到 `NULL`，多行会报错。

- **非相关子查询（unkorreliert）** 只引用自己的输入。例如求全体产品平均价格，再筛出高于平均价的产品。
- **相关子查询（korreliert）** 通过别名引用外层当前行。例如用 `B2.K_ID = B1.K_ID` 求同一客户的平均订单金额，或在 `SELECT` 中按当前供应商统计 `COUNT(DISTINCT P_ID)`。

| 写法 | 判断规则 | 对应题意 |
| --- | --- | --- |
| `IN`／`NOT IN` | 检查是否属于子查询结果。若找不到相等值且子查询含 `NULL`，`NOT IN` 得到 `UNKNOWN` | 哪些客户下过金额超过 500 的订单 |
| `< ANY (子查询)` | 至少有一个比较为真，空结果时为假 | 比至少一种饮料便宜 |
| `< ALL (子查询)` | 每个比较都为真，空结果时为真 | 比每一种乳制品都便宜 |
| `EXISTS`／`NOT EXISTS` | 只判断子查询是否有行。`EXISTS (SELECT 1 ...)` 中的 `1` 无须参与比较 | 有订单的客户／从未下单的客户 |

`ANY` 和 `ALL` 延续三值逻辑。若没有真值且存在未知比较，`ANY` 为未知。若没有假值且存在未知比较，`ALL` 为未知。子查询可能含空值时，可用带明确匹配条件的 `NOT EXISTS` 表达“没有对应记录”。 [PostgreSQL 子查询表达式](https://www.postgresql.org/docs/current/functions-subquery.html)

```sql
SELECT K.K_ID, K.Name
FROM KUNDEN K
WHERE NOT EXISTS (
    SELECT 1
    FROM BESTELLUNGEN B
    WHERE B.K_ID = K.K_ID
);
```

## 五. 怎样插入、删除和更新数据？

| 语句 | 用法 | 例子 |
| --- | --- | --- |
| `INSERT INTO ... VALUES ...` | 插入数据。指定列名单时按名单顺序提供值，未指定的列取默认值或 `NULL`，并须满足表约束 | `INSERT INTO KUNDEN (K_ID, Name) VALUES (1000, 'Scott')` |
| `DELETE FROM ... WHERE ...` | 删除匹配的行。省略 `WHERE` 会删除表中所有行 | 可用 `WHERE NOT EXISTS (...)` 删除没有订单的客户 |
| `UPDATE ... SET ... WHERE ...` | 修改匹配行的列值。`SET` 可用常量、表达式或标量子查询。省略 `WHERE` 会更新所有行 | `UPDATE KUNDEN SET Adresse = '10 New Road' WHERE K_ID = 1000` |

若删除条件引用同一张表的平均值，例如 `DELETE FROM BESTELLUNGEN WHERE Gesamtbetrag < (SELECT AVG(Gesamtbetrag) FROM BESTELLUNGEN)`，以该语句的输入确定要删除的行，平均值不会因每删一行而重算。也可用 `SET Adresse = (SELECT Adresse FROM KUNDEN WHERE K_ID = 1)` 将客户 1 的地址赋给指定客户。
