# TREES
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html

## terminology:
* node: data item
* root: the first/top node
* left child: the node that is positioned to the left of the root
* right child: the node that is right of the root
* edge: the link between two nodes
* leaf: node that does not contain either a left or right child node
* height: height is determined by the number of edges from teh root to the bottommost node

## Traversals
### Depth First
* traverses the height of the tree
1) Preorder: Root, Left, Right
* pseudo code:
```
ALGORITHM PreOrder(root)
{
	OUTPUT <-- root.Value

    if root.LeftChild is not NULL
        PreOrder(root.LeftChild)

    if root.RightChild is not NULL
        PreOrder(root.RightChild)
}
```
* root is looked at first, put it on the call stack
* read code from top to bottom
* if root has a LeftChild, that becomes our root node and then it is pushed onto the call stack
* continues until we reach a leaf
* the leaf node will pop off of the call stack and the root will be assigned to the node before the leaf
* now it will look for root.RightChild (since we already found root.LeftChild)
* if it has already checked for leftchild and rightchild, that node will pop off and the root will now be the root above that root.
* you should end up with the top/root node as the only node left in the call stack.

2) Inorder: Left, Root, Right
```
ALGORITHM InOrder(node)
// INPUT <-- root node
// OUTPUT <-- inorder output of tree nodes

    if node.LeftChild is not NULL
        InOrder(node.LeftChild)

    OUTPUT <-- node.Value

    if node.RightChild is not null
        InOrder(node.RightChild)
```

3) Postorder: Left, Right, Root
```
ALGORITHM PostOrder(node)
// INPUT <-- root node
// OUTPUT <-- postorder output of tree nodes

    if node.LeftChild is not NULL
        InOrder(node.LeftChild)

    if node.RightChild is not null
        InOrder(node.RightChild)

    OUTPUT <-- node.Value
```

### Breadth First
* iterates through the tree by going through each level of the tree node by node

1) put the root Node into the queue(`Queue.Enqueue(root)`)
2) Dequeue  your Node
3) Enqueue both the root.LeftChild and root.rightChild
4) Dequeue the left child node
5) Enqueue the children of the left child node
6) Dequeue the front of the queue (it will be one of the children of the left child)
7) Enqueue the children
8) only Enqueue if the node.LeftChild or node.RightChild is not null
9) Dequeue until there are no more nodes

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

## Binary Trees
* trees that contain no more than 2 children

### Adding a node:
* there is no order so it doesn't matter where a node gets placed
strategy: fill all child spots from the top down
- breadth first traversal
- find the first node that does not have 2 child nodes and insert the new node as a child - left to right

### Big O
* big O time of insertion = O(n)
* big O space of insertion = O(w) - w = largest width of tree

## Binary Search Trees
* type of tree where all values are smaller than the root are placed to the left and all values that are larger than root are placed to the right

### Searching a BST
* compare the node you are looking for against each root of the tree
* if the value is larger or smaller, you will go either left or right
* Use a while loop

### Big O
time: O(log n) - we can reduce our searches because we eliminate entire branches each time

space: O(1)