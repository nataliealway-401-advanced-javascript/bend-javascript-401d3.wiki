# API Server

### router.param(name, callback)
  * Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function.

* req, the request object.
* res, the response object.
* next, indicating the next middleware function.
* The value of the name parameter.
* The name of the parameter.
* The behavior of the router.param(name, callback) method can be altered entirely by passing only a function to router.param().

### Types of Middleware
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. Document middleware is supported for the following document functions. In document middleware functions, this refers to the document.

