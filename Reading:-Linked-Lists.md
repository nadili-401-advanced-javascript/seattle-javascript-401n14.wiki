Read: 
* [Linked Lists](https://codefellows.github.io/seattle-javascript-401n14/curriculum/data-structures-and-algorithms/cc-05/resources/singly_linked_list.html)
* [Read: What’s a Linked List, Anyway pt1](https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d)
* [Read: What’s a Linked List, Anyway pt2](https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996)

#### What is a Linked List
A Linked List is a sequence of Nodes that are connected/linked to each other. The most defining feature of a Linked List is that each Node references the next Node in the link.

There are two types of Linked List - Singly and Doubly. We will be implementing a Singly Linked List for this code challenge.

#### Terminology:
Linked List - A data structure that contains nodes that link/point to the next node in the list.
Singly - Singly refers to the number of references the node has. A singly linked list means that there is only one reference, and the reference points to the next node in a linked list.
Doubly - Doubly refers to there being two (double) references within the node. A doubly linked list means that there is a reference to both the next and previous node.
Node - Nodes are the individual items/links that live in a linked list. Each node contains the data for each link.
Next - Each node contains a property called next. This property contains the reference to the next node.
Previous - In a doubly linked list, each node contains a property called previous. This property contains the reference to the previous node.
Head - The head is a reference to the first node in a linked list.
Current - The current reference is a reference to the current node being looked at. The current reference is traditionally used when traversing through a full linked list, similar to how an index is used when traversing through an array.

The fundamental difference between arrays and linked lists is that arrays are static data structures, while linked lists are dynamic data structures. A static data structure needs all of its resources to be allocated when the structure is created; this means that even if the structure was to grow or shrink in size and elements were to be added or removed, it still always needs a given size and amount of memory.
Nearly all linked lists must have a head, because this is effectively the only entry point to the list and all of its elements, and without it, you wouldn’t know where to start! The end of the list isn’t a node, but rather a node that points to null, or an empty value.
A single node is also pretty simple. It has just two parts: data, or the information that the node contains, and a reference to the next node.

*A node only knows about what data it contains, and who its neighbor is*

*a linked list is usually efficient when it comes to adding and removing most elements, but can be very slow to search and find a single element*


