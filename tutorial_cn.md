


### 1. 前言

ObjectiveSQL 是一个Java ORM 框架，它不仅是`Active Record` 模式在Java 中的应用，同时还针对复杂SQL 编程提供近乎完美的解决方案，使得Java 代码与SQL 语句有机的结合，改变了传统SQL 的编程模型（以字符串拼接为主的编程模型）。

ObjectiveSQL 项目分为两部分：一部分是运行期Maven 依赖 `objective-sql` 或 `objsql-springboot`，主要实现了基础的ORM 特性和SQL 编程模型，另一部分是IntelliJ IDEA 插件，兼容Java 运算符重载和动态代码提示。

ObjectiveSQL 主要解决：

- 动态代码生成：基于领域模型（Domain Model），自动生成简单SQL 编程代码，使应用系统开发只关注自身的业务特性，提升开发效率
- 可编程SQL：将SQL 中的控制原语、谓词、函数以及过程化逻辑等抽象为Java 中的高级类型，与Java 融为一体，使得SQL 成为真正过程化、逻辑型编程语言，可封装、可复用以及单元测试
- 表达式语法一致性：Java 语法与SQL 语法等价替换，包括：数学计算、函数调用、比较与逻辑计算表达式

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
<!-- In Spring Boot, you need add spring-jdbc dependency before -->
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

#### 3.1 数据库连接注入

##### 3.1.1 独立应用系统

以MySQL 为例，基于 `ConnectionFactory` 构造数据连接获取逻辑，并将其注入`Databases`。

```java
private static class MySQLConnectionFactory implements ConnectionFactory {

    @Override
    public Connection getConnection(String dataSourceName) throws SQLException {
        try {
            String url = "jdbc:mysql://localhost:4406/objective_sql";
            String user = "root";
            String password = "******";
            return DriverManager.getConnection(url, user, password);
        } catch (SQLException e) {
            throw e;
        } catch (Exception e) {
            throw new IllegalStateException(e.getMessage(), e);
        }
    }
}

Databases.installConnectionFactory(new MySQLConnectionFactory());
```

> `getConnection` 方法中的的 `dataSourceName` 参数仅在多数据源的场景下使用，`getConnection` 方法可以根据不同的 `dataSourceName` 返回不同的数据库连接，其它场景下可以忽略该参数。

##### 3.1.2 集成Spring Boot

应用系统基于Spring Boot 框架开发时，无需手动注入数据源，请按下列方法进行配置即可：

```yaml
spring:
  profiles:
    name: objective-sql-example
    active: development

  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:4406/objective_sql
    username: root
    password: 123456
    hikari:
      idle-timeout: 10000
      maximum-pool-size: 10
      minimum-idle: 5
      pool-name: Master
    
    # Configurations for multiple databases
    extensions:
      # The name of data source, which will match with @DomainModel definition 
      slave:
        driver-class-name: com.mysql.cj.jdbc.Driver
        url: jdbc:mysql://localhost:4406/objective_sql
        username: root
        password: 123456
        hikari:
          idle-timeout: 10000
          maximum-pool-size: 10
          minimum-idle: 5
          pool-name: Slave
```

> 其中 `extensions` 标记仅当多数据源时需要配置，而`slave` 作为数据源名称，应该与`DomainModel` 中定义的数据源名称匹配，或者通过`DomainModelDescriptro` 中动态数据源名称匹配。

#### 3.2 领域模型定义&简单SQL 的Java API

```java
@DomainModel
public class Member {
    @Size(min = 5, max = 20)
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

##### 3.2.1 数据查询

```java
Member.countAll();
Member.count("name = ?", "braisdom");

Member.queryByPrimaryKey(1);
Member.queryFirst("id > ?", 1);
Member.query("id > ?", 1);
Member.queryAll();
```

##### 3.2.2 数据更新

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

##### 3.2.3 事务

```java
// The method will be executed in a database thransaction
@Transactional
public static void makeOrder(Order order, OrderLine... orderLines) throws SQLException {
  Order.create(order, false);
  OrderLine.create(orderLines, false);
}
```

##### 3.2.3 关联对象查询

```java
Member.queryAll(Member.HAS_MANY_ORDERS);
Member.queryFirst("id > ?", Member.HAS_MANY_ORDERS, 1);
Member.query("id > ?", Member.HAS_MANY_ORDERS, 1);
Member.queryByPrimary(1, Member.HAS_MANY_ORDERS);
Member.queryByName("braisdom", Member.HAS_MANY_ORDERS);
```

> 上述代码中的 `Member.HAS_MANY_ORDERS` 属性为ObjectiveSQL 自动生成，在特殊情况下，可以基于 `com.github.braisdom.objsql.relation.Relationship` 自定义关联关系的构建逻辑。

##### 3.2.4 分页查询

```java
// Create a Page instance with current page and page size
Page page = Page.create(0, 10);
PagedList<Member> members = Member.pagedQueryAll(page, Member.HAS_MANY_ORDERS);
PagedList<Member> members = Member.pagedQuery(page, "name = ?", "braisdom");
```

##### 3.2.5 Query 接口编程

```java
Query query = Member.createQuery();
query.project("name")
  .groupBy("name").having("COUNT(*) > 0").orderBy("name DESC");

List<Member> members = query.execute(Member.HAS_MANY_ORDERS);

Paginator paginator = Databases.getPaginator();
Page page = Page.create(0, 10);
PagedList<Member> pagedMembers = paginator
  					.paginate(page, query, Member.class, Member.HAS_MANY_ORDERS);
```

> 针对SQL 中的分组和排序，需要通过`Query` 接口完成，同时`Query` 接口也可以进行分页和关联对象查询。

##### 3.2.5 Validation

ObjectiveSQL 集成了Jakarta Bean Validation，详细配置方法请参考：https://beanvalidation.org/

手工调用 `validate` 方法：

```java
Member newMember = new Member()
        .setNo("100")
        .setName("Pamela")
        .setGender(1)
        .setMobile("15011112222");

// Violation occurred in 'no'
Validator.Violation[] violations = newMember.validate();
```

创建对象时 `validate`:

```java
Member newMember = new Member()
        .setNo("100000")
        .setName("Pamela")
        .setGender(1)
        .setMobile("15011112222");

Member.create(newMember); 
Member.create(newMember, true); // Skip validation
```

##### 3.2.5 自定义SQL



### 4 复杂SQL 编程

2.3 



