# Basic Spring Web Apps

## DispatcherServlet

The DispatcherServlet is the main routing mechanism for Spring Web Apps.  The file WebContent/WEB-INF/web.xml is the serialization of the DispatcherServlet, and it is designed to identify all of the controllers and actions across the application.

[[Installing Tomcat Manually|installing Tomcat manually]]

## Helper Servlets

Any file named `*-servlet` in the WebContent/WEB-INF/ directory are helper servlets that can be referred to by the DispatcherServlet.

## @Controller

@Controller tells the DispatcherServlet that this class will respond to some requests and to register it with the DispatcherServlet.

## @RequestMapping

@RequestMapping used on a method converts the method to an action.  It notifies the controller that this action should be called in response to a specific URL being requested.

## @ComponentScan

@ComponentScan (or the web.xml tag `<context:component-scan>` will scan a package for appropriate annotations (like @Controller) and wire up the beans automatically based on the scan.

## @AutoWiring

Autowiring is when Spring tries to satisfy a bean's dependencies by finding other beans in the application that fit the original bean's requirements.  @Autowired is declared on the dependencies.  When you use autowired you no longer need to declare getters and setters.

```java
@Controller
public class WelcomeController {
  @Autowired
  private GenericWelcomeService welcomeService;
}
```

## ViewResolvers

ViewResolvers are how a 'view' is 'resolved', i.e. how Spring know what view to use when the controller's action is completed.  By default the controller will use the InternalResourceViewResolver to determine what view is to be rendered.

