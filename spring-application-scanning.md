# Spring Application Scanning

## ComponentScan

In Eclipse, in a servlet with Spring Context, you can click the 'context' tab window and right-click the bean to add a context:component-scan to the bean.  You would add a base-package of, say, the <project namespace>.controller to pull all the controllers into the servlet.

### MVC Annotations

Along with component scanning, you can go to the servlet's 'mvc' tab and right-click the bean to add an 'annotation-driven' attribute to the bean so that it can be used in MVC architecture.