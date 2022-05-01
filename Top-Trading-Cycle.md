## Problem Setup
N agents possess N items, one item each (the nth agent possesses the nth item). Each agent also has a list of preferences of which items they prefer over others: this list contains all items ranked from most to least desirable (no ties). The goal is to identify any trades that would be beneficial for everyone involved i.e. each person would receive an item further up on their preference list than what they currently have. Once the trades are made, also identify the final items that each agent would possess.  

More information: https://en.wikipedia.org/wiki/Top_trading_cycle

## Inputs
### Description
- `m` is an N x N matrix, where the N-1th row represents the Nth agent and the columns is the agent's preference list (most desired item = value at 0th index, least desired item = value at N-1th index)

### Example
```
m=[[4,2,1,3],
[3,1,2,4],
[1,3,2,4],
[1,2,3,4]]
```
In this example, the 1st agent possesses Item 1 but wants Item 4 the most, followed by Items 2, 1, and 3. The 2nd agent possesses item 2 but wants Item 3 the most, followed by items 1, 2, and 4. And so on...

### Note 
The agents and items and indexed from 1,2,...to N while the algorithm will index the agents and items from 0,1,... to N-1 in the arrays and matrices. This is a preference of us (the coders). We will mark where this affects the algorithm (search the page for "Agent-Array Indexing").

## Outputs
### Description
- `trades` is an Q x 2 matrix, where Q represents the number of trades found by the algorithm. Each row represents a trade that is a directed edge/ordered pair i.e. The agent in column 0 will receive the item from the agent in column 1 (the agent in column 1 will be the receiver of an item in a separate trade)  
- `finalgifts` is an N-sized array, where the value at the N-1th index represents the item that the Nth agent possesses

### Example
```
>>> trades
[[1, 4], [4, 1]]
>>> finalgifts
[4, 2, 3, 1]
```

The algorithm found two trades: Agent 1 gives Item 1 to Agent 4, and Agent 4 gives item 4 to Agent 1. After all trades, Agent 1 possesses Item 4, Agent 2 still possesses Item 2, and so forth.

### Note
Because of how the algorithm works, an agent will never possess an "intermediate" item i.e. the agent will only either possess its starting item or the item it receives from a trade. If an agent participates in a trade, it will only participate in two trades: one where it gives its starting item away and one where it receives its final item (which is the most desired item the agent could receive when only trades that benefit everyone are made).

## Implementation
See [tcc_and_tarjan.py](https://github.com/ylok/algorithms/blob/main/code/tcc_and_tarjan.py)

## Explanation
### Initializations
```
def toptradingcycle(m):
   # Initializations
   global nVert
   global edges
   global foundTCC
   global trades
   global finalgifts
   nVert=len(m)
   foundTCC=[0 for i in range(nVert)]
   highestRemaining=[0 for i in range(nVert)]
   trades=[]
   finalgifts=[i+1 for i in range(nVert)]  # Agent-Array Indexing
```
### Algorithm and Part 1: Already found
The algorithm will iterate through each agent unless they have already been involved in a trade. If so, then it skips to the next agent
```
   # Algorithm
   for i in range(nVert):
      # Part 1: Already found
      if foundTCC[i]:
         continue
```
### Part 2: Identify edges
For each agent that hasn't been involved in a trade (`foundTCC[j]` is `False`), we identify the most desired item for that agent that hasn't already been claimed by another agent. We create an edge denoting that this agent is willing to participate in a trade if they receive this item from the trade.
```
      # Part 2: Identify edges
      edges=[]
      for j in range(nVert):
         if foundTCC[j]:
            continue
         for k in range(highestRemaining[j],nVert):
            if m[j][k]!=-1:
               highestRemaining[j]=k
               break
         edges+=[[j+1,m[j][highestRemaining[j]]]]  # Agent-Array Indexing
```

### Part 3: Tarjan's SCC algorithm
After part 2, we have a list of edges that represent sides of a trade that each agent is willing to participate in. These edges form a graph with directed edges. Any cycles in this graph represent trades that would be beneficial for everyone involved. We are guaranteed to find at least one cycle in this list of edges, even if it is a cycle of 1 i.e. the most desired item of an agent is the item that agent already possesses.   
  
We use Tarjan's strong connected components algorithm to identify these cycles. See the separate wiki page in this repository for an explanation of Tarjan's algorithm. The output of the algorithm will be the list of cycles (or, if an agent belongs to no cycle, it will simply return the agent).
```
      # Part 3: Tarjan's SCC algorithm
      TarjanSCC()
```
### Part 4: Bookkeeping and Conclusion
For each cycle identified in the previous step (including cycles of 1, although we must first check to make sure that the cycle exists when only a single agent is returned), we keep a record of the trades, the items that each agent receives (`finalgifts`), and the agents that have participated in a trade (`foundTCC`). We then mark in the preference lists of all other agents that a given item is no longer available.  
  
After the algorithm has iterated through each agent, the function returns. The list of trades and final items can be accessed via the global variables `trades` and `finalgifts`
```
      # Part 4: Bookkeeping
      update=[]
      for comp in SCC:
         if len(comp)==1 and m[comp[0]-1][highestRemaining[comp[0]-1]]!=comp[0]:  # Agent-Array Indexing
            continue
         elif len(comp)==1:
            foundTCC[comp[0]-1]=1  # Agent-Array Indexing
            update+=[comp[0]]
         else:
            for a in comp:
               trades+=[[a,m[a-1][highestRemaining[a-1]]]]  # Agent-Array Indexing
               finalgifts[a-1]=m[a-1][highestRemaining[a-1]]  # Agent-Array Indexing
               foundTCC[a-1]=1  # Agent-Array Indexing
               update+=[a]
      for a in update:
         for j in range(nVert):
            m[j][m[j].index(a)]=-1
   return
```

## Example Walkthrough
Input:
```
m=[[4,2,1,3],
[3,1,2,4],
[1,3,2,4],
[1,2,3,4]]
toptradingcycle(m)
```
Algorithm
```
After i = 0:
edges = [[1, 4], [2, 3], [3, 1], [4, 1]]
SCC = [[1, 4], [3], [2]]
trades = [[1, 4], [4, 1]]
finalgifts = [4, 2, 3, 1]
foundTCC = [1, 0, 0, 1]

After i = 1:
edges = [[2, 3], [3, 3]]
SCC = [[3], [2]]
trades = [[1, 4], [4, 1]]
finalgifts = [4, 2, 3, 1]
foundTCC = [1, 0, 1, 1]

For i = 2 and i = 3, the algorithm continues
```
Output:
```
>>> trades
[[1, 4], [4, 1]]
>>> finalgifts
[4, 2, 3, 1]
```

## More Examples
```
m=[[1,2,3,4],
[1,3,2,4],
[1,2,3,4],
[1,2,3,4]]
toptradingcycle(m)
trades
finalgifts

>>> trades
[[2, 3], [3, 2]]
>>> finalgifts
[1, 3, 2, 4]
```

```
m=[[4,2,1,3],
[3,1,2,4],
[1,3,2,4],
[2,1,3,4]]
toptradingcycle(m)
trades
finalgifts

>>> trades
[[1, 4], [4, 2], [2, 3], [3, 1]]
>>> finalgifts
[4, 3, 1, 2]
```

```
m=[[3, 4, 6, 1, 7, 5, 2], 
[2, 5, 4, 6, 3, 7, 1], 
[6, 5, 1, 4, 7, 3, 2], 
[6, 4, 3, 2, 1, 5, 7], 
[7, 1, 2, 5, 6, 4, 3], 
[4, 1, 6, 2, 3, 7, 5], 
[6, 3, 2, 1, 7, 4, 5]]
toptradingcycle(m)
trades
finalgifts

>>> trades
[[6, 4], [4, 6], [3, 5], [5, 7], [7, 3]]
>>> finalgifts
[1, 2, 5, 6, 7, 4, 3]
```

Use the following code to generate more examples:
```
# Written in Python 2.7.13
import random
def example(n):
   m = []
   for i in range(n):
      l=[j+1 for j in range(n)]
      random.shuffle(l)
      m+=[l]
   return m
```

See also: http://www.usaco.org/index.php?page=viewproblem2&cpid=1206