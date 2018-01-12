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

## LoggerFactory.getLogger(className)

This creates or appends a new logger to the project registered with the class given in the argument.

```java
public class MyProject {
  private static final Logger log = LoggerFactory.getLogger(MyProject.name);
}
```

## HttpServletRequest

When a request is handled by the DispatcherServlet and handed off to the correct controller, the request information is put into a HttpServletRequest object.  This object should be passed into the controller constructor.

```java
@Controller
public class MyProjectController {
  HttpServletRequest request;
  @Autowired
  public MyProjectController(HttpServletRequest request) {
    this.request = request;
  }
}
```

## ResponseEntity<ResponseType>

Literally, this is an extention of HttpEntity with an added HttpStatus, but that's not really useful.  It is the return type for a @Controller method

```java
@Controller
public class MyProjectController {
  ...
  @RequestMapping("/handle")
  public ResponseEntity<String> handle() {
    HttpHeaders responseHeaders = new HttpHeaders();
    responseHeaders.set("MyResponseHeader", "MyValue");
    return new ResponseEntity<String>("Hello World", responseHeaders, HttpStatus.CREATED);
  }
}
```

## Swagger Annotations

Example Swagger RequestMapping method (for reference):

```java
public ResponseEntity<String> endpoint(@NotNull @ApiParam(value = "value description", required = true) @Valid @RequestParam(value = "id", required = true) String identity)
```

### @ApiParam

This is a description of the parameter ("Narrating the parameter") and also describes whether it is mandatory.

### @NotNull

This is a description/validation of the parameter that the parameter cannot have a null value.

### @Valid

This is not a Swagger annotation, but a Spring one.  This makes sure the object being passed in are valid.  Here is a more illustrative example:

```java
@RequestMapping(value = "/appointments", method = RequestMethod.POST)
public String add(@Valid AppointmentForm form, BindingResult result) {
  ...
}

static class AppointmentForm {
  @NotNull @Future
  private Date date;
}
```