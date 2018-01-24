# Spring MVC Pattern Implementation

## DispatcherServlet

The DispatcherServlet is the main 'greeting place' or 'portal' for web traffic in Spring.  This is where every request is routed and every response is delivered.

## Handler Mapping

Spring Handlers and Handler Methods take the actual request.  All controllers are handlers, but not all handlers are controllers (but most are).  Handler Mapping is an implementation of a HandlerMapping interface, and it returns the configured Handler and HandlerMethod for a request.  HandlerMappings are used by the DispatcherServlet to determine what code is handling what request.

## Handler Adapter

Once the Handler Mapper has determined what handler should be used to process a request, the DispatcherServlet then calls a Handler Adapter (code implementing the HandlerAdapter interface), which invokes a Handler Execution chain, consisting of a Handler and Handler Interceptors (pre-handle, post-handle, after-completion callbacks).  pre-handler deals with pre-processing, post-handler deals with post-processing, and after-completion handles any cleanup.  Call to the controller falls between pre- and post-handler callbacks.

## Controller

The controller activity is called during interceptor calls.  It is responsible for calling services and building a model.



