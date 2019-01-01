# What is a Stack
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/stacks_and_queues.html

* STACK - data structure that consists of NODES 
- each node references the next node but not the previous one

* PUSH - nodes or items that are put into the stack are pushed
* POP - nodes or items that are removed from the stack
* TOP - the top of the stack
* PEEK - view the top node in the stack. if stack is empty, you will receive a  NullReferenceException if you attempt to pop

* FILO - First In Last Out - the first item in teh stack will be the last out

* LIFO - Last In First Out - just like a stack of trays, the top one (last one) gets dealt with first

## Push O(1)
* pushing = O(1)
- takes the same amount of time no matter how many nodes 
* when pushing, you put it to the top and re-assign the op to the newly added node
* steps:
1) create the node that you want to add
2) assign the NEXT to reference the same Node that TOP is referencing
3) re-assign our reference type TOP to the new node

## POP O(1)
* pop removes the top node
1) create a reference named Temp that points to the same node that top points to
2) re-assign TOP to the value that the NEXT property is referencing
3) clear out the NEXT property in the temp and remove the top node
4) return the temp node

## PEEK O(1)
* Peek lets you look at the top node. Always do before a pop
1) return Top

## What is a Queue
* ENQUEUE - nodes or items that are added to the queue
* DEQUEUE - Nodes or items that are removed from the queue
* FRONT - first node of the queue
* REAR - the lats node of the queue
* PEEK - looking at the top node

* Queue follow: FIFO (first in first out) and LILO (last in last out)

## Enqueue O(1)
* adding an item to the queue - always add to the rear
1) change the NEXT property of the rear node to point to the node we are adding - change Read.Next to the new node
2) re-assign the Rear reference to point to the new node

## Dequeue O(1)
* removing an item from the queue - always add to the front
1) create a temp reference type named Temp and point it to the same node that Front is pointing to. 
2) re-assign Front to the Next value that the node Front is referencing
3) re-assign the next property on the temp node to null

## Peek O(1)
* return Front - lets you look at front node