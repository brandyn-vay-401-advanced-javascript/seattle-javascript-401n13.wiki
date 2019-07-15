1. Express Routing
  * Routing refers to how an application's endpoints respond to clients requests
  * Routing is an extension of the express app
  * Routing methods can have more than one callback function as an argument
    * With multiple callback functions, it is important to provide next as an argument to the callback function and then call `next()` within the body of the function to hand off control to the next callback.
  * Routing method `App.all()`
    * used to load middleware functions at a path for all HTTP request methods.
  * Route paths can be strings, string patterns, or regular expressions.
  * Response Methods
  res.download()	Prompt a file to be downloaded.
  * `res.end()`	        End the response process.
  * `res.json()`        Send a JSON response.
  * `res.jsonp()`       Send a JSON response with JSONP support.
  * `res.redirect()`	Redirect a request.
  * `res.render()`	Render a view template.
  * `res.send()`	Send a response of various types.
  * `res.sendFile()`	Send a file as an octet stream.
  * `res.sendStatus()`	Set the response status code and send its string representation as the response   body.
  * Use the express.Router class to create modular, mountable route handlers
    * A Router instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”.

---

2. Express JS 4.0 Router
  * Express 4.0 comes with the new `Router`. Router is like a mini express application. It doesn't bring in views or settings, but provides us with the routing APIs like `.use`, `.get`, `.param`, and `route`.
  * Route middleware in DExpress is a way to do something before a request is processed
    * This could be things like checking if a user is authenticated, logging data for analytics, or anything else we'd like to do before we actually spit out information to our user.
  * **The order you place your middleware and routes is very important**. Everything will happen in the order that they appear. This means that if you place your middleware after a route, then the route will happen before the middleware and the request will end there. Your middleware will not run at that point.
  * Route Middleware for Parameters
    * We will use Express's .param() middleware. This creates middleware that will run for a certain route parameter. In our case, we are using :name in our hello route. Here's the param middleware.
    * // server.js

      ...

      // we'll create our routes here

      // get an instance of router
      var router = express.Router();

      ...

      // route middleware to validate :name
      router.param('name', function(req, res, next, name) {
          // do validation on name here
          // blah blah validation
          // log something so we know its working
          console.log('doing name validations on ' + name);

          // once validation is done save the new item in the req
          req.name = name;
          // go to the next thing
          next(); 
      });

      // route with parameters (http://localhost:8080/hello/:name)
      router.get('/hello/:name', function(req, res) {
          res.send('hello ' + req.name + '!');
      });

      // apply the routes to our application
      app.use('/', router);
  * Route middleware for parameters can be used to validate data coming to your application. If you have created a RESTful API also, you can validate a token and make sure the user is able to access your information.
  * Login Routes app.route
    * app.route is basically a shortcut to call the Express Router. Instead of calling express.Router(), we can call app.route and start applying our routes there.
    * Using app.route lets us define multiple actions on a single login route. We'll need a GET route to show the login form and a POST route to process the login form.
    * // ROUTES
      // ==============================================

      app.route('/login')

          // show the form (GET http://localhost:8080/login)
          .get(function(req, res) {
              res.send('this is the login form');
          })

          // process the form (POST http://localhost:8080/login)
          .post(function(req, res) {
              console.log('processing');
              res.send('processing the login form!');
          });