# Spring JDBC

Spring JDBC will do many but not all things for the developer.  The developer only has to
* Define connection parameters
* Specific SQL commands
* Declare parameters / provide parameter values
* Operate per-iteration

Spring JDBC will handle everything else, including open/close connection, execute statement, loop through results (if any), etc.

The Spring JdbcTemplate connects to a database and executes SQL.  It uses the raw API to make boilerplate activity like open/close automatic.  Exception handling becomes more automatic, translated to exceptions in the template package so you don't have to import more specific JDBC RDBMS exception types.

Spring JDBC also hides connection pools and transaction management from the operation.

```java
public List<Organization> listOrganizations() {
  String sqlQuery = "SELECT * FROM organization";
  List<Organization> orgList = jdbcTemplate.query(sqlQuery, new OrganizationRowMapper());
  return orgList;
}
```

The three templates to focus on are in the org.springframework.jdbc.core namespace:
  * JdbcTemplate
  * namedparam.NamedParameterJdbcTemplate
  * simple.SimpleJdbcTemplate

## Spring JDBC Crud Operations

To work with the JDBC in Spring, you'll want the spring-context, spring-beans, and spring-core (just for your application) as well as the following for the database:
* mysql-connector-jdbc
* commons-dbcp2
* spring-jdbc

## DAOs

It is typical for your application to speak to a wrapper around your repository (filesystem, database, web service, etc) instead of reaching out itself.  This is a DAO (Data Access Object) pattern and it's well-tread.  The business logic communicates with the DAO interface, the database communicates with the DAO implementation, and the entire DAO layer (interface + implementation) work to fulfill the contract to both entities.

___Code to interfaces!___




