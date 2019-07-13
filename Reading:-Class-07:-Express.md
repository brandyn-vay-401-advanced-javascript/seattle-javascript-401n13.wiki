1. Express Middleware
  * Express is a routing and middleware web framework 
    * An Express application is essentially a series of middleware function calls.
  * Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle
  * Middleware functions can perform the following tasks:
    * Execute any code.
    * Make changes to the request and the response objects.
    * End the request-response cycle.
    * Call the next middleware function in the stack.
  * If the current middleware function does not end the request-response cycle, it must call `next()` to pass control to the next middleware function. Otherwise, the request will be left hanging.
  * These functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

---

2. Router-level Middleware
  * Router-level middleware works in the same way as application-level middleware, except it is bound to an instance of `express.Router()`.
  * Load router-level middleware by using the `router.use()` and `router.METHOD()` functions.
  * To skip the rest of the router’s middleware functions, call next('router') to pass control back out of the router instance.

---

3. Error-handling middleware
  * Error-handling middleware always takes four arguments. You must provide four arguments to identify it as an error-handling middleware function. 
    * err, req, res, next

---

4. Built-in Middleware
  * Express has the following built-in middleware functions:
    * express.static serves static assets such as HTML files, images, and so on.
    * express.json parses incoming requests with JSON payloads.
    * express.urlencoded parses incoming requests with URL-encoded payloads.

---

5. Reference Diagrams
  * [Middleware](https://www.tutorialspoint.com/expressjs/images/middleware_desc.jpg)