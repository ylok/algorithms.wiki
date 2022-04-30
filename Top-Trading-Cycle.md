## Problem Setup:  
N agents possess N items, one item each (the nth agent possesses the nth item). Each agent also has a list of preferences of which items they prefer over others: this list contains all items ranked from most to least desirable (no ties). The goal is to identify any trades that would be beneficial for everyone involved i.e. each person would receive an item further up on their preference list than what they currently have. Once the trades are made, also identify the final items that each agent would possess.  

More information: https://en.wikipedia.org/wiki/Top_trading_cycle

## Inputs
### Description
m: an N x N matrix, where the N-1th row represents the Nth agent and the columns is the agent's preference list (most desired item = value at 0th index, least desired item = value at N-1th index)

### Example
```
m=[[4,2,1,3],
[3,1,2,4],
[1,3,2,4],
[1,2,3,4]]
```
In this example, the 1st agent wants the 4th item the most, the 2nd item the second-most, and so on...

### Note 
The agents and items and indexed from 1,2,...to N while the algorithm will index the agents and items from 0,1,... to N-1 in the arrays and matrices. This is a preference of us (the coders). We will mark where this affects the algorithm.

## Outputs:
### Description
trades: an Q x 2 matrix, where Q represents the number of trades found by the algorithm. Each row represents a trade that is a directed edge/ordered pair i.e. The agent in column 0 gives their item to the agent in column 1 (the agent in column 0 will be the receiver of an item in a separate trade)
finalgifts: an N-sized array, where the value at the N-1th index represents the item that the Nth agent possesses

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

## Implementation:


## Explanation: