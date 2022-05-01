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

### Note
The vertices are numbered starting with 1,2,... up to nV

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
There are multiple algorithms that solve this problem. We use Tarjan's strongly connected components algorithm. For our implementation of the algorithm, see [tcc_and_tarjan.py](https://github.com/ylok/algorithms/blob/main/code/tcc_and_tarjan.py)

More information: https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm

## Explanation
### TarjanSCC
This function is the main function call for the algorithm
#### Initializations
```
def TarjanSCC(nv,ed,excl=[]):
   # Initializations
   global nVert
   global edges
   global soNum
   global soCounter
   global lowlink
   global onStack
   global stack
   global SCC
   nVert=nv
   edges=ed
   soNum  =[-1 for i in range(nVert+1)] 
   for i in range(len(excl)):
      if excl[i]:
         soNum[i+1]=nVert+1
   soCounter=1
   lowlink=[nVert for i in range(nVert+1)]
   onStack=[0 for i in range(nVert+1)]
   stack=[]
   SCC=[]
```
Note that the `excl` variable is included for use in the [Top Trading Cycle](https://github.com/ylok/algorithms/wiki/Top-Trading-Cycle) algorithm, but it is not used when using Tarjan's SCC algorithm for other problems. When calling the function, do not include an argument for `excl`.
#### Algorithm
```
   # Algorithm 
   for v in range(1,nVert+1):
      if soNum[v]==-1:
         strongconnect(v)
   return
```
For each vertex in the graph that hasn't been visited yet, start the search at that vertex. Once all the vertices have been visited, end the function.

### strongconnect
This recursive function is the core of the algorithm
#### Initializations
```
def strongconnect(v):
   # Initializations
   global soNum      # short for "Search Order Number"
   global soCounter  # short for "Search Order Counter"
   global lowlink
   global onStack
   global stack
   global SCC
   soNum[v]=soCounter 
   lowlink[v]=soCounter
   soCounter+=1
   onStack[v]=1
   stack+=[v]
```
The initializations of this recursive function are crucial for the algorithm. This function will only be called once for every vertex in the graph. We keep track of the order in which the the vertices of the graph are called with `soNum[v]` and `soCounter` and add it to the end of `stack`. The `lowlink[v]` value for the vertex represents the earliest vertex on the stack that is reachable by that vertex. Since the vertex was just added to the stack, its `lowlink[v]` is itself. 

While a vertex is still on the stack, it is not part of any strongly connected components that have already been found. When the vertex is removed from the stack, it is because a strongly connected component has been found that the vertex belongs to. It cannot belong to more than one strongly connected component because, if it did, those two strongly connected components would in fact form one larger strongly connected component. These facts will be important for Parts 3-5 below.

#### Algorithm and Parts 1-4
```
   # Algorithm 
   for e in edges:
      # Part 1: Valid edge
      if e[0]!=v: 
         continue
      # Part 2: Unvisited vertex
      if soNum[e[1]]==-1: 
         strongconnect(e[1])
         lowlink[v]=min(lowlink[v],lowlink[e[1]])
      # Part 3: Already visited, still on stack
      elif onStack[e[1]]:
         lowlink[v]=min(lowlink[v],soNum[e[1]])
      # Part 4: Already visited, no longer on stack
      else:
         pass
```
The algorithm iterates through each edge in our adjacency list and does the following:  
  
Part 1 checks that the edge goes out from the current vertex. We only want edges that go out of the current vertex for our next steps.  
  
Part 2 checks if we have not visited the vertex on the other side of the given edge yet. If we have not, we first continue the algorithm for this other vertex. Then, if this other vertex is able to reach a vertex earlier up on the stack then what we have currently identified for the current vertex, it follows that the current vertex is ALSO able to reach this earlier vertex through the path current vertex -> other vertex -> earlier vertex. We update `lowlink` of the current vertex accordingly.  
  
In Part 3, if the vertex on the other side of the given edge has already been visited and it is still on the stack, that means the current vertex is backtracking to an earlier vertex on the stack and is forming a cycle. While this cycle is a connected component, there could be other vertices in the graph not part of this cycle but that are a part of the strongly connected component containing this cycle. Therefore we do not identify the strongly connected component just yet. Instead we update the `lowlink[v]` of the current vertex and will wait until the conclusion/part 5.  
  
In Part 4, if the vertex on the other side of the given edge has already been visited and is NOT on the stack anymore, that means that vertex already belongs to a strongly connected component. The current vertex is not a part of this strongly connected component because, if it had been, it would have been visited while the vertices in the strongly connected component were still on the stack. Therefore there is no reason to follow this edge and so the algorithm passes
#### Conclusion (Part 5)
```
   # Conclusion (Part 5)
   if soNum[v]==lowlink[v]:
      comp=stack[stack.index(v):]
      stack=stack[:stack.index(v)]
      for a in comp:
         onStack[a]=0
      SCC+=[comp]
   return
```
For the current vertex, after traversing all out-going edges from this vertex (and the out-going edges from those vertices, and so forth...), if the earliest vertex reachable in the stack is the current vertex, then all vertices on the stack from the current vertex forward form a strongly connected component. We therefore remove these vertices from the stack and add them to our list of strongly connected components.  
  
Because the algorithm will search out the entire subtree from the current vertex before deciding if it belongs to a strongly connected component or not, it will naturally identify any strongly connected components that are further downstream and remove them from the stack first before identifying the strongly connected component of the current vertex. Therefore what is left on the stack will only be those vertices that are not yet part of a strongly connected component but that belong to the strongly connected component of the current vertex; if they didn't, they would have been removed from the stack previously.

After all vertices that are reachable from the starting vertex have been visited, the algorithm returns back to the TarjanSCC() function.

## Example walkthrough
Input:
```
nV=5
ed=[[1,2],[2,3],[3,4],[2,4],[3,5],[5,2]]
TarjanSCC(nV,ed)
```
![Example of a directed graph for Tarjan Strongly Connected Components (SCC) algorithm](https://github.com/ylok/algorithms/blob/main/images/tarjanSCC_example1.png)  
Algorithm:
```
# Note: ignore the values of soNum[0] and lowlink[0]. There is no 0th vertex in the graph
Start at Vertex  1
soNum   = [-1, 1, -1, -1, -1, -1]
lowlink = [5, 1, 5, 5, 5, 5]
stack   = [1]
Follow edge 1->2, at Vertex 2 now
soNum   = [-1, 1, 2, -1, -1, -1]
lowlink = [5, 1, 2, 5, 5, 5]
stack   = [1, 2]
Follow edge 2->3, at Vertex 3 now
soNum   = [-1, 1, 2, 3, -1, -1]
lowlink = [5, 1, 2, 3, 5, 5]
stack   = [1, 2, 3]
Follow edge 2->4, at Vertex 4 now
soNum   = [-1, 1, 2, 3, 4, -1]
lowlink = [5, 1, 2, 3, 4, 5]
stack   = [1, 2, 3, 4]

No edges outgoing from Vertex 4, evaluate Vertex 4 
soNum   = [-1, 1, 2, 3, 4, -1]
lowlink = [5, 1, 2, 3, 4, 5]
stack   = [1, 2, 3, 4]
The soNum and lowlink are the same for Vertex 4, therefore update SCC and stack
SCC     = [[4]] 
stack   = [1, 2, 3]
Back at Vertex 3

Follow edge 3->5, at Vertex 5 now
soNum   = [-1, 1, 2, 3, 4, 5]
lowlink = [5, 1, 2, 3, 4, 5]
stack   = [1, 2, 3, 5]

Edge 5->2 goes to Vertex 2, which is already on the stack. Update lowlink
soNum   = [-1, 1, 2, 3, 4, 5]
lowlink = [5, 1, 2, 3, 4, 2]

No other edges outgoing from Vertex 5, evaluate Vertex 5
soNum   = [-1, 1, 2, 3, 4, 5]
lowlink = [5, 1, 2, 3, 4, 2]
stack   = [1, 2, 3, 5]
The soNum and lowlink are the different for Vertex 5 (5!=2), therefore do nothing
SCC     = [[4]]
stack   = [1, 2, 3, 5]
Back at Vertex 3

No other edges outgoing from Vertex 3, evaluate Vertex 3
soNum   = [-1, 1, 2, 3, 4, 5]
lowlink = [5, 1, 2, 2, 4, 2]
stack   = [1, 2, 3, 5]
The soNum and lowlink are the different for Vertex 3 (3!=2), therefore do nothing
SCC     = [[4]]
stack   = [1, 2, 3, 5]
Back at Vertex 2

Edge 2->4 goes to Vertex 4, which has already been visited and is no longer on the stack 
i.e. is already part of a strongly connected component. Do nothing

No other edges outgoing from Vertex 2, evaluate Vertex 2
soNum   = [-1, 1, 2, 3, 4, 5]
lowlink = [5, 1, 2, 2, 4, 2]
stack   = [1, 2, 3, 5]
The soNum and lowlink are the same for Vertex 2, therefore update SCC and stack
SCC     = [[4], [2, 3, 5]] 
stack   = [1]
Back at Vertex 1

No other edges outgoing from Vertex 1, evaluate Vertex 1
soNum   = [-1, 1, 2, 3, 4, 5]
lowlink = [5, 1, 2, 2, 4, 2]
stack   = [1]
The soNum and lowlink are the same for Vertex 1, therefore update SCC and stack
SCC     = [[4], [2, 3, 5], [1]] 
stack   = []

All vertices have been visited. End function
```
Output:
```
>>> SCC
[[4], [2, 3, 5], [1]]
```
Note: If the algorithm had started from a different vertex e.g. 3, the search path would have been different however the output would have been the same. 

## More examples
Graph:  
![Another example for Tarjan's strongly connected components algorithm](https://github.com/ylok/algorithms/blob/main/images/tarjanSCC_example2.png)

Code:
```
nV=21
ed=[[10,9],[9,8],[8,10],[8,1],[1,2],[2,3],[3,4],[4,1],[1,11],
[11,12],[12,13],[13,12],[1,5],[5,6],[6,7],[7,1],[6,14],[14,15],
[15,16],[15,17],[16,17],[17,14],[19,21],[21,20],[20,19]]
TarjanSCC(nV,ed)
SCC

>>> SCC
[[12, 13], [11], [14, 15, 16, 17], [1, 2, 3, 4, 5, 6, 7], [8, 10, 9], [18], [19, 21, 20]]
```
If an edge is added going from 12->10, the output changes:
```
>>> SCC
[[14, 15, 16, 17], [1, 2, 3, 4, 11, 12, 13, 10, 9, 8, 5, 6, 7], [18], [19, 21, 20]]
```