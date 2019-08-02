1. ## Common Terminology
  * **Node** - a node is the individual item/data that make up the data structure.
  * **Root** - The root is the first/top Node in a tree
  * **Left Child** - The node that is positioned to the left of the root
  * **Right Child** - The node that is positioned to the right of the root
  * **Edge** - The edge in a tree is the link between two nodes
  * **Leaf** - A leaf is the node that does not contain either a left child or a right child node.
  * **Height** - The height of a tree is determined by the number of edges from the root to the bottommost node. This is what a tree looks like:
    * ![example](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree1.PNG)
2. ## Traversals
  * There are two categories of traversals when it comes to trees.
    * Depth First
    * Breadth First
  * ### Depth First
    * Depth first is a traversal that traverses the depth (height) of the tree.
    * The different traversals determine at which point the `Root` is looked at. Here are the three different depth first traversals broken down:
      * Preorder
        * Root, Left, Right
      * Inorder
        * Left, Root, Right
      * Postorder
        * Left, Right, Root
      * ![example](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/depthTraversal.PNG)
    * OUTPUT
      * Preorder: A, B, D, E, C, F
      * Inorder: D, B, E, A, F, C
      * Postorder: D, E, B, F, C, A
    * he most common way to traverse through a tree is to use recursion. With these traversals, we rely on the call stack to navigate back up the tree when we have reached the end.
  * ### Breadth First
    * The breadth first traversal iterates through the tree by going through each level of the tree node by node.
    * Traditionally the breadth first traversal leverages a queue to traverse the width (or the breadth) of the tree.
3.## Binary Trees
  * Binary Trees are trees that only contain no more than 2 children. There is not a specific sorting order for a binary tree. Nodes can be added into a binary tree wherever space allows.
  * ![Binary Tree](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree2.PNG)
  * ### Adding a node
    * Because there is no structure to where nodes are “supposed to go” in a binary tree, it really doesn’t matter where a new node gets placed.
    * One strategy for adding a new node to a binary tree is to fill all “child” spots from the top down. To do so, we would leverage the use of breadth first traversal.
    * During the traversal, we will find the first node that does not have 2 child nodes, and insert the new node as a child. Prefer filling from left to right.
    * In the event you would like to have a node placed in a specific location, you need to reference not only the new node that is created, but also the parent node, to which the new node is attached.
  * ### Big O
    * The Big O time of an insertion an searching in a Binary tree will always be O(n).
    * This is because there is no structure or organization to a Binary Tree. In the worst case scenario, we will have to search the whole tree for the specified value, or the place where we want to insert a new node.
    * The Big O space for a node insertion using breadth first will be an O(w), with “w” being largest width of the tree. This is because at the worst case scenario, the queue will contain all of the nodes at the tree’s widest point. The maximum width, for a “perfect” binary tree, is `2^(H-1)`, where `H` is the height of the tree. Height can be calculated as `lg n`. Drawing a small example reveals the pattern very quickly.
3. ## Binary Search Trees
  * A binary search tree is a type of tree that does have structure attached to it. In a binary search tree, the tree is organized in a manner where all values that are smaller than the root are placed to the left, and all values that are larger than the root are placed to the right.
  * ![Binary Search Tree](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BST1.PNG)
  * ### Searching a BST
    * Searching a BST can be done quickly, because all you do is compare the node you are searching for against each root of the tree. Dependent on the value being larger or smaller, will determine the direction on which you will traverse.
    * The best way to approach a BST search is with a `while` loop. The condition within this `while` loop would be to keep running until it hits a leaf.
    * The reason for this condition is because, again, the structure of the tree. We should always be able to pin point the exact location of the node we are searching for, we will only ever have to go, at most, the height of the tree (from root -> leaf).
  * ### Big O
    * The Big O of a Binary Search Tree’s insertion and search operations is O(h), or O(height). In the worst case, we will have to search all the way down to a leaf, which will require searching through as many nodes as the tree is tall.
    * The Big O space of a Binary Search Tree (BST) search would be O(1). During the search, we are not allocating any additional space when searching for a node.