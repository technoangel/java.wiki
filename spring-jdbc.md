# Spring JDBC

Spring JDBC is a connection made with some database source.  It takes an SQL statement and processes it through the connection, delivering it to the database source.  Spring JDBC will do many but not all things for the developer.  The developer still has to:
* Define connection parameters
* Specific SQL commands
* Declare parameters / provide parameter values
* Operate per-iteration

Spring JDBC will handle everything else, including open/close connection, execute statement, loop through results (if any), etc.

The Spring JdbcTemplate class connects to a database and executes SQL on the developer's behalf.  It uses the raw API to make boilerplate activity like opening & closing connections automatic.  Exception handling becomes more automatic, translated to exceptions in the template package so you don't have to import more specific JDBC RDBMS exception types.

Also, the RowMapper class maps a row of the database to the (de)serialization of an object.  Each RowMapper is instructed by the developer on how to conduct this (de)serialization.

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

It is typical for your application to speak to a wrapper around your repository (filesystem, database, web service, etc) instead of reaching out itself.  This is a DAO (Data Access Object) pattern and it's well-tread.  The business logic communicates with the DAO interface, the database communicates with the DAO implementation, and the entire DAO layer (interface + implementation) works to fulfill the contract to both entities.

### DAO Interface

_**Code to interfaces!**_

For a simple application, your DAO might implement CRUD operations as well as manage the data source connection.  Your interface should describe the typical operations you will perform with your data (open, close, index, create, delete, etc...)

### DAO RowMapper

RowMapper is an implementation for the JdbcTemplate#RowMapper to map rows to objects.  This doesn't really help.  Really, defining a RowMapper means that it can be used by whatever your DAO is to convert from incoming data (row in the database, JSON from the webservice) to business logic (populate fields in your domain model).  This class is co-located with the dao implementation.

```java
public class OrganizationRowMapper implements RowMapper<Organization> {

        // rs - set of rows returned
        // rownum - number of rows returned
	public Organization mapRow(ResultSet rs, int rownum) throws SQLException {
		Organization org = new Organization();
		
		org.setId(rs.getInt("id"));
		org.setCompanyName(rs.getString("company_name"));
		org.setYearOfIncorporation(rs.getInt("year_of_incorporation"));
		org.setPostalCode(rs.getString("postal_code"));
		org.setEmployeeCount(rs.getInt("employee_count"));
		org.setSlogan(rs.getString("slogan"));
		
		return org;
	}

}
```

### DAO Implementation Class

The DAO Implementation class will flesh out the interface by using the Spring JDBC and the defined RowMapper.

The connector is the driver and the model information for connecting to a repository.  In Rails this database connection information was combined into Gems and defined in the `database.yml` file.  We are looking at Connector/J as our MySQL driver.  The Connector/J takes a string for the database location:

`jdbc:mysql://localhost:3306/sakila`

Now make a Spring bean using the org.apache.commons.dbcp2.BasicDataSource that will be wired up to the MySql data source (username, password, driverClassName, and url).  This bean will be used as the reference point to the database.

## Converting from XML to Annotations

In the example I've been working with, I have 2 beans in XML: a data source bean and a DAO implementation bean.  I  was instructed to remove the DAO implementation bean from the XML and make the application work using annotations.  This is what I did:
1.  Remove from XML
*  Comment out the DAO implementation bean from the XML.
*  Add a <context:component-scan> tag with the base package being the base package of the application: com.lab49.springdemo
2.  Add annotations
*  Add a `@Repository` annotation with the name of the bean (`orgDao`) to the DAO implementation class.
*  Add the `@Autowired` annotation to the setDataSource setter method.  This will enable the DAO implementation bean to have its data source dependency wired when the context is built.

## Spring JDBC Exception Handling

Spring JDBC does not propagate database errors, but instead the DAO emits its own DataAccessException objects to keep the information about whatever persistence technology is being used away from the business logic, enforcing decoupling.  The exception should be caught in the business logic and not at all in the persistence layer, so handle the exception outside the DAO.

## Using Named Parameters in JDBC Template

__Some of this information will be covered in the [[Spring Concepts|spring concepts]] section.__

We can remove named DAO Implementation information from the @Repository annotation if we plan to implement Autowiring.  When we autowire the implementation, Spring will inject the right beans in the right place.

The NamedParameterJdbcTemplate is an improvement over the JdbcTemplate to use parameters with names like placeholders.

**Original:**
```java
String sqlQuery = "INSERT INTO organization " +
		  "(company_name, year_of_incorporation, postal_code, employee_count, slogan) " +
	          "VALUES (?, ?, ?, ?, ?)";
Object[] args = new Object[] {
                  org.getCompanyName(), 
                  org.getYearOfIncorporation(), 
                  org.getPostalCode(), 
                  org.getEmployeeCount(), 
                  org.getSlogan()
};
		
// Update returns how many rows affected.  Create should affect one record
return jdbcTemplate.update(sqlQuery, args) == 1;
```

**Named:**
```java
SqlParameterSource beanParams = new BeanPropertySqlParameterSource(org);
String sqlQuery = "INSERT INTO organization " +
	          "(company_name, year_of_incorporation, postal_code, employee_count, slogan) " +
	          "VALUES (:companyName, :yearOfIncorporation, :postalCode, :employeeCount, :slogan)";
return jdbcTemplate.update(sqlQuery, beanParams) == 1;
```

Now when using the named parameters, you might need to pass a set of parameters to the source, such as to find a specific row in the database.  This will require the initialization of a `MapSqlParameterSource(mapKey, mapValue)` instance and its use in a `NamedParameterJdbcTemplate#queryForObject(sql, _map_, mapper)` call.

```java
SqlParameterSource params = new MapSqlParameterSource("ID", id);
```

So if we want to use a source that corresponds to a bean, the developer can use a BeanPropertySqlParameterSource(bean).  If the developer needs a set of properties to find something, then the use case is to call on MapSqlParameterSource(mapOfProperties).  Another way to say this is that if you're using beans, you can autopopulate the mappings with BeanPropertySqlParameterSource.  If you need to manually provide a mapping, you can use MapSqlParameterSource.

```java
// with bean
public boolean create(Organization org) {
  SqlParameterSource beanParams = new BeanPropertySqlParameterSource(org);
  ...
}

// without bean
public Organization getOrganization(Integer id) {
  SqlParameterSource params = new MapSqlParameterSource("ID", id);
  ...
}
```

If you need the underlying JDBC connection, you can call `NamedParamsJdbcTemplate#getJdbcOperations()` method on the named param instance.

