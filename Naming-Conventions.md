By default, `ObjectiveSql` uses some naming conventions to find out how the mapping between models and database tables should be created. It will pluralize your class names to find the respective database table. So, for a Java class `Member`, you should have a database table called `members`. 

The `ObjectiveSql` pluralization mechanisms are very powerful, being capable of pluralizing (and singularizing) both regular and irregular words. When using class names composed of two or more words, the domain model class name should follow the Java conventions, using the CamelCase form, while the table name must contain the words separated by underscores. Examples:

* Domain Model Class - Singular with the first letter of each word capitalized (e.g., `OrderLine`).
* Database Table - Plural with underscores separating words (e.g., `order_lines`).

| Model / Class | Table / Schema |
| :------------ | :------------- |
| `Article`     | `articles`     |
| `LineItem`    | `line_items`   |
| `Deer`        | `deers`        |
| `Mouse`       | `mice`         |
| `Person`      | `people`       |

The Java field will be camelized into underscore as the database column name. Example:

| Member Class  | Table / Column |
| :------------ | :------------- |
| `name`        | `name`         |
| `restisterAt` | `restister_at` |

In relation mapping, naming conventions include the foreign key and foreign field. Example:


![](https://github.com/braisdom/ObjectiveSql/blob/master/doc/relation_mapping.png)

- Relations mapping must contain field mapped with foreign key in related class and contain the collectional field to hold records queried.
- By default, foreign key named with class name underscored and suffix with "_id"
- One to many, Pluralize the field name which holds records queried 
