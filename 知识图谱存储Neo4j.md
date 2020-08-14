## 第一部分 图和Neo4j

## 1.1 图论

### 1.1.1 图论起源 --- 柯尼斯堡（Konigsberg）七桥问题

图论起源于一个非常经典的问题 -- 柯尼斯堡七桥问题。1738年，瑞典数学家欧拉(Leornhard Euler)解决了柯尼斯堡七桥问题。由此图论诞生，欧拉也成为图论的创始人。

![image-20200730202653879](https://img-blog.csdnimg.cn/20200814093319351.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2hldGVuZ2ppYW81MjM=,size_16,color_FFFFFF,t_70#pic_center)

欧拉把问题的实质归于"一笔画"问题，即判断一个图是否能够遍历完所有的边(Edge)而没有重复，而柯

尼斯堡七桥问题则是一笔画问题的一个具体情境。欧拉证明这个问题不成立。

满足一笔画的图满足两个条件:

- 图必须是一个完整图

- 有零个或二个奇数点

### 1.1.2 图和节点

图是由一组节点和链接这些节点的关系组成。图形数据存储在节点和关系所在的属性上。属性是键值对表示的数据。

在图形理论中，我们可以使用圆表示一个节点，并且可以向里面添加键值对形式的数据。

![image-20200730203647425](https://img-blog.csdnimg.cn/20200814093546672.png)

### 1.1.3 节点关系表达

**简单关系表达**

![image-20200730204209787](https://img-blog.csdnimg.cn/2020081409371084.png)

在两个节点之间创建关系名称“跟随”，意思是Profile1跟随Profile2

**复杂关系表达**

![image-20200730204308703](https://img-blog.csdnimg.cn/2020081409371088.png)

节点用关系连接，关系是单向或双向的

- 从XYZ到GHK的关系是单向关系
- 从ABC到XYZ的关系是双向关系

### 1.1.4 属性图模型规则

![image-20200730205142299](https://img-blog.csdnimg.cn/20200814093710194.png)

- 图表示节点，关系和属性中的数据
- 节点和关系都可以包含属性
- 关系连接节点
- 属性是键值对
- 节点用圆表示，关系用方向键表示
- 关系具有方向：单向和双向
- 每个关系包含“开始节点”或“从节点”和“到节点”或“结束节点”

## 1.2 知识图谱和图库

### 1.2.1 知识图谱

一种基于图的数据结构，由节点(Node)和边(Edge)组成。其中节点即实体，由一个全局唯一的ID标示，

边就是关系用于连接两个节点。通俗地讲，知识图谱就是把所有不同种类的信息（Heterogeneous

Information）连接在一起而得到的一个关系网络。知识图谱提供了从“关系”的角度去分析问题的能力。



互联网、大数据的背景下，谷歌、百度、搜狗等搜索引擎纷纷基于该背景，创建自己的知识图谱

Knowledge Graph（谷歌）、知心（百度）和知立方（搜狗），主要用于改进搜索质量。

### 1.2.2 图数据库

一般情况下，我们使用数据库查找事物间的联系的时候，只需要短程关系的查询（两层以内的关联）。

当需要进行更长程的，更广范围的关系查询时，就需要图数据库的功能。而随着社交、电商、金融、零

售、物联网等行业的快速发展，现实世界的事物之间织起了一张巨大复杂的关系网，传统数据库面对这

样复杂关系往往束手无策。因此，图数据库应运而生。



图数据库(Graph database)指的是以图数据结构的形式来存储和查询数据的数据库。



知识图谱中，知识的组织形式采用的就是图结构，所以非常适合用图库进行存储。

###### 1.2.3 图形数据库优势

在需要表示多对多关系时，我们常常需要创建一个关联表来记录不同实体的多对多关系。如果两个实体

之间拥有多种关系，那么我们就需要在它们之间创建多个关联表。而在一个图形数据库中，我们只需要

标明两者之间存在着不同的关系。如果希望在两个结点集间建立双向关系，我们就需要为每个方向定义

一个关系。 也就是说，相对于关系型数据库中的各种关联表，图形数据库中的关系可以通过关系属性这

一功能来提供更为丰富的关系展现方式。因此相较于关系型数据库，图形数据库的用户在对现实进行抽

象时将拥有一个额外的武器，那就是丰富的关系。



举个例子：

有研究表明，在社交网络中，我们通过6个人，就可以认识全世界的所有人

假设有一个包含100万人的社交网络，每个人约有50个朋友，我们随机选择两个人，能否找到一条社交线，使他们之间的关系长度最多为5？

Neo4j测试：

| 深度 | 关系型数据库的执行时间（s） | Neo4j的执行时间（s） | 返回的记录条数 |
| :--: | :-------------------------: | :------------------: | :------------: |
|  2   |            0.016            |         0.01         |     ~2500      |
|  3   |           30.267            |        0.168         |    ~110 000    |
|  4   |          1543.505           |        1.359         |    ~600 000    |
|  5   |           未完成            |        2.132         |    ~800 000    |

优势总结：

- 性能上，对长程关系的查询速度快
- 擅长于发现隐藏的关系，例如通过判断图上两点之间有没有走得通的路径，就可以发现事物间的关系

##### 1.3 Neo4j基础

###### 1.3.1 什么是Neo4j

Neo4j是一个开源的 无Shcema的 基于java开发的 图形数据库，它将结构化数据存储在图中而不

是表中。它是一个嵌入式的、基于磁盘的、具备完全的事务特性的Java持久化引擎。程序数据是

在一个面向对象的、灵活的网络结构下，而不是严格、静态的表中,但可以享受到具备完全的事务

特性、企业级的数据库的所有好处。

https://db-engines.com/en/ranking

###### 1.3.2 Neo4j 模块

**节点**

节点是图表的基本单位，它包含具有键值对的属性

**属性**

属性是用于描述图节点和关系的键值对

Key=值

其中Key是一个字符串

值可以通过使用任何Neo4j支持的数据类型来表示

**关系**

关系是图形数据库的另一个主要模块，它连接两个节点

![image-20200730211358012](https://img-blog.csdnimg.cn/20200814093710179.png)

start和end是两个不同的节点，Works-For是start和end节点之间的关系

它标识从start到end的箭头标记

每个关系包含一个起始节点和结束节点

start是一个其实节点

end是端节点

由于该关系箭头标记表示从start节点到end节点的关系，该关系被称为 ***“进入关系”*** 到end节点。

并且***“外向关系”*** 到start节点。

像节点一样，关系也可以包含属性作为键值对。

**标签**

Label将一个公共名称与一组节点或关系相关联。 节点或关系可以包含一个或多个标签。 我们可以为现

有节点或关系创建新标签。 我们可以从现有节点或关系中删除现有标签。

从前面的图中，我们可以观察到有两个节点。

左侧节点都有一个标签：“start”，而右侧节点都有一个标签：“end”。

这两个节点之间的关系，也有一个标签：“Works-For”

**注：** Neo4j将数据存储在节点或关系的属性中。

###### 1.3.3 Neo4j 的主要应用场景

**社交媒体和社交网络**

当使用图形数据库为社交网络应用程序提供动力时，可以轻松利用社交关系或根据活动推断关系。

查询社区聚类分析，朋友的朋友推荐，影响者分析，共享和协作关系分析等

**推荐引擎和产品推荐系统**

图形驱动的推荐引擎通过实时利用多种连接，帮助公司个性化产品，内容和服务。

内容和媒体推荐，图形辅助搜索引擎，产品推荐，专业网络，社会推荐。

**身份和访问管理**

使用图形数据库进行身份和访问管理时，可以快速有效地跟踪用户，资产，关系和授权。

查询访问管理，资产来源，数据所有权，身份管理，互连组织，主数据，资源授权

**金融反欺诈多维关联分析场景**

通过图分析可以清楚地知道洗钱网络及相关嫌疑，例如对用户所使用的帐号、发生交易时的IP地址、

MAC地址、手机IMEI号等进行关联分析。

###### 1.3.4 Neo4j 环境搭建

**Neo4j环境Linux下搭建**

- 下载 neo4j-community-3.5.17.tar 

  https://neo4j.com/artifact.php?name=neo4j-community-3.5.17-unix.tar.gz

- 解压并修改配置文件 neo4j.conf

  ```sh
  tar -xvf neo4j-community-3.5.17.tar
  vim conf/neo4j.conf
  //将 dbms.connectors.default_listen_address=0.0.0.0 行的注释放开，允许外部远程访问
  ```

  ![image-20200730212415826](https://img-blog.csdnimg.cn/20200814094349111.png)

- 开放对应的访问端口

  ```shell
  firewall-cmd --zone=public --add-port=7474/tcp --permanent
  firewall-cmd --zone=public --add-port=7687/tcp --permanent
  systemctl reload firewalld
  ```

- 启动

  ```shell
  ./bin/neo4j start
  ```

- 使用浏览器访问

  http://123.207.218.247:7474

  默认账号：neo4j，密码：neo4j

  ![image-20200731151509725](https://img-blog.csdnimg.cn/20200814094349487.png)

#### 第二部分 Neo4j CQL

![image-20200731183958093](https://img-blog.csdnimg.cn/20200814094453853.png)





##### 2.1 CQL简介

CQL代表Cypher查询语言。 像关系型数据库具有查询语言SQL，Neo4j使用CQL作为查询语言。

**Neo4j CQL**

- 它是Neo4j图形数据库的查询语言。

- 它是一种声明性模式匹配语言。

- 它遵循SQL语法。

- 它的语法是非常简单且人性化、可读的格式。

常用的Neo4j CQL命令/条款如下：

| S.No. | CQL命令/条     | 作用                         |
| ----- | -------------- | ---------------------------- |
| 1     | CREATE创建     | 创建节点，关系和属性         |
| 2     | MATCH匹配      | 检索有关节点，关系和属性数据 |
| 3     | RETURN返回     | 返回查询结果                 |
| 4     | WHERE条件      | 提供条件过滤检索MATCH数据    |
| 5     | DELETE删除     | 删除节点和关系               |
| 6     | REMOVE移除     | 删除节点和关系的属性         |
| 7     | SET设置        | 添加或更新标签               |
| 8     | ORDER BY 排序  | 对结果排序                   |
| 9     | SKIP LIMIT分页 | 分页                         |
| 10    | DISTINCT 排重  | 排重                         |

##### 2.2 CREATE

```CQL
CREATE (
	<node-name>:<label-name>
	[{
		<property1-name>:<property1-value>
		......
		<propertyn-name>:<propertyn-value>
	}]
)
```

语法说明：

| 语法元素                              | 描述                                           |
| ------------------------------------- | ---------------------------------------------- |
| <node-name>                           | 将要创建的节点名称                             |
| <label-name>                          | 节点标签名称                                   |
| <property1-name>...<propertyn-name>   | 属性是键值对，定义将分配给创建节点的属性的名称 |
| <property1-value>...<propertyn-value> | 属性是键值对，定义将分配给创建节点的属性的值   |

举例：

```CQL
CREATE (person:Person)
```

##### 2.3 MATCH RETURN命令语法

```CQL
MATCH ( 
    <node-name>:<label-name> 
)
RETURN 
	<node-name>.<property1-name>, 
	... 
	<node-name>.<propertyn-name>
```

| 语法元素                            | 描述                             |
| :---------------------------------- | -------------------------------- |
| <node-name>                         | 节点名称                         |
| <label-name>                        | 节点标签名称                     |
| <property1-name>...<propertyn-name> | 键值对，将分配给节点的属性的名称 |

举例：

```CQL
MATCH (p:Person) return p
MATCH (p:Person) return p.name,p.age
```

##### 2.4 关系创建

- 使用现有节点创建没有属性的关系

  ```CQL
  MATCH (<node1-nane>:<node1-label-name>),(<node2-nane>:<node2-label-name>)
  CREATE (node1-nane) - [<relationship-name>:<relationship-label-name>] -> (node2-name)
  RETURN relationship-name
  ```

  | **语法元素**              | **描述**                            |
  | ------------------------- | ----------------------------------- |
  | MATCH,CREATE,RETURN       | 他们是Neo4j CQL关键字               |
  | <node1-nane>              | 用于创建关系的“From Node”的名称     |
  | <node1-label-nane>        | 用于创建关系的“From Node”的标签名称 |
  | <node2-nane>              | 用于创建关系的“To Node”的标签名称   |
  | <node2-label-nane>        | 用于创建关系的“To Node”的标签名称   |
  | <relationship-name>       | 关系的名称                          |
  | <relationship-label-name> | 关系的标签名称                      |

  

- 使用现有节点创建有属性的关系

  ```CQL
  MATCH (<node1-nane>:<node1-label-name>),(<node2-nane>:<node2-label-name>)
  CREATE 
  (node1-nane) - [<relationship-name>:<relationship-label-name> {<define-properties-list>}] -> (node2-name)
  RETURN relationship-name
  
  其中<define-properties-list> 是分配给新创建关系的属性（名称 - 值对）的列表。 
  { 
  	<property1-name>:<property1-value>, 
  	<property2-name>:<property2-value>, 
  	... 
  	<propertyn-name>:<propertyn-value> 
  }
  ```

  

- 使用新节点创建没有属性的关系

  ```CQL
  CREATE (<node1-nane>:<node1-label-name>)
  	-[<relationship-name>:<relationship-label-name>]->
  	(<node2-nane>:<node2-label-name>)
  ```

  

- 使用新节点创建有属性的关系

  ```CQL
  CREATE 
  	(<node1-name>:<node1-label-name>{<define-properties-list>}) 
  	-[<relationship-label-name>:<relationship-name>{<define-properties-list>}] ->
  	(<node2-name>:<node2-label-name>{<define-properties-list>})
  ```

关系和节点的属性可以使用的类型

| CQL数据类型 | 作用                      |
| ----------- | ------------------------- |
| boolean     | 表示布尔文字：true, false |
| byte        | 8位整数                   |
| short       | 16位整数                  |
| int         | 32位整数                  |
| long        | 64位整数                  |
| float       | 浮点数用于表示32位浮点数  |
| double      | Double用于表示64位浮点数  |
| char        | Char用于表示16位字符      |
| String      | String用于表示字符串      |



##### 2.5 CREATE创建多个标签

```CQL
CREATE (<node-name>:<label-name1>:<label-name2>.....:<label-namen>)
```

##### 2.6 WHERE子句

```CQL
简单的WHERE子句
	WHERE <condition>
复杂的WHERE子句
	WHERE <condition> <boolean-operator> <condition>
```

WHERE中的标胶运算符和MYSQL的相同，包括 = != < > > <等

| 布尔运算符 | 描述 |
| ---------- | ---- |
| AND        | 与   |
| OR         | 或   |
| NOT        | 非   |



##### 2.7 DELETE子句和REMOVE子句

**DELETE**

- 删除节点
- 删除节点及相关节点和关系

```CQL
MATCH p = (:Person {name: "贾宝玉"})-[r:Couple]-(:Person) DELETE r
```

**REMOVE**

- 删除节点或关系的标签
- 删除节点或关系的属性

```CQL
MATCH (p:Person {name: "小美女"})
REMOVE p.cid
```



##### 2.8 SET子句

  - 向现有节点或关系添加新属性
  - 更新属性值

```CQL
MATCH (p:Person {cid:1})
SET p.money = 3456, p.age = 25
```



##### 2.9 ORDER BY子句

  "ORDER BY"子句，对MATCH查询返回的结果进行排序

  可以按照升序或降序

  默认情况下，按照升序排序，降序使用 DESC

  ```CQL
MATCH (p:Person) 
RETURN ID(p), p.name, p.money
ORDER BY p.money DESC
  ```

  

##### 2.10 SKIP 和 LIMIT

  "SKIP"子句用来过滤或限制查询返回的行数。它修整了CQL查询结果集顶部的结果

  "LIMIT"子句用来过滤或限制查询返回的行数。它修整了CQL查询结果集底部的结果

  ```CQL
MATCH (p:Person) 
RETURN ID(p), p.name, p.money
ORDER BY p.money DESC skip 4 limit 2
  ```

  

##### 2.11 DISTINCT排重

  和SQL中的distinct关键字相似，返回的是所有不同值

  ```CQL
MATCH (p:Person) RETURN Distinct(p.gender)
  ```

  


#### 第三部分 Neo4j CQL高级

##### 3. 1 CQL函数

###### 3.1.1 字符串函数

| 功能      | 描述                     |
| --------- | ------------------------ |
| UPPER     | 将所有字母更改为大写字母 |
| LOWER     | 将所有字母改为小写字母   |
| SUBSTRING | 获取给定String的子字符串 |
| REPLACE   | 替换一个字符串的子字符串 |

```CQL
MATCH (p:Person)
RETURN ID(p),LOWER(p.character)
```

###### 3.1.2 聚合函数

| 聚集功能 | 描述                                  |
| -------- | ------------------------------------- |
| COUNT    | 返回由MATCH命令返回的行数             |
| MAX      | 返回由MATCH命令返回的一组行返回最大值 |
| MIN      | 返回由MATCH命令返回的一组行返回最小值 |
| SUM      | 返回由MATCH命令返回的所有行的求和值   |
| AVG      | 返回由MATCH命令返回的所有行的平均值   |

###### 3.1.3 关系函数

| 功能      | 描述                             |
| --------- | -------------------------------- |
| STARTNODE | 获取关系的开始节点               |
| ENDNODE   | 获取关系的结束节点               |
| ID        | 获取关系的ID                     |
| TYPE      | 获取字符串表示中的一个关系的TYPE |

```CQL
MATCH p=(:Person {name: "贾宝玉"})-[r:Couple]-(:Person)
RETURN STARTNODE(r)
```

###### 3.1.4 `shortestPath`函数返回最短的path

```CQL
MATCH p=shortestPath((node1)-[*]-(node2))
	RETURN length(p), nodes(p)
```

##### 3.2 CQL多深度关系节点

###### 3.2.1 使用with关键字

查询三层关系节点如下：with可以将前面查询结果作为后面查询条件

```CQL
MATCH (na:Person)-[re]->(nb:Person) WHERE na.name="xxx" WITH na,re,nb MATCH (nb:Person)-[re2]->(nc:Person) RETURN na, re, nb, re2, nc
```

###### 3.2.2 直接拼接关系节点查询

```CQL
MATCH (na:Person {name:"xxx"})-[re]->(nb:Person)-[re2]->(nc:Person) RETURN na, re, nb, re2, nc

MATCH data=(na:Person {name:"xxx"})-[re]->(nb:Person)-[re2]->(nc:Person) RETURN data
```

###### 3.2.3 使用深度运算符

当实现多深度关系节点查询时，可用可变数量的关系->节点可以使用 -[:TYPE*minHops..maxHops]- 查询

```CQL
MATCH data = (na:Person{name:"xxx"})-[*1..2]-(nb:Person) RETURN data
```

##### 3.3 事务

为了保持数据的完整性和保证良好的事务行为，Neo4j也支持ACID特性

注意：

```
 (1) 所有对Neo4j数据库的数据修改操作都必须封装在事务里。 
 (2) 默认的isolation level是READ_COMMITTED。 
 (3) 死锁保护已经内置到核心事务管理 (Neo4j会在死锁发生之前检测死锁并抛出异常。在异常抛出之前，事务会被标志为	回滚。当事务结束时，事务会释放它所持有的锁，则该事务的锁所引起的死锁也就是解 除，其他事务就可以继续执行
 	当用户需要时，抛出异常的事务可以尝试重新执行) 
 (4) 除特别说明,Neo4j的API的操作都是线程安全的，Neo4j数据库的操作也就没有必要使用外部的同步方法
```

##### 3.4 索引

###### 3.4.1 简介

Neo4j CQL支持节点或关系属性上的索引，以提高应用程序的性能

可以为具有相同标签名称的属性上创建索引

可以在MATCH或EHERE等运算符上使用这些索引列来改进CQL的执行

###### 3.4.2 创建单一索引

```CQL
CREATE INDEX ON :Label(property)
```

###### 3.4.3 创建复合索引

```CQL
CREATE INDEX ON :Label(property1, property2)
```

###### 3.4.4 全文模式索引

之前的常规模式索引只能对字符串进行精确匹配或者前后缀索引(startswith,endswith,contains)，全文

索引将标记化索引字符串值，因此它可以匹配字符串中任何位置的术语。索引字符串如何被标记化并分

解为术语，取决于配置全文模式索引的分析器。索引是通过属性来创建，便于快速查找节点或者关系。

创建和配置全文模式索引

使用db.index.fulltext.createNodeIndex和db.index.fulltext.createRelationshipIndex创建全文模式索

引。在创建索引时，每个索引必须为每个索引指定一个唯一的名称，用于在查询或删除索引时引用相关

的特定索引。然后，全文模式索引分别应用于标签列表或关系类型列表，分别用于节点和关系索引，然

后应用于属性名称列表。

```CQL
call db.index.fulltext.createNodeIndex("索引名", [Label, Label], [属性, 属性])

call db.index.fulltext.createNodeIndex("nameAndDescription",["Person"],["name", "description"])

call db.index.fulltext.queryNodes("nameAndDescription", "贾宝玉") YIELD node, score RETURN node.name, node.description, score
```

###### 3.4.5 查看和删除索引

```CQL
call db.indexes 或者 :schema
DROP INDEX ON :Person(name)
DROP INDEX ON :Person(name, gender)
call db.index.fulltext.drop("nameAndDescription")
```

##### 3.5 约束

###### 3.5.1 唯一性约束

**作用**

- 避免重复记录
- 强制执行数据完整性规则

**创建唯一性约束**

```CQL
CREATE CONSTRAINT ON (变量:<label-name>) ASSERT 变量.<property-name> IS UNIQUE
```

**删除唯一性约束**

```CQL
DROP CONSTRAINT ON (cc:Person) ASSERT cc.name IS UNIQUE
```

###### 3.5.2 属性存在约束（企业版中可用）

```CQL
CREATE CONSTRAINT ON (p:Person) ASSERT exists(p.name)
```

###### 3.5.3 查看约束

```CQL
call db.constraints 
:schema
```

#### 第四部分 Neo4j之Admin管理员操作

##### 4.1 数据库备份和恢复

对Neo4j数据进行备份、还元、迁移的操作时，首先关闭neo4j

```CQL
./bin/neo4j	stop
```

数据备份到文件

```CQL
./bin/neo4j-admin dump --database=graph.db --to=~/neo4j.dump
```

还原、迁移之前，关闭neo4j服务

```CQL
./bin/neo4j-admin load --database=graph.db --from=~/neo4j.dump --force
```

重启服务

```CQL
./bin/neo4j start
```

运行数据备份可能会出现警告：

```
WARNING: Max 1024 open files allowed, minimum of 40000 recommended. See the Neo4j
manual
```

解决方法：

```CQL
vim	/etc/security/limits.conf

在文件最后加入下面这段	修改最大打开文件限制
* soft nofile 65535 
* hard nofile 65535

最后重启服务器

再次执行上面的步骤	警告就消失了
```

##### 4.2 调优思路

**1. 增加服务器内存和调整neo4j配置文件**

```shell
# java heap 初始值 
dbms.memory.heap.initial_size=1g 

# java heap 最大值，一般不要超过可用物理内存的80% 
dbms.memory.heap.max_size=16g 

# pagecache大小，官方建议设为：(总内存-dbms.memory.heap.max_size)/2
dbms.memory.pagecache.size=2g
```

**2.neo4j刚启动数据是冷的需要预热**

```CQL
MATCH(n)
OPTIONAL MATCH (n)-[r]->()
RETURN count(n.name) + count(r);
```

**3.查看执行计划进行索引优化**

Cypher查询计划程序将每个查询转换为执行计划。 执行计划告诉Neo4j在执行查询时要执行哪些操

作。

对执行计划的生成，Neo4j使用的都是基于成本的优化器（Cost Based Optimizer，CBO），用于制订

精确的执行过程。可以采用如下两种不同的方式了解其内部的工作机制：

**EXPLAIN**：是解释机制，加入该关键字的Cypher语句可以预览执行的过程但并不实际执行，所以也不

会产生任何结果。 

**PROFILE**：则是画像机制，查询中使用该关键字，不仅能够看到执行计划的详细内容，也可以看到查询

的执行结果。 

```
关注指标：
	estimated rows: 需要被扫描行数的预估值
	dbhits: 实际运行结果的名字绩效

两个值都是越小越好
```

**使用索引和不使用索引对比**

```CQL
MATCH (p{name:'贾宝玉'}) RETURN p
```

在之前加上profifile来进行查询，可以查看查询计划

#### 第五部分 Neo4j 程序访问

##### 5.1 Neo4j数据库访问

###### 5.1.1 Neo4j访问的两种方式

- 嵌入式数据库
- 服务器模式（通过REST的访问)

由应用程序的性质（neo4j是独立服务器还是和程序在一起）性能，监控和数据安全性来决定架构选择

###### 5.1.2 **Anembedded database（嵌入式数据库）**

嵌入式Neo4j数据库是性能的最佳选择。 通过指定数据存储的路径以编程方式访问嵌入式数据库。

我们选择嵌入式数据库出于以下原因：

- 使用Java作为我们项目的编程语言时

- 应用程序是独立的

- 程序追求很高的性能

###### 5.1.3 Neo4j Server（服务器模式）

Neo4j Server是相互操作性，安全性和监控的最佳选择。 实际上，REST接口允许所有现代平台和编程

语言与它进行互操作。 此外，作为独立应用程序，它比嵌入式配置更安全（客户端中的潜在故障不会影

响服务器），并且更易于监控。 如果我们选择使用这种模式，我们的应用程序将充当Neo4j服务器的客

户端。要连接到Neo4j服务器，可以使用任何编程语言的REST 访问数据库。

##### 5.2 Java客户端操作Neo4j

