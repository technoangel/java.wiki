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

ViewResolvers are how a 'view' is 'resolved', i.e. how Spring know what view to use when the controller's action is completed.  By default the controller will use the InternalResourceViewResolver to determine what view is to be rendered.  When the controller is returning a String, that string will be considered the name of the view that is to be retrieved and rendered (in the WEB-INF/views/<String>.jsp location).

```java
@RequestMapping("/")
public String doWelcome(Model model) {
  ...
  return "welcomeIndex";
}
```
## JSPs interpolation

JSPs interpolate controller-model values using ${...} 

[[Spring Lifecycle|spring lifecycle]]  

## ComponentScan

In Eclipse, in a servlet with Spring Context, you can click the 'context' tab window and right-click the bean to add a context:component-scan to the bean.  You would add a base-package of, say, the <project namespace>.controller to pull all the controllers into the servlet.

### MVC Annotations

Along with component scanning, you can go to the servlet's 'mvc' tab and right-click the bean to add an 'annotation-driven' attribute to the bean so that it can be used in MVC architecture.

[[Bean Scopes|bean scopes]]

## Bean Factories

### Static Factory Methods

Static factory methods are used to create a bean using business logic as well as arguments.  This is a well-documented design pattern around private constructors.

```java
public class Organization {
	
  private String companyName;
  private int yearOfIncorporation;
	
  private Organization(String companyName, int yearOfIncorporation) {
    this.companyName = companyName;
    this.yearOfIncorporation = yearOfIncorporation;
  }
	
  public static Organization createInstance(String companyName, int yearOfIncorporation) {
    System.out.println("Invoking static factory method");
    return new Organization(companyName, yearOfIncorporation);
  }
  ...
}

```