## Problem Setup
A directed graph is said to be _strongly connected_ if every vertex is reachable from every other vertex in a graph. In other words, regardless of which node a program starts at, if the program is able to reach every other vertex in the graph then the graph is said to be strongly connected.

When an entire graph is not strongly connected, it may have subgraphs (i.e. parts of the graph) that are strongly connected. The problem is to identify all the strongly connected components of a graph.

More information: https://en.wikipedia.org/wiki/Strongly_connected_component
## Inputs
### Description
- `nV` is the number of vertices in a graph
- `ed` is the adjacency list for the edges in the graph, where each pair is an _ordered_ pair i.e. each edge can only be traversed one-way

### Example
```
nV=5
ed=[[1,2],[2,3],[3,4],[2,4],[3,5],[5,2]]
```
The above example is the following directed graph:  

![Example of a directed graph for Tarjan Strongly Connected Components (SCC) algorithm](https://github.com/ylok/algorithms/blob/main/images/tarjanSCC_example1.png)

## Outputs
### Description
-`SCC` is a array of lists, where each list is a collection of vertices that form a strongly connected component
### Example
```
>>> SCC
[[4], [2, 3, 5], [1]]
```
As seen in the image above, vertices 2, 3, and 5 are all reachable from one another regardless of where the program starts amongst the three and therefore they form a strongly connected component. Vertices 1 and 4 are not reachable from any other vertex or cannot themselves reach another vertex, therefore they belong to strongly connected components of size 1 i.e. that only include themselves.

## Implementation


## Explanation

## Example walkthrough

## More examples