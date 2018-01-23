# Java Spring Web MVC application

This is based on the `spring-mvc-java-config-demo` project, which itself is an annotated version of the `spring-mvc-demo-1` project.

This project moved all the configuration from XML-based to annotation based while maintaining the base functionality of a Hello World application, and as such is an excellent primer for Web MVC and the most necessary annotations.

## "Given" code units.

The WelcomeController.java, WelcomeService.java, GenericWelcomeService.java, and WEB-INF/views/welcomeNew.jsp files are all 'stock', meaning their beans or code conduct their operation regardless of the type of container context we are trying to utilize.

## Add WebMvcContext

In the <base package>.config package, you will place a blank WebMvcConfig.java class and a blank WebMvcInitializer.java class.

### WebMvcConfig.java

WebMvcConfig.java implements the WebMvcConfigurer superclass and provides instructions for the project infrastructure.  At this point, all we need to wire up is what technology we will use for resolving views.  We will use the UrlBasedViewResolver because it is the superclass for all other view-resolving technology.

> All MVC frameworks provide a way of working with views.
>
>Spring does that via the view resolvers, which enable you to render models in the browser without tying the implementation to a specific view technology.
>
>The ViewResolver maps view names to actual views.
>
>And the Spring framework comes with quite a few view resolvers e.g. InternalResourceViewResolver, XmlViewResolver, ResourceBundleViewResolver and a few others.

```java
package com.lab49.springdemo.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
import org.springframework.web.servlet.view.JstlView;
import org.springframework.web.servlet.view.UrlBasedViewResolver;

@Configuration
@ComponentScan("com.lab49.springdemo")
@EnableWebMvc
public class WebMvcConfig implements WebMvcConfigurer {
	
	@Bean
	public UrlBasedViewResolver urlBasedViewResolver() {
		UrlBasedViewResolver resolver = new UrlBasedViewResolver();
		resolver.setPrefix("/WEB-INF/views/");
		resolver.setSuffix(".jsp");
		resolver.setViewClass(JstlView.class);
		return resolver;
	}
}
```

So here we identify that:
* @Configuration - this class will provide configuration information to the Spring container.
* @ComponentScan - parse all definitions in the package "com.lab49.springdemo" and translate the @Component (and derivatives like @Service and @Controller) to Spring beans.
* @EnableWebMvc - identifies this Spring application as a web MVC application, recognizing things like @Controller annotations as having actions instead of methods and tying @RequestMapping annotations to the DispatcherServlet.
* implement WebMvcConfigurer - this interface provides many stock methods for tying the configuration into the servlet for a web application.  This reduces your boilerplate and tags your application.
* @Bean - this registers that the following action will return a bean.  This is used in @Configuration classes to identify the beans that will be provided.  In this example, when the application reads in the configuration by component scanning, it will also create a new UrlBasedViewResolver as needed by running this method and registering the resulting instance as a bean.
* new UrlBasedViewResolver - this is the technology we have chosen for this application.  UrlBasedViewResolver is the superclass for all other view resolvers.  For instance, the InternalResourceViewResolver inherits from UrlBasedViewResolver and adds logic to make it easier to use beans in the view.
* setPrefix - this says to use the following directory off the WebContent directory for finding the correct view.
* setSuffix - this says to use the following file extensions for finding the correct view.
* setting setPrefix and setSuffix - These are used to reduce declarations for the appropriate view needed in the controller.  Identifying "WEB-INF/views/<viewname>.jsp" every time can be prone to errors.
* JstlView.class - this lets the view resolver know to process the related views as a JavaServerPages Standard Tag Library type, as opposed to Tiles or something else.

