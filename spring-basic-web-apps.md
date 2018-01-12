# Basic Spring Web Apps

## DispatcherServlet

The DispatcherServlet is the main routing mechanism for Spring Web Apps.  The file WebContent/WEB-INF/web.xml is the serialization of the DispatcherServlet, and it is designed to identify all of the controllers and actions across the application.

[[Installing Tomcat Manually|installing Tomcat manually]]

## Helper Servlets

Any file named `*-servlet` in the WebContent/WEB-INF/ directory are helper servlets that can be referred to by the DispatcherServlet.

[[Spring Annotations|spring annotations]]

[[Spring Views|spring views]]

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