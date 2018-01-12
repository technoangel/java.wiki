## @SpringBootApplication 

@SpringBootApplication is a macro for @Configuration, @EnableAutoConfiguration, and @ComponentScan.  It was rolled up because of how common these three annotations were used in Spring applications.

You can still override, say, @ComponentScan, by including a subsequent declaration underneath

```java
@SpringBootApplication
@ComponentScan(basePackages = {"package_1", "package_2"})
```

## CommandLineRunner

This is an interface for drawing command-line options into your Spring application.  It is a functional interface with the single `#run` method to be overridden.

