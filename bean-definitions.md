# Bean Definitions

## XML Namespacing

The default bean definition language is XML.

```xml
<bean id="myorg" class="com.lab49.springdemo.domain.Organization">
  <constructor-arg value="BMW" name="companyName"></constructor-arg>
  <constructor-arg value="3453" name="yearOfIncorporation">
  </constructor-arg>
</bean>
```

## C Namespacing

XML is nice to work with when you are defining beans, but sometimes you will work with C namespaces as well.  They are enabled in the XML bean declaration file.  

Adding a reference involves using `c:<identifier>-ref="<bean id>"`.

```xml
<bean id="myorg" class="com.spring.domain.Organization" 
  c:companyName="BMW" 
  c:yearOfIncorporation="1930"
  c:address-ref="address"
/>
```