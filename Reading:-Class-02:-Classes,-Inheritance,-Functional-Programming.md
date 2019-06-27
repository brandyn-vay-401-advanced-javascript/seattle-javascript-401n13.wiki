1. Prototypal Inheritance
  * ## Delegation / Differential Inheritance
    * A delegate prototype is an object that serves as a base for another object
    * When you inherit from a delegate prototype, the new object gets a reference to the     
      prototype
    * When you want to access a property on the new object, it checks the objects      
      properties first
      * If it doesn't find it here, then it checks the prototype and goes up the 
        prototype chain until it gets to the Object.prototype. Which is the root delegate 
        for most objects.
      * ![prototype chain](https://miro.medium.com/max/1400/1*wgVmoipm1IhKMDluvwuW4Q.png)
    * **Method delegation can preserve memory resources because you only need one copy of **
      **each method to be shared by all instances.**
    * One major drawback to delegation is that it’s not very good for storing state
      * If you try to store state as objects or arrays, mutating any member of the object 
        or array will mutate the member for every instance that shares the prototype
    * In order to preserve instance safety, you need to make a copy of the state for each 
      object
  * ## Concatenative Inheritance / Cloning / Mixins
    * Cloning is a great way to store default, you can use Object.assign()
    * you can turn any object into an event emitter by mixing in an `EventEmitter3`  
      prototype:
      * We can use this to create a Backbone-style event emitting model:
        * Concatenative inheritance is very powerful, but it gets even better when you 
          combine it with closures.
  * ## Functional Inheritance (_Not to be confused with functional programming._)
    * Functional inheritance makes use of a factory function, and then tacks on new 
      properties using concatenative inheritance.
    * **privileged methods**
      * Privileged methods are any methods defined within the closure’s function scope, 
        which gives them access to the private data
  * ## Composition Over Class Inheritance
    * Classical inheritance creates is-a relationships with restrictive taxonomies
      * Inheritance relationships
        * has-a
        * uses-a
        * can-do
    * Composition is more like a guitar effects pedalboard. Want something that can do 
      delay, subtle distortion, and a robot voice? No problem! Just plug them all in:
      * const effect = compose(delay, distortion, robovoice); // Rock on!
  * ## Stamps
    * Stamps are **composable factory functions**
    * A **stamp** is a composable factory function that returns object instances based on 
      its **descriptor**
    * Stamps have a method called .compose():
      * Stamp.compose(...args?: [...Composable]) => Stamp
    * When called the `.compose()` method creates new stamp using the current stamp as a 
      base, composed with a list of composables passed as arguments:
      *const combinedStamp = baseStamp.compose(composable1, composable2, composable3);
    * The .compose() method doubles as the stamp’s descriptor. In other words, 
      descriptor properties are attached to the stamp
  * ## Descriptor
    * descriptor is a meta data object which contains the information necessary to create 
      an object instance
    * The descriptor contains (most frequently used properties):
      * **method** — A set of methods that will be added to the object’s delegate 
        prototype.
      * **properties** — A set of properties that will be added to new object instances 
        by 
        assignment.
      * **initializers** — An array of functions that will run in sequence. Stamp details   
        and arguments get passed to initializers.
      * **staticProperties** — A set of static properties that will be copied by 
        assignment 
        to the stamp.
    * Stamps, how do I inherit privileged methods and private data:
      * (**compose(…composables: […Composable]) => Stamp**) takes any number of 
        composables 
        and returns a new stamp.
      * (**init(…functions: […Function]) => Stamp**) takes any number of initializer 
        functions and returns a new stamp.
2. **Functional Programming**
    * Fantasyland specs is one of the prominent specs that explains how each JS 
      functions/classes should behave.
      *![Fantasyland specs](https://cdn-images-1.medium.com/max/800/1*fwhU3xa-92GSWXCfUg2PKg.png)
    * The above picture shows all the specs and their dependencies. Specs are essentially 
      laws and similar to “interfaces” in Java. From JS perspective, you can think of 
      specs as “classes” or constructor functions that implement some methods like (map, 
      of, chain and so on) according to the specification.
    * A JS class is a “Functor” if it implements a “map” method. And that map method must 
      work as per spec (ps:This is simplified version and there are more rules).
    * Similarly, a JS class is a “Monad” (aka Monad Functor), if implements requirements 
      of “Functor”, “Apply”, “Applicative”, “Chain” and “Monad” itself (because of the 
      dependency chain).
      * The dependency may look like inheritance but not necessarily. For example: Monad 
        implements both “Applicative” and “Chain” specs (in addition to others).
    * **Fantasy-Land Spec compliant Libraries**
      * Libraries that implement FL spec.
        * monet.js
        * barely-functional
        * folktalejs
        * ramda-fantasy (based on Ramda)
        * immutable-ext (based on ImmutableJS)
        * Fluture