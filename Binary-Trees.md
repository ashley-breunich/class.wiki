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

