* A linked list is a sequence of Nodes that are connected/linked to one another. 
    * Each Node references the next Node in the link.

* Two types of linked lists:
    1. Singly: Singly refers to the number of references the node has. A Singly linked list means that there is only one reference, and the reference points to the Next node in a linked list
    2. Doubly: Doubly refers to there being two (double) references within the node. A Doubly linked list means that there is a reference to both the Next and Previous node.
* Node: Nodes are the individual items/links that live in a linked list. Each node contains the data for each link.
* Next: Each node contains a property called Next. This property contains the reference to the next node.
* Head: The Head is a reference type of type Node to the first node in a linked list.
* Current: The Current reference is a reference type of type Node that is currently being looked at. This node is traditionally used when traversing through a full linked list. When traversing, you typically reset the current to the head to guarantee you are starting from the beginning of the linked list.

### Traversal
* When traversing a linked list, you are not able to use a foreach or for loop. We depend on the Next value in each node to guide us where the next reference is pointing.
* The best way to approach a traversal is through the use of a while() loop - this allows us to check that the next node in the list is NOT NULL. 
    * If we accidentally end up trying to traverse on a node that is null, a NullReferenceException gets thrown and our program will crash/end.

```
ALGORTIHM Find (value)
		// INPUT <-- integer value
		// OUTPUT <-- Node or NULL
			
			Current <-- Head

			WHILE Current.Next is not NULL
				IF Current.Value is equal to value
					return Current

				Current <-- Current.Next

			IF Current.Value is equal to value
				return Current 
			ELSE
				return NULL		

```