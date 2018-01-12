# UDemy Master's Class on Java Spring Boot

I will break things out as they get too verbose, to keep this topical.

> My Question is...Rails doesn't need this much config.  I know Rails does a lot for you, but how to conceptually map the same application between the two languages and infrastructures is tough to conjure.



[[Spring Terminology|spring terminology]]  

## Maven

We use Maven for our builds because it seems to be how everyone does it.  Maven is a build tool that uses the POM.XML file to identify all project information including plugins and dependencies.

## Container definition types

FileSystemXMLApplicationContext lets you define an XML file anywhere to configure the application.
ClassPathXMLApplicationContext lets you define the same file in your src/main/resources folder.

## Bean Definitions

Basic bean definitions look a lot like components in HTML.

```java
  <bean id="myOrg" class="com.technoangel.project.Organization"></bean>
```

## Manually Including Spring

If you are just playing around with the Spring IoC and Dependency Injection, you only need to declare the org.springframeworks Maven modules ['core, 'beans', 'context']

## Bean Declaraions
Bean declarations in basic Spring apps have no annotations or special markup.  The POJO is just available.

## Packages

Namespacing things is important.  Try to namespace by functional component.

## Bean Dependency Injection

To set anything more complex than a primitive type, you must create a bean of the class (instantiate) and then place that instance in the higher-level instance.



