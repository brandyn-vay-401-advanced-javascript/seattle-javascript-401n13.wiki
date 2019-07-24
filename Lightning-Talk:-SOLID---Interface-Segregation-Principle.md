1. SOLID
  * Object Oriented Design
  * There are five basic principles for **SOLID** that help create good software architecture.
    * **S** stands for **SRP** (Single responsibility principle)
      * **SRP** - A class should have one and only one reason to change, meaning that a class should have only one job.
    * **O** stands for **OCP** (Open closed principle)
      * **OCP** - Objects or entities should be open for extension, but closed for modification.
    * **L** stands for **LSP** (Liskov substitution principle)
      * **LSP** - Let q(x) be a property provable about objects of x of type T. Then q(y) should be provable for objects y of type S where S is a subtype of T.
    * **I** stand for **ISP** ( Interface segregation principle)
      * **ISP** - A client should never be forced to implement an interface that it doesn't use or clients shouldn't be forced to depend on methods they do not use.
    * **D** stands for **DIP** ( Dependency inversion principle)
      * **DIP** - Entities must depend on abstractions not on concretions. It states that the high level module must not depend on the low level module, but they should depend on abstractions.
  * Interface Segregation
    * you should always design your abstractions in a way that the clients that are using the exposed methods do not get the whole pie instead.
      * That also includes imposing the clients with the burden of implementing methods that they don’t actually need.
    * You should always try to keep your interfaces thin
      * don't attach unused methods
    * Thin interfaces are also called role interfaces
      * role interfaces are easier to refactor, change, and redeploy
      * They also mostly have very defined roles or purpose.
2. Conclusion
  * Fat interfaces lead to inadvertent coupling between classes
    * You should avoid them if possible
  * When designing interfaces you should always ask yourself the question 
    * "Do I really need all these methods on this interface that I'm using? If not then how can I break them into smaller interfaces"
  * If you do the right thing every time and only allow the good patterns to emerge from your architecture, then it will become a habit.