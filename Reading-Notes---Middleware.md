# Using the Express 4.0 Router
https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4
* provides us with the routing APIs like .use, .get, .param, and route.
* router.use() to define middleware
* Everything will happen in the order that they appear
*  app.route is basically a shortcut to call the Express Router. Instead of calling express.Router(), we can call app.route and start applying our routes there.
* Use express.Router() multiple times to define groups of routes
Apply the express.Router() to a section of our site using app.use()
Use route middleware to process requests
Use route middleware to validate parameters using .param()
Use app.route() as a shortcut to the Router to define multiple requests on a route

# Express Middleware
https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm

* Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle.
* order of app.use matters

