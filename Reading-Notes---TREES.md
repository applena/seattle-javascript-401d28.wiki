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
2) Inorder: Left, Root, Right
3) Postorder: Left, Right, Root

### Breadth First

## Binary Trees

## Binary Search Trees