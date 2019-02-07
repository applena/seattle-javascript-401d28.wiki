# Graphs
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-30/resources/graphs.html

* a collection of vertices/nodes connected by line segments named edges

* vertex = node. data object that can have 0 or more adjacent vertices
* Edge = connection between two nodes
* neighbor = adjacent nodes (connected via an edge)
* degree = number of edges connected to the vertex

## Directed vs Undirected
### Undirected Graphs
* a graph where each edge is undirected or bi-directional

### Directed Graphs (Digraph)
* graph where every edge is directed

## Complete vs Connected vs Disconnected
### Complete Graphs
* all nodes are connected to all other nodes

### Connected
* all nodes have at least one edge connecting them to each other

### Disconnected
* some vertices may not have edges

## Acyclic vs Cyclic
###Acyclic Graph
* a graph without cycles - TREE

### Cyclic Graphs
* a graph with cycles

### Graph Representation
1. Adjacency Matrix
* a 2-Dimensional array where each node is listed on the top and down the side with the connections written in
2. Adjacency List
* collection of linked lists or array that lists all of the other vertices that are connected

## Weighted Graphs
* a graph where numbers are assigned to its edges

## Traversals
### Breadth First
* must specify a startNode
* like a tree breadth first but possibility of cycles
* put a flag from false to true when visited
#### Algorithm
1. enqueue the declared start node into the Q
2. Create a loop that will run while the node still have nodes present
3. Dequeue the first node from the Q
4. If the Dequeue node has unvisited child nodes, make the unvisited children as visited and re-insert them back into the queue
#### Notes:
* will not traverse islands
* only outputs nodes that are connected to the root

### Depth First
####Algorithm
1. push the root node into the stack
2. start a while loop while the stack is not empty
3. peek at the top node in the stack
4. if the top node has unvisited children, mark the top node as visited, and then push any unvisited children back into the stack
5. if the top node does not have any unvisited children, pop that node off the stack
6 repeat until the stack is empty
