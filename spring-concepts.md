# Spring Concepts

## What the hell is a Spring Bean??!!

This has caused me no end of frustration because it seems to be everything and in every way discussed as 'normal', but it's not.

My problem is I'm coming from Rails back to Java.

In Rails, you define classes.  The routes table identifies the controllers being wired up, and calls go based on those wirings.  The models are all available based on the demands of the controller, services are available to be instantiated as demanded by the controller, and everything works like it's supposed to.  The namespaces keep everything separated, but the classes are available on demand.

This is a utopia that Spring is set against.

Spring applications require _context_.  This is the context that you build on every "Run As Java Application" project you build in Spring.  That context includes all the objects you can use in your project.  A Spring bean _(seems?)_ to be all of the instances of objects you have when your project runs.  Let me talk about a basic example from the database exercise:

```java
public static void main(String[] args) {
  // Create application context
  ApplicationContext ctx = new ClassPathXmlApplicationContext("beans-cp.xml");
		
  // Create the bean
  OrganizationDAO dao = (OrganizationDAO)ctx.getBean("orgDao");
		
  // Get all orgs
  List<Organization> orgs = dao.getAllOrganizations();
		
  // Print orgs out
  for(Organization org : orgs) {
    System.out.println(org);
  }
		
  // Close context
  ((ClassPathXmlApplicationContext) ctx).close();
}
```

Combine this information with the XML project context:

```xml
<beans ...>
  <bean id="ds" class="org.apache.commons.dbcp2.BasicDataSource">
    <property name="username" value="${jdbc.username}"></property>
    <property name="password" value="${jdbc.password}"></property>
    <property name="driverClassName" value="${jdbc.driverClassName}">
    </property>
    <property name="url" value="${jdbc.url}"></property>   
  </bean>
  <bean id="orgDao" class="com.lab49.springdemo.daoimpl.OrganizationDAOImpl">
    <property name="dataSource" ref="ds"></property>
  </bean>
  <context:property-placeholder location="organization.properties" />
</beans>
```

So when the application begins, the first line slurps up all the configuration in the XML file and creates both beans (a data source object with state and a DAO implementation object with state).  Remember again that these 'beans' are application object instances where the initial settings are blueprinted and wired up.  The DAO implementation object (DAO bean) is wired up with the data source bean (DS bean) and spring handles those dependencies.

Now our application processes line 2 of main().  These beans 'exist' in a registry of beans, and the application wants to use one, so it tells the application context to retrieve one of these instantiated beans.  Specifically the DAO bean, containing a data source bean.  But remember, the bean is just an available, already-wired object.  That's it.

The third and so on lines tell the bean to perform operations, or to retrieve values, or whatever.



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

Spring can only inject beans into things that are themselves beans.  In the whole "bean is an instance that Spring can handle" heuristic, this makes sense.  The container is the sandbox, and if the Java classes don't become beans, they are ephemeral in the sandbox with no weight or bearing at all.  So your app should be a @Component at the minimum.

## Spring Beans and Dependency Injection

Using `@ComponentScan` for finding beans and `@Autowired` for constructor injection is a handy rule-of-thumb for Spring Boot applications. Using @ComponentScan at the top level means all the objects of @Component, @Service, @Repository, etc... beans will be automatically registered as Spring Beans.
