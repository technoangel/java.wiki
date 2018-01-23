## File-Based Configuration

Properties are name/value pairs.  Properties are defined in a configuration file like "<something>.properties".  Beans can have their properties set by many methods, such as the file configuration method or by annotation.  The properties typically look like this:

```text
org.myValue=1234
org.nameValue=Eric
```

#### src/main/resources

> Spring will assume things like XXX.properties to be located in the src/main/resources directory.  This direction should not be included in the bean definition, and indeed will tell you the file cannot be found (because it will be looking for the directory starting IN the directory, which is incorrect).

### File-based properties

This is where the properties are set in the bean definition XML file after reading in the properties file.  The XML setters typically look like this:

```xml
<bean id="org" class="com.technoangel.appdemo.Organization">
  <constructor-arg value="${org.nameValue}" name="name"></constructor-arg>
  <property value="${org.myValue}" name="people"></property>
</bean>
```

### Annotation-based properties

This is value set in the code.  By removing the property from the XML definition and including the @Value in the 
code, the value gets picked up when the bean is instantiated.

```java
public class Org {

  @Value("${org.nameValue}")
  String nameValue;

}
```

### Using @Value with setters

You can also mark up a setter to define the value in the bean.  This means adding both @Autowired to the method and @Value to the setter property

```java
@Autowired
public void setSlogan(@Value("${org.slogan}") String slogan) {
  this.slogan = slogan;
}
```

## Class-Based Configuration

Instead of having a bean definition XML file (like beans.cp), you can define a class that will provide configuration information.  Using @Configration on a class says that the class will define beans for the application.  The beans defined will be marked up with @Bean.

```java
@Configuration
@ComponentScan(basePackage="org.technoangel.springapp")
@PropertySource(value={"classpath:properties/XXX.properties"})
public class PropertyConfig {
  @Bean
  public static PropertySourcesPlaceholderConfigurer propertySourcesPlaceholderConfigurer() {
	  return new PropertySourcesPlaceholderConfigurer();
  }
}
```

### @Configuration

This identifies the class as defining the beans for the container.  This is the powerhouse because this annotation actually authorizes the class to put beans in the container.

### @ComponentScan

This can be used in conjunction with @Configuration to identify the packages needed to instantiate the beans, allowing for their declarations to be read by the container.

### @PropertySource(value="classpath:properties/XXX.properties")

This identifies which file has the properties that need to be implemented by the beans.

### @EnableWebMvc

This is to enable a Web MVC Java Spring configuration.  It is a replacement for <mvc:annotation-driven> tag in XML.

### @Bean

Identifies a Spring bean.  Just like the <bean.../> tag in the XML file config.

### PropertySourcesPlaceholderConfigurer

This is a return type for the application configuration

#### Using Environment in a Bean

> Using the `@Autowired` annotation on a `private Environment env` variable will make environment information available to the bean - like the properties we inserted using @Configuration

```java
public class Organization {

  var data;

  @Autowired
  public String title() {
    data = env.getProperty("data");
    return data + " > retrieved";    
  }
}