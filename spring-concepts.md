# Spring Concepts

## 30K View of the Application

Spring (and especially Spring Boot) are built in a way where dependencies 'hang off' the main application and are injected into the things that use them.  Spring itself [[says|https://docs.spring.io/spring-boot/docs/1.5.9.RELEASE/reference/htmlsingle/#using-boot-locating-the-main-class]] that main should be above the rest of the application.  This is because @EnableAutoConfiguration and @ComponentScan can slurp up all the necessary packaged dependencies from the sub-packages.  This also means your application code itself is probably very small.  Everything the application truly needs to run is found in these sub-packages, and they have been implemented without real consideration for the type of bootstrapping application they will be run in (at least at the beginner level).

```java
package com.example.myproject;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableAutoConfiguration
@ComponentScan
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

}
```

## Java-Based Configuration

Spring Boot has a favoritism for Java-Based, annotation configuration, using @Configuration instead of an XML file.  Mostly the class with a `main` method is the primary `@Configuration` class as well, like (above).  You can use `@ImportResources` to pull in an XML.

## Spring Beans and Dependency Injection

Using `@ComponentScan` for finding beans and `@Autowired` for constructor injection is a handy rule-of-thumb for Spring Boot applications. Using @ComponentScan at the top level means all the objects of @Component, @Service, @Repository, etc... beans will be automatically registered as Spring Beans.
