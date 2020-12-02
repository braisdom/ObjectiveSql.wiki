
* [1.前言](###1.前言)
* [2.依赖安装](#依赖安装)
    * [1) 维度表](#1-维度表)
       * [门店(dim_shop)](#门店dim_shop)
       * [导购(dim_guider)](#导购dim_guider)
       * [商品(dim_product)](#商品dim_product)
       * [支付方式(dim_payment)](#支付方式dim_payment)
       * [品类(dim_product_category) -- 未采集](#品类dim_product_category----未采集)
       * [品牌(dim_product_brand)](#品牌dim_product_brand)
       * [会员(dim_member)](#会员dim_member)
    * [2) 事实表](#2-事实表)
       * [账单事实表(fct_billing)](#账单事实表fct_billing)
       * [商品销售事实表(fct_sales)](#商品销售事实表fct_sales)
       * [订单券事实表(fct_billing_coupon)](#订单券事实表fct_billing_coupon)
       * [库存事实表(fct_stock)](#库存事实表fct_stock)
       * [库存流水表(fct_stock_flow)](#库存流水表fct_stock_flow)


### 1. 前言

ObjectiveSQL 是一个Java ORM 框架，它不仅是`Active Record` 模式在Java 中的应用，同时还针对复杂SQL 编程提供近乎完美的解决方案，使得Java 代码与SQL 语句有机的结合，改变了传统SQL 的编程模型（以字符串拼接为主的编程模型）。

ObjectiveSQL 项目分为两部分：一部分是运行期Maven 依赖 `objective-sql` 或 `objsql-springboot`，主要实现了基础的ORM 特性和SQL 编程模型，另一部分是IntelliJ IDEA 插件，兼容Java 运算符重载和动态代码提示。

ObjectiveSQL 主要解决：

- 动态代码生成：基于领域模型（Domain Model），自动生成单表相关的简单SQL 编程代码，使应用系统开发只关注自身的业务特性，忽略ORM 项目代码，提升开发效率
- 可编程SQL：将SQL 中的控制原语、谓词、函数以及过程化逻辑等抽象为Java 中的高级类型，与Java 融为一体，使得SQL 成为真正过程化、逻辑型编程语言，可封装、可重用以及单元测试
- 语法一致性：使Java 语法与SQL 语法等价替换，尤其是数学计算、比较与逻辑计算等表达式，Java 代码变得清晰易懂，并更容易维护

### 2. 依赖安装

#### 2.1 IntelliJ IDEA 插件安装

`Preferences/Settings` -> `Plugins` -> `Search with "ObjectiveSql" in market` -> `Install`

#### 2.2 Maven 集成

独立应用程序，请将下列代码添加至`dependencies`：

```xml
<!-- In standalone -->
<dependency>
    <groupId>com.github.braisdom</groupId>
    <artifactId>objective-sql</artifactId>
    <version>{objsql.version}</version>
</dependency>
```

Spring Boot 集成项目，请将下列代码添加至`dependencies`：

```xml
<!-- In Spring Boot, you should add spring-jdbc dependency before -->
<dependency>
  <groupId>com.github.braisdom</groupId>
  <artifactId>objsql-springboot</artifactId>
  <version>{objsql.version}</version>
</dependency>
```

#### 2.3 Maven Compiler 参数配置

请将下列代码添加至pom.xml 中的 `<build>` / `<plugins>` 结点下：

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.8.0</version>
    <configuration>
        <source>8</source>
        <target>8</target>
        <encoding>UTF-8</encoding>
        <compilerArgs>
            <arg>-Xplugin:JavaOO</arg>
        </compilerArgs>
        <annotationProcessorPaths>
            <path>
                <groupId>com.github.braisdom</groupId>
                <artifactId>objective-sql</artifactId>
                <version>${objsql.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

### 3. 简单SQL 编程指南

#### 3.1 领域模型定义

```java
@DomainModel
public class Member {
    private String no;
    
    @Queryable
    private String name;
    private Integer gender;
    private String mobile;
  
    @Transient
    private String otherInfo;

    @Relation(relationType = RelationType.HAS_MANY)
    private List<Order> orders;
}
```

> ObjectiveSQL 会根据上述模型定义，自动生成基础的SQL 编程相关方法和SQL 抽象模型定义

##### 3.1.1 数据查询

```java
Member.countAll();
Member.count("name = ?", "braisdom");

Member.queryByPrimaryKey(1);
Member.queryFirst("id > ?", 1);
Member.query("id > ?", 1);
Member.queryAll();
```

##### 3.1.2 数据更新

```java
Member.create(newMember);
Member.create(newMember, true); // Create a member without validating
Member.create(Member.newInstanceFrom(memberHash));
Member.create(new Member[]{newMember1, newMember2, newMember3}, false);

Member.update(1L, newMember, true); // Update a member by primary key
Member.update("name = ?", "name = ?", newName, oldName);

Member.destroy(1L); // Delete a member by primary key
Member.destroy("name = ?", "Mary");
```

##### 3.1.3 事务



##### 3.1.3 关联对象查询

##### 3.1.4 分页查询

#### 3.2 基础模型定义

2.3 



