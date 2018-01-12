## @SpringBootApplication 

@SpringBootApplication is a macro for @Configuration, @EnableAutoConfiguration, and @ComponentScan.  It was rolled up because of how common these three annotations were used in Spring applications.

You can still override, say, @ComponentScan, by including a subsequent declaration underneath

```java
@SpringBootApplication
@ComponentScan(basePackages = {"package_1", "package_2"})
```

## CommandLineRunner

This is an interface for drawing command-line options into your Spring application.  It is a functional interface with the single `#run` method to be overridden.

```java
public class MyProject implements CommandLineRunner {
  @Override
  public void run(String... arg0) throws Exception {
    ...
  }
}
```

## SpringApplication

This is the main Spring executor, taking your SpringBootApplication and issuing containers and bootstrapping your project

```java
public class MyProject implements CommandLineRunner {
  @Override
  public void run(String... arg0) throws Exception {
    ...
  }

  public static void main(String[] args) throws Exception {
    new SpringApplication(MyProject.class).run(args);
  }
}
```

## Jackson

Jackson is a library to handle xml and JSON.  It provides good ways to de/serialize objects, read files, etc.

### ObjectMapper

The Jackson ObjectMapper is used specifically to de/serialize objects to/from JSON. 

```java
final ObjectMapper mapper = new ObjectMapper();
MyValue value = new MyValue();
File newState = new File("my-stuff.json");

mapper.writeValue(newState, value);  // writes JSON serialization of MyValue instance.

MyValue older = mapper.readValue(new File("my-older-stuff.json"), MyValue.class);
```

## @Controller

@Controller is a @Component and is used on a class for autodetection that the class will handle some Spring web requests.  Typically used in combination with @RequestMapping annoations on some of the class methods to identify which requests will be handled.

```java
@Controller
public class MyProjectController implements ProjectApi {
  ...
}
```