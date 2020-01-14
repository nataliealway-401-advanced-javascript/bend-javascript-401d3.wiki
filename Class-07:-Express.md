# Express
## Using Express Middleware
* Express is a routing and middleware web framework
* An Express application is essentially a series of middleware function calls
* Middleware functions are functions that have access to the request object (req), the response object (res), and * the next middleware function in the application’s request-response cycle
* The next middleware function is commonly denoted by a variable named next
* Middleware functions can perform the following tasks:
   * Execute any code
   * Make changes to the request and the response objects
   * End the request-response cycle
   * Call the next middleware function in the stack
* Application-level middleware
   * app.use()
   * app.METHOD() functions
* Router-level middleware
  * router.use()
  * router.METHOD() function
* Error-handling middleware
  * You must provide four arguments to identify it as an error-handling middleware function

## Supertest
Supertest is a library made specifically for testing nodejs http servers

