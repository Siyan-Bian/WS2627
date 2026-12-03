## 一. 为什么需要Datenbanksystem?

以大学选课为例，应用需要保存、读取、查询和修改学生、课程及选课记录。如果用 Python 从头实现数据管理，就要自行处理七类问题： **数据冗余与不一致、查询受限、多人并发冲突、数据丢失、完整性受损、安全问题、开发成本高**。讲义用 Amazon Prime Day 举例，说明实际系统还要同时应对高访问量、低延迟和高可用性要求。

**数据库系统（DBS）＝ 数据库（DB）＋ 数据库管理系统（DBMS）**

- **DB** 是持久保存、相互关联的数据集合。学生和课程是 **实体（Entitäten）**，“某学生选修某课程”是 **关系（Beziehung）**。
- **DBMS** 是负责存储、访问和管理数据库的软件。应用通过 DBMS 访问数据库。

| DBMS 的职责 | 如何理解 |
| --- | --- |
| 数据集成、访问和视图 | 统一管理数据，通过数据库语言高效访问。学生和教务人员可以看到不同的数据视图 |
| 数据目录（Datenkatalog） | 记录表、字段等对象和结构的信息。这类描述数据的信息叫 **元数据** |
| 完整性与安全 | 完整性约束规定哪些数据有效，例如选课记录必须引用存在的课程。安全机制控制谁能访问或修改数据 |
| 事务、并发同步、恢复 | 事务把多个操作组成一个逻辑单位。并发同步协调同时执行的事务，恢复机制处理系统崩溃后的数据 |
| 查询、报表和接口 | 支持临时查询、生成报表，也提供应用编程接口及与其他数据库系统的接口 |

### Codd 的十二条规则（Codds zwölf Regeln）

Codd 用第 1–12 条判断一个 DBMS 是否完整支持关系模型，第 0 条是总原则

| 编号 | 规则（中文／Deutsch） | 中文要点 | Kernaussage auf Deutsch |
| --- | --- | --- | --- |
| 0 | 基础规则／Grundregel | 关系型 DBMS 必须能够完全依靠自身的关系功能管理数据库 | Ein relationales DBMS muss Datenbanken vollständig mit seinen relationalen Funktionen verwalten können |
| 1 | 信息规则／Informationsregel | 在逻辑层，数据库中的所有信息都以表中的值表示 | Auf logischer Ebene werden alle Informationen als Werte in Tabellen dargestellt |
| 2 | 保证访问规则／Regel des garantierten Zugriffs | 每个原子值都可以通过表名、主键值和列名定位 | Jeder atomare Wert ist über Tabellenname, Primärschlüsselwert und Spaltenname logisch zugänglich |
| 3 | 系统化处理空值／Systematische Behandlung von Nullwerten | 系统以不依赖数据类型的 `NULL` 表示缺失或不适用的信息。`NULL` 与零、空字符串和空格串有区别 | `NULL` steht unabhängig vom Datentyp für fehlende oder nicht anwendbare Angaben und unterscheidet sich von Null, der leeren Zeichenkette und einer Folge von Leerzeichen |
| 4 | 动态关系目录／Dynamischer relationaler Online-Katalog | 元数据像普通数据一样以关系形式存储，授权用户可用同一种关系语言查询目录 | Der Katalog stellt Metadaten wie gewöhnliche Daten relational dar. Berechtigte können ihn mit derselben relationalen Sprache abfragen |
| 5 | 完备的数据语言／Umfassende Datensprache | 至少有一种定义明确的关系语言，支持数据和视图定义、数据查询与修改、完整性约束、授权以及事务的开始、提交和回滚 | Mindestens eine klar definierte relationale Sprache unterstützt Daten- und Sichtdefinition, Datenabfrage und -änderung, Integritätsbedingungen, Berechtigungen sowie Beginn, Abschluss und Rücknahme von Transaktionen |
| 6 | 视图更新规则／Regel zur Aktualisierbarkeit von Sichten | 凡是理论上可更新的视图，系统都应支持更新。如果视图中的插入、修改或删除能明确映射到基表，系统就应允许该操作 | Das System unterstützt Einfügen, Ändern und Löschen über alle Sichten, bei denen sich die jeweilige Änderung eindeutig auf die Basistabellen abbilden lässt |
| 7 | 集合级插入、更新与删除／Mengenorientiertes Einfügen, Ändern und Löschen | 查询、插入、更新和删除都能把基关系或派生关系作为整体处理。一次操作可以涉及多行 | Abfragen, Einfügen, Ändern und Löschen können eine Basisrelation oder eine abgeleitete Relation als Ganzes behandeln |
| 8 | 物理数据独立性／Physische Datenunabhängigkeit | 改变存储方式或访问方法时，应用逻辑仍可照常运行。例如为课程号增加索引 | Änderungen an Speicherformaten oder Zugriffsmethoden wie Indizes lassen die Anwendungslogik unberührt |
| 9 | 逻辑数据独立性／Logische Datenunabhängigkeit | 对基表作无信息损失的调整时，只要理论上可以保留原接口，现有应用就应能继续使用。例如拆表后用视图维持原接口 | Informationserhaltende Änderungen an Basistabellen lassen Anwendungen unverändert nutzbar, sofern sich ihre bisherige Schnittstelle erhalten lässt |
| 10 | 完整性独立性／Integritätsunabhängigkeit | 用关系语言声明完整性约束，由数据库目录保存、DBMS 统一执行。例如声明外键约束 | Integritätsbedingungen werden in der relationalen Sprache definiert, im Katalog gespeichert und vom DBMS durchgesetzt |
| 11 | 分布独立性／Verteilungsunabhängigkeit | 数据首次分布到多个节点或重新分布时，应用应能继续用原有逻辑访问数据 | Die Anwendungslogik bleibt bei erstmaliger Verteilung oder späterer Umverteilung der Daten unverändert nutzbar |
| 12 | 不可绕过规则／Nichtunterwanderungsregel | 如果系统还提供逐条记录操作的底层接口，该接口也必须遵守通过关系语言定义的完整性约束 | Eine eventuell vorhandene Schnittstelle für Einzeloperationen darf die in der relationalen Sprache festgelegten Integritätsbedingungen nicht umgehen |

与讲义第 12 页的术语对照，**数据目录（Datenkatalog）** 对应第 4 条，**数据访问与事务（Datenzugriff und Transaktionen）** 可联系第 2、5、7 条，**用户／应用视图（Benutzer- und Anwendungssichten）** 可联系第 5、6 条，**完整性约束（Integritätsbedingungen）** 可联系第 5、10、12 条。第 8、9 条可结合下一节的数据独立性一起复习。

## 二. 数据库怎样抽象数据？

| 抽象层 | 回答的问题 | 选课系统示例 |
| --- | --- | --- |
| **视图层（Sichtebene）** | 用户或应用看到什么？ | 学生看到自己的课表，教务看到各课程的选课人数 |
| **逻辑／概念层（logische／konzeptionelle Ebene）** | 存哪些数据？它们如何关联？ | 定义学生、课程、选课记录及其关联 |
| **物理层（physische Ebene）** | 数据实际怎样存储和访问？ | 决定文件如何组织、哪些字段建索引 |

三层各有对应的 **模式（Schema）**，即对该层结构的定义。外部模式通常来自不同用户的需求，再整合进共同的逻辑模式。逻辑模式是课程的设计重点，物理模式描述底层存储结构。

- **数据模型（Datenmodell）** 提供描述数据、关系、语义和约束的概念。概念建模可用 ER 模型、语义模型或面向对象模型（如用 UML 表达）。逻辑模型包括关系模型、面向对象／对象关系模型、网状模型、层次模型及 XML／JSON。
- **模式（Schema）** 用某种数据模型描述具体数据库的结构。例如 `课程(课程号, 课程名)` 定义课程表有哪些字段。
- **实例（Instanz）** 是数据库在某个时刻的实际内容。例如今天课程表里的全部记录。

**数据独立性（Datenunabhängigkeit）** 指低层模式可以变化，而高层定义仍可继续使用。

| 类型 | 哪一层变化？ | 例子 |
| --- | --- | --- |
| **物理数据独立性** | 改物理模式，逻辑模式和应用可继续使用 | 给课程号增加索引，原查询语句照常运行 |
| **逻辑数据独立性** | 改逻辑模式，外部视图或应用仍可按原接口工作 | 拆分课程表，通过视图继续提供原来的字段 |

## 三. 怎样定义、查询和修改数据？

| 数据库语言 | 作用 | SQL 示例 |
| --- | --- | --- |
| **DDL（Data Definition Language）** | 定义数据库模式。DBMS 将结构信息写入数据目录。专门的存储定义语言还可指定存储结构和访问方法 | `CREATE TABLE` |
| **DML（Data Manipulation Language）** | 查询或修改按数据模型组织的数据 | `SELECT`、`INSERT` |

DML 还可按表达方式区分。 **过程式（prozedural）** 指定如何取得数据。 **声明式（deklarativ）** 指定需要什么数据，由系统决定怎样取得。例如 `SELECT * FROM KUNDEN WHERE VORNAME = 'Scott'` 给出筛选条件，DBMS 决定是否使用索引。

## 四. 应用如何连接数据库？

**客户端–服务器模型（Client–Server-Modell）** 的基本流程是客户端发请求，服务器处理，再返回结果。数据库应用包含用户界面、业务逻辑和数据管理三类职责。

- **两层架构（2-Schichten-Architektur）** 中，客户端承载用户界面、业务逻辑和数据库接口，直接访问数据库服务器。
- **三层架构（3-Schichten-Architektur）** 中，客户端负责界面，应用服务器负责业务逻辑和数据库接口，数据库服务器负责存储、管理和访问数据。

## 五. 数据库怎样演变？用在哪里？

- **1960 年代** 从应用专用文件发展到 SAM／ISAM 文件管理，再到层次和网状数据库。早期文件方案仍有冗余与不一致。层次和网状模型主要通过指针导航，内部存储与概念结构的分离较弱。
- **1970–80 年代** 形成关系数据库。关系模型用表组织数据，三层架构支持数据独立性，声明式语言让用户表达查询目标。代表里程碑有 Codd 的关系模型（1970）、IBM System R／SEQUEL、Berkeley Ingres／QUEL 和 Oracle V2（1979）。
- **硬件与应用趋势** 包括多核和大内存推动内存数据库，GPU／FPGA 用于加速，SSD 与非易失存储丰富存储层次。应用方向包括可扩展的云数据库、处理传感器等实时数据的流处理，以及面向 PB 级数据的大规模并行处理。
- **数据库生态** 涵盖传统和现代 SQL 系统、联机分析处理（OLAP）与数据仓库，以及文档、图、向量、时序、搜索、键值、多模型和宽列等系统。 **NoSQL（Not Only SQL）** 通常强调灵活的数据模型，事务和查询能力因系统而异。
- **应用与部署** 覆盖金融、汽车、ERP／CRM、医疗和保险等领域，可部署在云端、本地、边缘和嵌入式设备。课程后续从关系模型、关系代数、关系演算和 SQL，推进到数据库设计、关系理论、存储、事务和查询处理。两个贯穿全课的目标是 **高效使用数据库** 和 **理解系统内部机制，以便优化性能**。
