# Spring Boot Starters

Starters are used in Spring Boot to add new services and functionality to an existing Spring Boot application.

## AutoConfiguration Classes

Spring Boot looks for a `spring.factories` file in the classpath under `META-INF`.  It follows this comma-delimited format:

```java
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration,\
<your namespaced autoconfiguration>
```

Spring Boot will try to run each of these configuration classes when it bootstraps.  The success of the run depends on the presence of the dependent classes on the classpath.  The configuration code per-module looks like this:

```java
@Configuration
@ConditionalOnClass(MongoClient.class)
@EnableConfigurationProperties(MongoProperties.class)
@ConditionalOnMissingBean(type = "org.springframework.data.mongodb.MongoDbFactory")
public class MongoAutoConfiguration {
    // configuration code
}
```

The @ConditionalOnClass checks if the MongoClient class is available on the classpath and will only execute if that is true.

