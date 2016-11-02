## Linked lists (singly-linked)
A linked list can typically only be accessed via its head node. From there you can only traverse from node to node until you reach the node you seek. Thus **access is O(n)**.

Searching for a given value in a linked list similarly requires traversing all the elements until you find that value. Thus **search is O(n)**.

Inserting into a linked list requires re-pointing the previous node to the inserted node, and pointing the newly-inserted node to the next node. Thus **insertion is O(1) if you already have a pointer to the previous node**. 

Note: this ignores the fact that you can't really find the node to insert after without traversing to the point of insertion. It's assumed you have gotten hold of the previous-node in some other way.

However insertion is also commonly understood to include the cost of traversal, depending on how you look at it, which is O(n) for traversal + O(1) for the insert. O(n+1) devolves to O(n). Therefore **insertion is also O(n)**.

By similar logic, **deletion is O(1) or O(n) depending on whether you count the traversal to the target location**

There is no "worst case" to worry about.