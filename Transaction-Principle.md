Transaction in `ObjectiveSql` is only a methods change ingeniously, it will be ignored at coding and works well in runtime, you can know detail implementation by below example:

#### The original definition

```java
@DomainModel
public static class Order {
  private String no;
  private Integer memberId;
  private Float amount;
  private Float quantity;

  @Transactional
  public static void makeOrder(Order order, OrderLine... orderLines) throws SQLException {
    Order.create(order, false);
    OrderLine.create(orderLines, false);
  }
}
```

> A new annotation `Transactional` indicates the method will be invoked around database transaction.

#### The codes generated automatically in `Order.class`

```java
@Transactional
public static void makeOrderInTransaction(Domains.Order order, 
                                Domains.OrderLine... orderLines) throws SQLException {
  create(order, false);
  Domains.OrderLine.create(orderLines, false);
}

public static void makeOrder(Domains.Order order, 
                             Domains.OrderLine... orderLines) throws SQLException {
  Connection connection = null;

  try {
    // The "objsql-default-datasource" is defined in Transaction annotation,
    // By default, it is the value of ConnectionFactory.DEFAULT_DATA_SOURCE_NAME
    connection = Databases
      .getConnectionFactory().getConnection("objsql-default-datasource");
    connection.setAutoCommit(false);
    Databases.setCurrentThreadConnection(connection);
    makeOrderInTransaction(order, orderLines);
    connection.commit();
  } catch (SQLException var7) {
    DbUtils.rollback(connection);
    throw var7;
  } finally {
    Databases.clearCurrentThreadConnection();
    DbUtils.closeQuietly(connection);
  }

}
```

> As you can see,  The `makeOrder` method body is changed to full transaction control logic, and the original method is renamed to `makeOrderInTransaction`