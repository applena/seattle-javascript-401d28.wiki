everything can be a graph
two rules:
1) nodes/vertex
2) connections between nodes/vertex = edges

* directed edge = only goes one way
* non-directed edge = goes both ways
* weight = stuff added to the edge
* self-loop = one node moving within itself
* cycle = like a self-loop but it moves through multiple vertices/nodes
* degree = 
- out-degree = number of edges that go out from the node
- in-degree = number of edges that go in
* island = node with no edges

* real world:
* social media
* maps
* networks
* natural language processing - voice to text

* two ways to implement
1. Adjacency - drawings of nodes and edges

2. Matrix - a chart with 'to' on the top axis and 'from' on the side with connections

## Complete vs Connected
* connected = when you can go to any vertex in the graph to any other vertex (like following a path)
* complete = if you have an edge from any vertex to every other vertex - everything is connected to everything else (go from any node to any node with one step)

## Adjacency List
* combines a hashmap and a linked list
* each node is a key -> values are all the places you can go from the key stored as linked list values

## how to search for values in a graph:
* always given two nodes: start and end
** can you find a path between start and end
** can you find the most optimum path
### Breadth Frist
* will find you the most optimal path if there are no weights in the graph