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

## C Namespacing (inline constructor)

XML is nice to work with when you are defining beans, but sometimes you will work with C namespaces as well.  They are enabled in the XML bean declaration file.  You have to enable C namespacing in the XML bean declaration file, most easily by adding it through the Eclipse editor's 'Namespaces' tab window.

Adding a reference involves using `c:<identifier>-ref="<bean id>"`.

```xml
<bean id="myorg" class="com.spring.domain.Organization" 
  c:companyName="BMW" 
  c:yearOfIncorporation="1930"
  c:address-ref="address"
/>
```

## P Namespace (inline properties)

Just as the C namespace allowed inline attributes for constructors, P namespace allows bean attributes (setters) instead of nested attributes.  Also like the C namespace, you have to enable P namespacing in the XML bean declaration file via the Eclipse editor's 'Namespaces' tab window.

```xml
<bean id="myorg" class="com.lab49.springdemo.domain.Organization"
  p:companyName="BMW" 
  p:yearOfIncorporation="1930"
  p:address-ref="address" 
/>
```

