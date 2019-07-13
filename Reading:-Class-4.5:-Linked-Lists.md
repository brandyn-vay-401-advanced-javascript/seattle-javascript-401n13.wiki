# Linked Lists
1. What is a Linked List
  * Linear data structures
    * like a game of hopscotch
      * in order to get to the end of the list, we have to go through all of the items in the list in order, or sequentially.
  * Its a sequence of Nodes that are connected/linked to each other
    * Each node references the next node in the link
  * A node only knows about what data it contains, and who it's neighbor is.
  * [Linked List Diagram](https://miro.medium.com/max/1400/1*K0_eV07tJtKQSVGKfP18bw.jpeg)

---

2. Two types of linked lists
  * Singly
    * Number of reference points to the next node in a linked list
  * Doubly
    * When there is two double references within the node
    * A doubly linked list means that there is a reference to both the **next** and **previous** node

---

3. Nodes
  * Nodes are the individual teams or links that live in a linked list
  * Each node contains the reference to the next node

---

4. Next
  * Each node contains a property called next. that property contains the reference ton the next node

---

5. Head
  * Head is always the first node in a linked list
  * A reference type of type node to the first node in a linked list

---

6. Current
  * Current is a reference type of type node that is currently being looked at. This node is traditionally used when traversing through a full linked list
  * When traversing, you typically rest the current to the head to guarantee your are starting from the beginning of the linked list

---

7. What does a liked list look like
  * [Linked List Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/images/LinkedList1.PNG)

---

8. Traversal
  * When traversing through a linked list, your can not use `foreach` or `for` loops.We depend on the next value in each node to guide us where the next reference is pointing.
  * The best way to approach a traversal is through the use of a `while()` loop. This allows us to continually check the next node in the list is not null.
  * If we accidentally end up trying to traverse on a nude that is null, a `NullReferenceException` gets thrown and our program will crash or end.

---

9. Big O
  * Big O Notation
    * context of designing algorithms or evaluating the efficiency of an algorithm.
    * evaluating the performance of an algorithm
  * The Big O of time for includes would be O(n). This is because, at its worse case, the node we are looking for will be the very last node in the linked list.
    * n represents the number of nodes in the linked list.
  * O in Big O can stand for order and n where n stands for the size of the input, that's why you see O(n) a-lot.
  * An O(1) function
    * takes constant time, which is to say that it doesn’t matter how many elements we have, or how huge our input is: it’ll always take the same amount of time and memory to run our algorithm. 
  * An O(n) function
    * is linear, which means that as our input grows (from ten numbers, to ten thousand, to ten million), the space and time that we need to run that algorithm grows linearly.

---

10. Adding a Node
  * Order of operations is extremely important, you must be careful that all references to each link/node is properly assigned.
  * Here are the required steps to add a new node with an O(1) efficiency.
    * Set `Current` equal to `Head`. This will guarantee us that we are starting from the very beginning.
    * We can then instantiate the new node that we are adding. The values passed in as arguments into the Add() method will define what the value of the Node will be
      * [Adding a Node Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/images/LinkedList2.PNG)

---

11. Print Out Nodes
  * Printing out all the nodes in a linked list is very similar the `find()` method.
    * It's because we use `current` node and a `while` loop to traverse through the existing linked list.
  * We create a while loop to check and make sure we are not at the end of the linked list
    * Before the while loop restarts, we move `current` to equal the next node in the list
  * Once we hit the end, we write out the last node, and then show that is pointing to null.

---

12. Memory Allocation
  * [Memory Allocation Diagram](https://miro.medium.com/max/1400/1*G43FVT5xJ1n1QDKVNZUxXQ.jpeg)

---

13. Reference Diagrams
  * [Linked List Insertions](https://miro.medium.com/max/1400/1*Jy5tjwrMdtpGl2ceq4f94A.jpeg)
  * [Pros and Cons of Linked List and Arrays](https://miro.medium.com/max/1400/1*cUehR5S18XSoVLaPNfNzlA.jpeg)