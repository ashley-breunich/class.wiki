## Important Terminology

* **Node** - The individual item/data that make up the data structure
* **Root** - The first/top Node in a tree
* **Left Child** - The node that is positioned to the left of the root
* **Right Child** - The node that is positioned to the right of the root
* **Edge** - The link between two nodes
* **Leaf** - The node that does not contain either a left child or a right child node
* **Height** - The height of a tree is determined by the number of edges from the root to the bottommost node

#### Depth-First Traversal
A traversal that traverses the depth (height) of the tree. The below traversals determine at which point the Root is looked at.
1. **Preorder** :: Root, Left, Right
   * PreOrder means that the _**root**_ has to be looked at first. - then we look to see if there is a a left child present. 
   * This process continues until we reach a Leaf. The leaf then will pop off the call stack and the root is reassigned back to the root above it, where it will look for a right node. 
2. **Inorder** :: Left, Root, Right
3. **Postorder** :: Left, Right, Root

_The most common way to traverse through a tree is to use recursion. With these traversals, we rely on the call stack to navigate back up the tree when we have reached the end._

_Notice the similarities between the three different traversals above. The biggest difference between each of the traversals is when you are looking at the root node._

#### Breadth-First Traversal
Iterates through the tree by going through each level of the tree node by node.

* Traditionally the breadth-first traversal leverages a queue to traverse the width (or the breadth) of the tree.
```
ALGORITHM BreadthFirst(root)
//INPUT <-- root node
// OUTPUT <-- front node of queue to console

    Queue breadth <-- new Queue()
	breadth.Enqueue(root)
		
	while breadth.Peek
	    Node front = breadth.Dequeue()
		OUTPUT <-- front.Value

		if front.LeftChild is not null
			breadth.Enqueue(front.LeftChild)

		if front.RightChild is not NULL
			breadth.Enqueue(front.RightChild)
```

#### Binary Trees
Trees that only contain no more than 2 children. There is not a specific sorting order for a binary tree - nodes can be added into the tree wherever space allows. 
* One strategy for adding a new node to a binary tree is to fill all “child” spots from the top down. To do so, we would leverage the use of breadth-first traversal.

##### Big O
* The Big O time of an **insertion** an searching in a Binary tree **will always be O(n).** n the worst case scenario, we will have to search the whole tree for the specified value, or the place where we want to insert a new node.
* The Big O space for a **node insertion using breadth-first** will be **an O(w)**, with “w” being the largest width of the tree. This is because at the worst case scenario, the queue will contain all of the nodes at the tree’s widest point.

_The maximum width, for a “perfect” binary tree, is 2^(H-1), where H is the height of the tree. Height can be calculated as lg n. Drawing a small example reveals the pattern very quickly._

#### Binary Search Trees
* Has structure attached to it 
* The tree is organized in a manner where all values that are smaller than the root are placed to the left and all values that are larger than the root are placed to the right. 
* Searching a BST can be done quickly, because all you do is compare the node you are searching for against each root of the tree. Dependent on the value being larger or smaller, will determine the direction on which you will traverse.
   * The best way to approach a BST search is **with a while loop**. The condition within this while loop would be to keep running until it hits a leaf.

##### Big O
* The Big O of a Binary Search Tree for **insertion and search is O(log n)**. This means that we are always able to reduce the number of searches we do of a logarithmic value each time because of how the tree is structured. Each traversal we do in a Binary Search Tree helps us eliminate the branches of the opposite direction we traverse.
* The Big O space of a Binary Search Tree (BST) search would be **O(1)**. During the search, we are not allocating any additional space when searching for a node.