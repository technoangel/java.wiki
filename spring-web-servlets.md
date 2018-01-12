# Spring Web Servlets

## DispatcherServlet

The DispatcherServlet is the main routing mechanism for Spring Web Apps.  The file WebContent/WEB-INF/web.xml is the serialization of the DispatcherServlet, and it is designed to identify all of the controllers and actions across the application.

[[Installing Tomcat Manually|installing Tomcat manually]]

## Helper Servlets

Any file named `*-servlet` in the WebContent/WEB-INF/ directory are helper servlets that can be referred to by the DispatcherServlet.