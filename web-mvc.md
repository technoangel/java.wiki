# Web MVC

The @EnableWebMvc adds a web context to the beans in the container.

## WebMvcConfigurer

### UrlBasedViewResolver

The UrlBasedViewResolver method implements how to respond to web traffic after the business logic is concluded.  The developer sets the prefix, suffix, and view class in the WebMvcConfigurer-implementing class and these settings inform controller responses.
* UrlBasedViewResolver - resolves the view based on the URL forming the request.
* InternalResourceViewResolver - subclass of UrlBasedViewResolver that provides beans as attributes to the JSP (more like Rails)

If you use UrlBasedViewResolver, you can then follow up with any subclass as the specific technology to implement (like InternalResourceViewResolver).

## WebMvcInitializer

Where the WebMvcConfigurer provides infrastructure instructions to the Web MVC application, the WebMvcInitializer identifies the structural components of the web application.  The #onStartup method requires a servletContext object, that being the web container for the application (there is only one servletContext per application).  The initializer registers the configuration with the application context.  

```java
public class WebMvcInitialiser implements WebApplicationInitializer {

  @Override
  public void onStartup(ServletContext servletContext) throws ServletException {
    AnnotationConfigWebApplicationContext rootContext = new AnnotationConfigWebApplicationContext();	
    rootContext.register(WebMvcConfig.class);
		
    ServletRegistration.Dynamic registration = servletContext.addServlet("dispatcher", new DispatcherServlet(rootContext));
    registration.addMapping("/");
    registration.setLoadOnStartup(1);
  }
}
```
