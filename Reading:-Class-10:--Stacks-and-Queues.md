1. Stacks and Queus
    * A stack is a data structure that consists of `Nodes`. Each `Node` references the next node in the stack, but does not reference its previous.
        * Common terms for stacks are:
            * Push - Nodes or items that are put into the stack are pushed
            * Pop - Nodes or items that are removed from the stack are popped
            * Top -  This is the top of the stack
            * Peek - When you `Peek` you will view the `Top` node in the stack. If the stack is empty and you don’t `Peek`. You will receive a `NullReferenceException` if you attempt to `Pop`.
    * Stacks follow these concepts:
        * FILO  concept: First In Last Out. This means that the first item in the stack, will be the last item out.
        * LFO concept: Last In First Out. This means that the last item in the stack, will be the first item out
        * What the stack looks like:
            * [Stack Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/stack1.PNG)
2.Push O(1)
    * When pushing a node onto a stack, that would be called an O(1) operation
        * The reason is because it takes the same amount of time, no matter how many nodes you have in the stack.
    * When adding a node, you want to `Push~ in into the stack and the re-assign the `Top` to newly added node.
        * The Steps:
            1. First you should have the node that you want to add.
                * [Step 1 Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/pushStack1.PNG)
            2. Next you need to assign the `Next` property of `Node5` to reference the same Node that `Top` is referencing. This will end up being `Node4`.
                * [Step 2 Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/pushStack2.PNG)
        * Thats how you `Push` `Node5` onto the stack.
    * Pop O(1)
        * Popping a node off a stack, the action of removing a node from the top. When conduction `Pop`, the `Top` node will be re-assigned to the model that lives below and the `Top` node is returned to the user.
        * Try to `Pop` off `Node5` from the stack. Here is a visual of the current t state of our stack:
            * [Current State of Stack](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/popStack1.PNG)
        1. The first step of removing Node5 from the stack is to create a reference named Temp that points to the same node that Top points to.
            * [First Step Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/popStack2.PNG)
        2. Once you have created the new reference type, you now need to re-assign Top to the value that the Next property is referencing. In our visual, we can see that the Next property is pointing to Node4. We will re-assign Top to be Node4.
            * [Step 2 Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/popStack3.PNG)
        3. We can now remove Node5 safely without it affecting the rest of the stack. Before we do that though you may want to make sure that you clear out the Next property in your current Temp reference. This will ensure that no further references to Node4 are floating around the heap. This will allow our garbage collector to cleanly and safely dispose of the nodes correctly.
            * [Step 3 Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/popStack4.PNG)
        4. Finally, we return the Temp node.
            * [Return Stack Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/popStack5.PNG)
    * Peek O(1)
        * When conducting a Peek, you will only be viewing the Top node of the stack. Traditionally, you always want to Peek before conducting a Pop. This will ensure that you do not receive a NullExceptionError on your Pop action.
            * Pseudo code for `Peek`.
                * ALGORITHM Peek()
                  // INPUT <-- none
                  // OUTPUT <-- Node of top of stack

	          return Top
        * We do not re-assign the Next property when we Peek because we want to keep the reference to the next node in the stack. This will allow the Top to stay the top until we decide to Pop.
2. Queue 
    * Common terms for a queue
        a. Enqueue - Nodes or items that are added to the queue.
        b. Dequeue - Nodes or items that are removed from the queue.
        c. Front - This is the front/first node of the queue.
        d. Rear - This is the rear/last node of the queue.
        e. Peek - When you Peek you will view the Top node in the stack. If the stack is empty, and you    don’t Peek, you will receive a NullReferenceException.
    * Queues follow these concepts:
        * FIFO - First In First Out - This means that the first item in the queue will be the first item out of the queue.
        * LILO - Last In Last Out - This means that the last item in the queue will be the last item out of the queue.
    * Here is what a Queue looks like:
        * [Queue Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/Queue.PNG)
    * Enqueue O(1)
        * When you add an item to a queue, you use the `Enqueue` action. This is done with an O(1) operation in time because it does not matter how many other items live in the queue, it takes the same amount of time to preform the operation.
        * Adding a node to a queue:
            * [Adding Node Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/Enqueue1.PNG)
        a. First, we need to change the `Next` property of `Node5` to point to the node we are adding.
            * The only way we have access to Node5 is through our reference type Rear. Following the rules of reference types, this means that we must change Rear.Next to Node6.
            * [First Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/Enqueue2.PNG)
        b. After we have set the `Next` property, we can re-assign the `Rear` reference to point to `Node6`.
            * This allows us to keep a reference of where the Rear is, and we can continue to Enqueue nodes into the queue as needed.
            * [Second Diagram](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/Enqueue3.PNG)
        * Pseudo code for `Enqueue` method
            * ALGORITHM Enqueue(node)
              // INPUT <-- Node to add to queue
              // OUTPUT <-- none

	            Rear.Next <-- node
	            Rear <-- node
    * Dequeue O(1)
        * 
