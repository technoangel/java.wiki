# Annotation Dictionary

## @Controller

@Controller tells the DispatcherServlet that this class will respond to some requests and to register it with the DispatcherServlet.

## @RequestMapping

@RequestMapping used on a method converts the method to an action.  It notifies the controller that this action should be called in response to a specific URL being requested.

## @ComponentScan

@ComponentScan (or the web.xml tag `<context:component-scan>` will scan a package for appropriate annotations (like @Controller) and wire up the beans automatically based on the scan.

## @AutoWiring

Autowiring is when Spring tries to satisfy a bean's dependencies by finding other beans in the application that fit the original bean's requirements.  @Autowired is declared on the dependencies.

```java
@Controller
public class WelcomeController {
  @Autowired
  private GenericWelcomeService welcomeService;
}
```

Autowiring is not necessary anymore if a bean implements a single constructor.  It is implied that it would use Autowiring to populate its dependencies.  If there are more than one constructor, you can use @Autowire to declare your argument-accepting constructors, but they need to have it if you are planning to use annotations to populate the instance.

When you use Autowired you no longer need to declare getters and setters.

## @Value

Properties are name/value pairs.  You can read properties from a file (like a config file).  