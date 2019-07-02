1. ## The Node.js Way - Understanding Error - First Callbacks
  * For callbacks to work at scale you'll need a reliable protocol
    * The **Error-First** callback also know as the node-style callback
      * Is a standard for Node.js callbacks
  * ### Why Standardize?
    * Continuation-Passing Style (CPS)
      * How Node.js uses callbacks today
      * In CPS a callback or a **continuation function** is passed as an argument to be called once the rest of 
        the code has been ran.
        * This allows different functions to be asynchronously hand control back and fourth across an application
    * Node.js relies on asynchronous code to stay fast
  * ### Defining An Error-First Callback
    * There are two rules for defining an error-first callback
      * The first argument of the callback is reserved for an error object. If an error occurred, it will be 
        returned by the first err argument
      * The second argument of the callback is reserved for any successful response data. If no error occurred, 
        err will be set to null and any successful data will be returned in the second argument
  * ### Err-Caption: Propagating Your Errors
    * When a function passes its errors to a callback it no longer has to make assumptions on how that error 
      should be handled.
    * Errors can be propagated up as many times as you'd like. 
      * Each callback can choose to ignore, handle, or propagate the error based on the information and context 
        that exists at that level
  * ### Slow Your Roll, Control Your Flow
    * When you have a solid callback protocol
      * You are no longer limited to using one callback at a time
      * Callbacks can be called in parallel, in a queue, in serial, or any other combination you can imagine.\
    * The async library is a great for advanced callback usage.
      * Because of the error-first callback pattern, its super easy to plug in to:
        * // Example taken from caolan/async README
          async.parallel({
             one: function(callback){
               setTimeout(function(){
                 callback(null, 1);
              }, 200);
          },
          two: function(callback){
            setTimeout(function(){
              callback(null, 2);
           }, 100);
         }
       },
       function(err, results) {
          // results is equal to: {one: 1, two: 2}
       });
2. ## Async Function
  * The async function defines an Asynchronous function, which return an AsyncFunction object
  * Async functions are functions which operates Asynchronously via the event loop, using an implicit Promise to 
    return. its result
  * Async Syntax
    * async function name([param[, param[, ... param]]]) {
        statements
      }
  * Return Value of the Async Function:
    * A Promise which will be resolved with the value returned by the Asynchronous nc function, or rejected with 
      an uncaught exception thrown from within the async function.
  * Await keywords can only be used with ink async functions
3. ## Understanding Jest Mocks
  * Mocking is a technique to isolate test subjects by replacing dependencies with objects that can control and 
    inspect.
      * A dependency is typically a module that the subject imports
    * When it comes to mocking in Jest, its talking about replacing dependencies with the Mock Function.
  * ### The Mock Function
    * The goal for mocking is to replace something we don't control with something we do.
      * The Mock Function provides feature to:
        * Capture Calls
        * Set Return Values
        * Change the implementation
  * the simplest way to create a Mock Function instance is with
    * jest.fn()
  * Using Jest Expect you can test the capture calls
    * we can change the return value, implementation, or promise resolution
  * ### Dependency Injection
    * Ways to use a Mock Function
      * Pass it directly as an argument to the function you are testing
        * This will allow you to run your test subject, then assert how the mock was called and with what 
          arguments
        * It requires that your code supports dependency injection. 