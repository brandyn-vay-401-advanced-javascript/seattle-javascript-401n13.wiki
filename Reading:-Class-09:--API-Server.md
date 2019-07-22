1. Middleware
  * Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions. Middleware is specified on the schema level and is useful for writing plugins.
  * Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.
  * Aggregate middleware is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, this refers to the aggregation object.
  * All middleware types support pre and post hooks.
  * Middleware are useful for atomizing model logic. Here are some other ideas:
    * complex validation
    * removing dependent documents (removing a user removes all his blogposts)
    * asynchronous defaults
    * asynchronous tasks that a certain action triggers
  * Errors in Pre Hooks
    * If any pre hook errors out, mongoose will not execute subsequent middleware or the hooked function. Mongoose will instead pass an error to the callback and/or reject the returned promise.
  * Asynchronous Post Hooks
    * If your post hook function takes at least 2 parameters, mongoose will assume the second parameter is a next() function that you will call to trigger the next middleware in the sequence.
  * Save/Validate Hooks
    * The save() function triggers validate() hooks, because mongoose has a built-in pre('save') hook that calls validate(). This means that all pre('validate') and post('validate') hooks get called before any pre('save') hooks.
  * FindAndUpdate() and Query Middleware
    * Pre and post save() hooks are not executed on update(), findOneAndUpdate(), etc. You can see a more detailed discussion why in this GitHub issue.
    * Query middleware differs from document middleware in a subtle but important way: in document middleware, this refers to the document being updated. In query middleware, mongoose doesn't necessarily have a reference to the document being updated, so this refers to the query object rather than the document being updated.