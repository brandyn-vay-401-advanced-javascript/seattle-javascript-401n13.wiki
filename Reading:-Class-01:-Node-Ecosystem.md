1. Node Ecosystem
  * Node.js
    * Designed to build scalable network applications
    * Node users are free from worries
      * dead locking the process (there are no locks)
        * because nothing, scalable systems are reasonable to develop in node
    * event loop
      * runtime construct instead of as a library
      * node enters the event loop after executing the input script
      * node exits event loop when there are no more callbacks to preform
      * the event loop is hidden from the user
    * HTTP
      * first class citizen in node
      * designed with streaming and low latency in mind
      * which makes node well suited for the foundation of a web library or a framework
    * Node isn't designed with threads
      * you can still take advantage of multiple cores in your enviroment
    * **Child Processes** ( child_process.fork() ) API
      * easy to communicate with
        * Built upon the same interface is the **cluster module**
          *Allows you to share sockets between processes to enable load balancing over your cores.
2. ES6
  * Destructured assignment
    * Two Types: Arrays and Objects
      * Objects
        * The key is used to match the values instead of the position
  * Generators
    * subtypes of iterators
    * they allow custom iterators implementations
    * The generator can only be used within an iterator and it creates a **block scope**
  * Iterators for..of
    * You can use for..of with built in iterables like String, Array, TypedArray, Map, and Set
  * Maps
    * Maps substitutes objects to store key/value pairs
      * Pairs are stored as 2 element arrays [key and value]
    * Maps can use any value as key besides strings but objects can't
      * Common methods are:
        * map.size       //returns its size
          map.entries()  //returns entries in insertion order [k, v]
          map.keys()     //returns just values in insertion order [k]
          map.values()   //returns just values in insertion order [v]
      * In order to manipulate its content
        * map.has(key)  //boolean
          map.set(key, value)
          map.get(key)  //value
          map.delete(key)
    * Map implements the in-built iterable so it can be used with for..of
  *Promises
    * In a promise res stands for resolve
  * Rest parameters
    * Removes the need of dealing with the arguments object
    *the syntax
      *It takes a list of parameters converting them to an array
  *Sets
    * Sets are a useful data-type for scenarios where we have to avoid repetitions and    
      use heterogeneous data-types elements (String, Array, Number, etc.). 
    *common methods:
      * set.size       //returns its size
        set.entries()  //returns entries in insertion order [v]
        set.keys()     //returns just values in insertion order [v]
        set.values()   //returns just values in insertion order [v]
    *In order to manipulate its content
      * set.has(value)  // boolean
        set.add(value)
        set.delete(value)
  *Spread Operator
    * The spread operator works together with the rest parameters in the sense that it    
      takes an array to convert it into a list of parameters.
  * Template Literals
    * the template literal feature removes the need for a complex template system
        