* A linked list is a sequence of Nodes that are connected/linked to one another. 
    * Each Node references the next Node in the link.

* Two types of linked lists:
    1. Singly: Singly refers to the number of references the node has. A Singly linked list means that there is only one reference, and the reference points to the Next node in a linked list
    2. Doubly: Doubly refers to there being two (double) references within the node. A Doubly linked list means that there is a reference to both the Next and Previous node.
* Node: Nodes are the individual items/links that live in a linked list. Each node contains the data for each link.
* Next: Each node contains a property called Next. This property contains the reference to the next node.
* Head: The Head is a reference type of type Node to the first node in a linked list.
* Current: The Current reference is a reference type of type Node that is currently being looked at. This node is traditionally used when traversing through a full linked list. When traversing, you typically reset the current to the head to guarantee you are starting from the beginning of the linked list.

#### Traversal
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

_Let’s talk out what exactly is happening:_

_We are first setting Current to the Head to guarantee we are starting from the beginning. (Remember that Head is always the first node in a Linked List)_

_We create a while loop. This loop will only run if the Next property of the node that Current is pointing too does not have a null value. This also means we can guarantee that we are not looking at the last node in a linked list if the while loop is running._

_Once we are in the while loop, we are checking if the value of the current node is equal to the value we are looking for. Given the logic, if that condition is true, it will then return the node that Current is pointing towards and our operation is complete._

_If the Current node does not contain the value we are looking for, we then must move Current to the next node that is being referenced. Again, because the condition of this while loop is to only run if we are not at the last node, we can safely traverse to the next node without fear of getting a NullReferenceException._

_At this point, the while loop is re-evaluated. Step 3 & 4 will continue until Current reaches the last node of the linked list. We will know we are at the last node in the linked list because the Next property of the last node will be the value of null. Once this condition becomes true, the while loop breaks, and we now know that we are at the end._

_Once we hit the end, we then make a check to see if value of the node that Current is pointing towards is the value we are looking for. If it is, it will return the Current node, else it will return null._

#### Big 0
* n represents the number of nodes in the linked list
* The Big O of space for a ‘Find’ would be a O(1). This is because there is no additional space being used than what is already given to us with the linked list input.