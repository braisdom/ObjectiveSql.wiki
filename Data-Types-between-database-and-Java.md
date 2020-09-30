Reference for a variety of database to be used in `DomainModel` definition. In `ObjectiveSql`,  the type of data that can be converted will be converted by default, includes:

| Database  Data Type (converted by JDBC driver) | Java Data Type(defined in DomainModel) |
| ---------------------------------------------- | -------------------------------------- |
| java.math.BigDecimal                           | java.lang.Long                         |
| java.lang.Long                                 | java.math.BigDecimal                   |
| java.lang.Integer                              | java.lang.Long                         |
| java.lang.Integer                              | java.math.BigDecimal                   |
| java.lang.Short                                | java.lang.Integer                      |
| java.lang.Short                                | java.lang.Long                         |
| java.lang.Short                                | java.math.BigDecimal                   |
| java.lang.Float                                | java.lang.Double                       |

> **Notice:** Conversions above is keep precision is not lost,  the data types is not included above will be as a `ClassCastException` and throw it.



Data type conversions about various database below:

#### MySQL Types and Java Data Types:

| MySQL Type Name                | JDBC Type Name         | Java Type                                                    |
| :----------------------------- | :--------------------- | :----------------------------------------------------------- |
| `BIT(1)` (new in MySQL-5.0)    | `BIT`                  | `java.lang.Boolean`                                          |
| `BIT( > 1)` (new in MySQL-5.0) | `BIT`                  | `byte[]`                                                     |
| `TINYINT`                      | `TINYINT`              | `java.lang.Boolean` if the configuration property `tinyInt1isBit` is set to `true` (the default) and the storage size is 1, or `java.lang.Integer` if not. |
| `BOOL`, `BOOLEAN`              | `TINYINT`              | See `TINYINT`, above as these are aliases for `TINYINT(1)`, currently. |
| `SMALLINT[(M)] [UNSIGNED]`     | `SMALLINT [UNSIGNED]`  | `java.lang.Integer` (regardless of whether it is `UNSIGNED` or not) |
| `MEDIUMINT[(M)] [UNSIGNED]`    | `MEDIUMINT [UNSIGNED]` | `java.lang.Integer` (regardless of whether it is `UNSIGNED` or not) |
| `INT,INTEGER[(M)] [UNSIGNED]`  | `INTEGER [UNSIGNED]`   | `java.lang.Integer`, if `UNSIGNED` `java.lang.Long`          |
| `BIGINT[(M)] [UNSIGNED]`       | `BIGINT [UNSIGNED]`    | `java.lang.Long`, if UNSIGNED `java.math.BigInteger`         |
| `FLOAT[(M,D)]`                 | `FLOAT`                | `java.lang.Float`                                            |
| `DOUBLE[(M,B)]`                | `DOUBLE`               | `java.lang.Double`                                           |
| `DECIMAL[(M[,D])]`             | `DECIMAL`              | `java.math.BigDecimal`                                       |
| `DATE`                         | `DATE`                 | `java.sql.Date`                                              |
| `DATETIME`                     | `DATETIME`             | `java.sql.Timestamp`                                         |
| `TIMESTAMP[(M)]`               | `TIMESTAMP`            | `java.sql.Timestamp`                                         |
| `TIME`                         | `TIME`                 | `java.sql.Time`                                              |
| `YEAR[(2|4)]`                  | `YEAR`                 | If `yearIsDateType` configuration property is set to `false`, then the returned object type is `java.sql.Short`. If set to `true` (the default), then the returned object is of type `java.sql.Date` with the date set to January 1st, at midnight. |
| `CHAR(M)`                      | `CHAR`                 | `java.lang.String` (unless the character set for the column is `BINARY`, then `byte[]` is returned. |
| `VARCHAR(M) [BINARY]`          | `VARCHAR`              | `java.lang.String` (unless the character set for the column is `BINARY`, then `byte[]` is returned. |
| `BINARY(M)`                    | `BINARY`               | `byte[]`                                                     |
| `VARBINARY(M)`                 | `VARBINARY`            | `byte[]`                                                     |
| `TINYBLOB`                     | `TINYBLOB`             | `byte[]`                                                     |
| `TINYTEXT`                     | `VARCHAR`              | `java.lang.String`                                           |
| `BLOB`                         | `BLOB`                 | `byte[]`                                                     |
| `TEXT`                         | `VARCHAR`              | `java.lang.String`                                           |
| `MEDIUMBLOB`                   | `MEDIUMBLOB`           | `byte[]`                                                     |
| `MEDIUMTEXT`                   | `VARCHAR`              | `java.lang.String`                                           |
| `LONGBLOB`                     | `LONGBLOB`             | `byte[]`                                                     |
| `LONGTEXT`                     | `VARCHAR`              | `java.lang.String`                                           |
| `ENUM('value1','value2',...)`  | `CHAR`                 | `java.lang.String`                                           |
| `SET('value1','value2',...)`   | `CHAR`                 | `java.lang.String`                                           |

#### MS SQL Server Types and Java Data Types:

| SQL Server Types | JDBC Types Name                         | Java  Types                  |
| :--------------- | :-------------------------------------- | :--------------------------- |
| bigint           | BIGINT                                  | long                         |
| binary           | BINARY                                  | byte[]                       |
| bit              | BIT                                     | boolean                      |
| char             | CHAR                                    | String                       |
| date             | DATE                                    | java.sql.Date                |
| datetime3        | TIMESTAMP                               | java.sql.Timestamp           |
| datetime2        | TIMESTAMP                               | java.sql.Timestamp           |
| datetimeoffset2  | microsoft.sql.Types.DATETIMEOFFSET      | microsoft.sql.DateTimeOffset |
| decimal          | DECIMAL                                 | java.math.BigDecimal         |
| float            | DOUBLE                                  | double                       |
| image            | LONGVARBINARY                           | byte[]                       |
| int              | INTEGER                                 | int                          |
| money            | DECIMAL                                 | java.math.BigDecimal         |
| nchar            | CHAR  NCHAR (Java SE 6.0)               | String                       |
| ntext            | LONGVARCHAR  LONGNVARCHAR (Java SE 6.0) | String                       |
| numeric          | NUMERIC                                 | java.math.BigDecimal         |
| nvarchar         | VARCHAR  NVARCHAR (Java SE 6.0)         | String                       |
| nvarchar(max)    | VARCHAR  NVARCHAR (Java SE 6.0)         | String                       |
| real             | REAL                                    | float                        |
| smalldatetime    | TIMESTAMP                               | java.sql.Timestamp           |
| smallint         | SMALLINT                                | short                        |
| smallmoney       | DECIMAL                                 | java.math.BigDecimal         |
| text             | LONGVARCHAR                             | String                       |
| time             | TIME1                                   | java.sql.Time1               |
| timestamp        | BINARY                                  | byte[]                       |
| tinyint          | TINYINT                                 | short                        |
| udt              | VARBINARY                               | byte[]                       |
| uniqueidentifier | CHAR                                    | String                       |
| varbinary        | VARBINARY                               | byte[]                       |
| varbinary(max)   | VARBINARY                               | byte[]                       |
| varchar          | VARCHAR                                 | String                       |
| varchar(max)     | VARCHAR                                 | String                       |
| xml              | LONGVARCHAR  LONGNVARCHAR (Java SE 6.0) | String  SQLXML               |
| sqlvariant       | SQLVARIANT                              | Object                       |
| geometry         | VARBINARY                               | byte[]                       |
| geography        | VARBINARY                               | byte[]                       |

#### Oracle Types and Java Data Types:

| SQL and PL/SQL Data Type                                     | Oracle Mapping                                       | JDBC Mapping                                |
| :----------------------------------------------------------- | :--------------------------------------------------- | :------------------------------------------ |
| `CHAR`, `CHARACTER`, `LONG`, `STRING`, `VARCHAR`, `VARCHAR2` | `oracle.sql.CHAR`                                    | `java.lang.String`                          |
| `NCHAR`, `NVARCHAR2`                                         | `oracle.sql.NCHAR` (note 1)                          | `oracle.sql.NString` (note 1)               |
| `NCLOB`                                                      | `oracle.sql.NCLOB` (note 1)                          | `oracle.sql.NCLOB` (note 1)                 |
| `RAW`, `LONG RAW`                                            | `oracle.sql.RAW`                                     | `byte[]`                                    |
| `BINARY_INTEGER`, `NATURAL`, `NATURALN`, `PLS_INTEGER`, `POSITIVE`, `POSITIVEN`, `SIGNTYPE`, `INT`, `INTEGER` | `oracle.sql.NUMBER`                                  | `int`                                       |
| `DEC`, `DECIMAL`, `NUMBER`, `NUMERIC`                        | `oracle.sql.NUMBER`                                  | `java.math.BigDecimal`                      |
| `DOUBLE PRECISION`, `FLOAT`                                  | `oracle.sql.NUMBER`                                  | `double`                                    |
| `SMALLINT`                                                   | `oracle.sql.NUMBER`                                  | `int`                                       |
| `REAL`                                                       | `oracle.sql.NUMBER`                                  | `float`                                     |
| `DATE`                                                       | `oracle.sql.DATE`                                    | `java.sql.Timestamp`                        |
| `TIMESTAMP``TIMESTAMP WITH TZ``TIMESTAMP WITH LOCAL TZ`      | `oracle.sql.TIMESTAMP`                               | `java.sql.Timestamp`                        |
| `INTERVAL YEAR TO MONTH``INTERVAL DAY TO SECOND`             | `String` (note 2)                                    | `String` (note 2)                           |
| `ROWID`, `UROWID`                                            | `oracle.sql.ROWID`                                   | `oracle.sql.ROWID`                          |
| `BOOLEAN`                                                    | `boolean` (note 3)                                   | `boolean` (note 3)                          |
| `CLOB`                                                       | `oracle.sql.CLOB`                                    | `java.sql.Clob`                             |
| `BLOB`                                                       | `oracle.sql.BLOB`                                    | `java.sql.Blob`                             |
| `BFILE`                                                      | `oracle.sql.BFILE`                                   | `oracle.sql.BFILE`                          |
| Object types                                                 | Generated class                                      | Generated class                             |
| SQLJ object types                                            | Java class defined at type creation                  | Java class defined at type creation         |
| `OPAQUE` types                                               | Generated or predefined class (note 4)               | Generated or predefined class (note 4)      |
| `RECORD` types                                               | Through mapping to SQL object type (note 5)          | Through mapping to SQL object type (note 5) |
| Nested table, `VARRAY`                                       | Generated class implemented using `oracle.sql.ARRAY` | `java.sql.Array`                            |
| Reference to object type                                     | Generated class implemented using `oracle.sql.REF`   | `java.sql.Ref`                              |
| `REF CURSOR`                                                 | `java.sql.ResultSet`                                 | `java.sql.ResultSet`                        |
| Index-by tables                                              | Through mapping to SQL collection (note 6)           | Through mapping to SQL collection (note 6)  |
| Scalar (numeric or character)Index-by tables                 | Through mapping to Java array (note 7)               | Through mapping to Java array (note 7)      |
| User-defined subtypes                                        | Same as for base type                                | Same as for base type                       |

#### PostgreSQL Types and Java Data Types:

| JDBC Type            | PostgreSQL Type        | Java Data Type                             |
| -------------------- | ---------------------- | ------------------------------------------ |
| INTEGER              | INT4                   | java.lang.Integer                          |
| TINYINT, SMALLINT    | INT2                   | java.lang.Integer                          |
| BIGINT               | INT8                   | java.lang.Long                             |
| REAL                 | FLOAT4                 | java.lang.Float                            |
| DOUBLE, FLOAT        | FLOAT8                 | java.lang.Double (Float is same as double) |
| DECIMAL, NUMERIC     | NUMERIC                | java.math.BigDecimal                       |
| CHAR                 | BPCHAR                 | java.lang.String                           |
| VARCHAR, LONGVARCHAR | VARCHAR                | java.lang.String                           |
| DATE                 | DATE                   | java.sql.Date                              |
| TIME                 | TIME, TIMETZ           | java.sql.Timestamp                         |
| TIMESTAMP            | TIMESTAMP, TIMESTAMPTZ | java.sql.Timestamp                         |
| BINARY               | BYTEA                  | byte[](primitive)                          |
| BOOLEAN, BIT         | BOOL                   | java.lang.Boolean                          |
| Types.REF            | REFCURSOR              | java.sql.ResultSet                         |
| Types.OTHER          | UUID                   | java.util.UUID                             |
| Types.SQLXML         | XML                    | java.sql.SQLXML                            |