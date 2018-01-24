# @RequestMapping and @RequestParams

This is the contract between your webapp and the outside world.  It is the logic the user wants to execute and the parameters that the user is willing to provide.

## @RequestParams

The @RequestParams annotation binds request parameters to a method argument in the controller.

### Required

This @RequestParams attribute (default = true) says that requests should have this parameter when they are incoming to the DispatcherServlet.

`@RequestParam(name="empcount", required=false)`

For convenience, when @RequestParams is used on a Map<String, String> or MultiValueMap<String, String> argument, the map is populated with all the request parameters.

## @RequestMapping

If the annotation @RequestMapping is used on a controller, the value given to that annotation is assumed by the controller, and if @RequestMapping(value="/base/url/here"), a call to "/base/url/here/xyz" will be routed to the #xyz method of the annotated controller (with an internal method also using the "/xyz" @RequestMapping annotation.

```java
@RequestMapping(value="/requestMappingAndParamDemo")  // establish virtual subdomain
@Controller
public class RequestMappingAndParamDemoController {
  private static Logger LOGGER = LoggerFactory.getLogger(RequestMappingAndParamDemoController.class);
	
  @RequestMapping(value="/home")  // establish endpoint within virtual subdomain
  public String home() {
    return "requestMappingAndParamHome";
  }
}
```

