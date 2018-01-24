# @RequestMapping and @RequestParams

This is the contract between your webapp and the outside world.  It is the logic the user wants to execute and the parameters that the user is willing to provide.

## @RequestParams

The @RequestParams annotation binds request parameters to a method argument in the controller.

### Required

This @RequestParams attribute (default = true) says that requests should have this parameter when they are incoming to the DispatcherServlet.

`@RequestParam(name="empcount", required=false)`

