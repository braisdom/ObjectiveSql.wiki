[ConnectionFactory](https://github.com/braisdom/ObjectiveSql/blob/master/core/src/main/java/com/github/braisdom/objsql/ConnectionFactory.java) is a extension point for various database connection, and you can inject it by [Databases.installConnectionFactory](https://github.com/braisdom/ObjectiveSql/blob/master/core/src/main/java/com/github/braisdom/objsql/Databases.java#L147) method before application get ready.

A default data source name is called `objsql-default-datasource`, and it is used for single data source application. and you can ignore it in the simple application, but be consistent with it if your data source will be configured in a file.

**Simple application example**:

```java
public class SqliteConnectionFactory implements ConnectionFactory {

    private final String fileName;

    public SqliteConnectionFactory(String fileName) {
        this.fileName = fileName;
    }

    @Override
    public Connection getConnection(String dataSourceName) throws SQLException {
        try {
            Class.forName("org.sqlite.JDBC");
            return DriverManager.getConnection("jdbc:sqlite:./" + fileName);
        } catch (SQLException e) {
            throw e;
        } catch (Exception e) {
            throw new IllegalStateException(e.getMessage(), e);
        }
    }
}
```

```java
Databases.installConnectionFactory(new SqliteConnectionFactory(file.getPath()));
```

**Multiple data source example in SpringBoot**:

> In SpringBoot, all dependencies is injected implicitly, the data source injects into `BeanFactory` with different name. In general,  domain model knows which data source is itself, so you can assign name of   data source with `DomainModel` annotation and it accesses  database in runtime with the name.

```java
private class ApplicationConnectionFactory implements ConnectionFactory {
  
  public static final String DS_DATA_ANALYSIS = "data_analysis";
  public static final String DS_SHOPPING_MALL = "shopping_mall";

  private final ApplicationContext applicationContext;

  public ApplicationConnectionFactory(ApplicationContext applicationContext) {
    this.applicationContext = applicationContext;
  }

  @Override
  public Connection getConnection(String dataSourceName) throws SQLException {
    DataSource dataSource = (DataSource) applicationContext.getBean(dataSourceName);
    return dataSource.getConnection();
  }
}
```

```java
@Bean(name = ApplicationConnectionFactory.DS_SHOPPING_MALL)
@ConfigurationProperties("spring.objsql-datasource.shopping-mall")
public DataSource shoppingMallDataSource(){
  return DataSourceBuilder.create().build();
}
```

```java
@Bean(name = ApplicationConnectionFactory.DS_DATA_ANALYSIS)
@ConfigurationProperties("spring.objsql-datasource.data-analysis")
public DataSource dataAnalysisDataSource(){
  return DataSourceBuilder.create().build();
}
```

```java
@DomainModel(dataSource = ApplicationConnectionFactory.DS_SHOPPING_MALL)
public class Member {
    @Queryable
    @Column(updatable = false)
    private String no;

    @Queryable
    private String name;
    private Integer gender;
    private String mobile;
    private String otherInfo;

    @Relation(relationType = RelationType.HAS_MANY)
    private List<Order> orders;
}
```

```java
@DomainModel(dataSource = ApplicationConnectionFactory.DS_DATA_ANALYSIS)
public class ProductSales {
	...
}
```

