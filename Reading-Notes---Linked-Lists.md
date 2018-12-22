# Linked Lists
* a sequence of nodes that are connected/linked to each other
* each node references the next node
* 2 types:
  * singly - one reference that points to the next node
  * doubly - two references that point to the next and previous nodes
* head = the first node
* current = reference for the node currently being looked at

## traversal
* cannot use a forEach or for loop
* the next property will lead us to where the next node is null - ie the last node
* use while() to continually check the next node
steps to transverse a node:
1) set current to head so that we start at beginning
2) create a while loop that will only run if the next property is not null (that end)
3) once in the while loop, check to see if value of current node is equal to the value we are looking for
4) if it doesn't contain the value, the current gets moved to the next node and the process repeats
* null is a valid value for a node

## Big O
* O(n) b/c at worst, the node we want is the last one

## Adding O(1)
* to add a node with a O(1), we have to replace the current head with the new node without losing the reference to the next node
1) set current = head
2) instantiate the new node with the given values
3) newNode.next by default is set to null but we want it to be the previous head
  * assign the old head to the same allocation in memory as the node it is pointing to
4) re-assign where  head is pointing to. Re-assign head to point at newNode
5) re-assign current to head
**pseudo code**
		ALGORITHM Add(newNode)
		// INPUT <-- Node to add 
		// OUTPUT<-- No output

			Current <-- Head
			newNode.Next <-- Head
			Head <-- newNode
			Current <-- Head

## adding a node to the middle of a linked list
1) create a new node with a given value and a next of null
2) use either addBefore() or addAfter() - can insert new node either before or after a chosen node
3) traverse the list in a while loop
  * while the next node is not null
  * before assigning current to next, check if the value of next is equal to the value we are watching for. if it is, we want to set the new node. 
4) set the newNode next property to point at the next node
**pseudo code**
		ALGORITHM AddBefore(newNode, existingNode)
		// INPUT <-- New Node, Existing Node
		// OUTPUT <-- No Output

			Current <-- Head

			while Current.Next is not equal to NULL
				if Current.Next.Value is equal to existingNode.Value
					newNode.Next <-- existingNode
					Current.Next <-- newNode

				Current <-- Current.Next;	

///////////////////////////////
# What is Linked List Anyway?
* data structures = ways to organize data: variables, arrays, hashes, objects...
* linked lists are linear data structures - there is a sequence and order to how they are constructed - order matters
* non-linear structures are hashes(dictionaries), trees and graphs - order doesn't matter
## memory matters
* arrays need contiguous memory whereas linked lists can go anywhere
* arrays are static data structures while linked lists are dynamic data structures
* static = needs all of its resources to be allocated when the struture is created
* circular linked list = doesn't end with a null but has a tail node