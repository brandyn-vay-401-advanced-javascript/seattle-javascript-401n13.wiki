1. # Node.js Event Emitter
  * Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called.
  * Node.js natively provides us with a useful module called EventEmitter that allows us to get started incorporating Event-Driven Programming in our project right away.
  * We access the EventEmitter class through the events module. Once imported we’ll need to create a new object from the class to start using it.
    * const EventEmitter = require('events').EventEmitter;
    * const myEventEmitter = new EventEmitter;
  * There will likely come a time when you want to remove an event listener from an event. This could be for performance reasons (the event is no longer needed) or to avoid memory leaks (if an event listener references an object that is no longer needed, it won’t be able to be garbage-collected. This can lead to a build up of unnecessary objects).
  * To remove event listeners in EventEmitter we can use the removeListener or removeAllListeners method. It’s important to note that in the EventEmitter that comes built-in with Node you must pass a reference to the exact function you wish to remove when using the removeListener method.
  * When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.
2. Event Driven Programming
  * Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision.
  * **Event-Driven Programming makes use of the following concepts:**
    * An Event Handler is a callback function that will be called when an event is triggered.
    * A Main Loop listens for event triggers and calls the associated event handler for that event.
  * Every time you interact with a webpage through it’s user interface, an event is happening. When you click a button a click event is triggered. When you press a key a keydown event is triggered. These events have associated functions that, when triggered, are executed to make a change to the user interface in some way.
3. Object Oriented Programming + Event-Driven Programming
  * The Object Oriented approach promotes the idea that all behavior of an individual unit (or object) be handled from code within that unit. Using this approach, applications are built with many different units that all speak to and interact with each other.