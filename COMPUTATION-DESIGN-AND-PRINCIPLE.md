### Computational Thinking

| SI. No. | Idea                    | Description                                      | Can you use this in your project? | How and where?                                        |
| ------- | ----------------------- | ------------------------------------------------ | --------------------------------- | ------------------------------------------------------ |
| 1       | Decomposition           | Divide the problem into smaller manageable parts | Yes                               | Break down the shortest path algorithm into steps        |
| 2       | Pattern Recognition     | Identifying common recurring patterns             | Yes                               | Identify iterative steps in Dijkstra's algorithm         |
| 3       | Abstraction             | Keep only the required data for the task         | Yes                               | Focus on necessary graph data for shortest path          |

### Techniques
| SI. No. | Idea                 | Description                                      | Can you use this in your project? | How and where?                                        |
| ------- | -------------------- | ------------------------------------------------ | --------------------------------- | ------------------------------------------------------ |
| 1       | Brute Force          | The definitional way of solving the problem      | BASED ON DESTINATION   |it is yes for worst-case scenarios ,also many irrelevant paths and performs redundant calculations also for worst case for searching in a tree                                      |
| 2       | Divide and Conquer   | Divide the problem into smaller parts and solve | Yes                               | sorting the vertexes based on severity |
| 3       | Decrease and Conquer | Decrease the input size in each solution phase  | no                              |  |
| 4 | Transform and Conquer| Change the problem representation| yes (partially)  |all node considered unreachable from the source until the algorithm begins processing and updates these distances based on the actual paths found|
 by changing the values from infinity to    to value found                                     |
| 5       | Dynamic Programming  | Smaller solutions contribute to larger          |     NO                      | AS THERE IS NO RECURRENCE RELATION|
| 6       | Greedy technique     | Select optimal choice in each iteration         | Yes                               | Utilize greedy approach to iteratively choose shortest paths between nodes for Dijkstra's algorithm |
| 7       | Space and Time Tradeoff | Optimize time at the expense of space        | no                              |  |
| 8       | Backtracking         | Prune the not required state space tree element | yes                                |  to trace the the parent,also for merging the arrays                                               |

### Principles
| SI. No. | Idea                           | Description                                           | Can you use this in your project? | How and where?                                         |
| ------- | ------------------------------ | ----------------------------------------------------- | --------------------------------- | ------------------------------------------------------- |
| 1       | Brave and Cautious Travel      | Travel till the dead end or breadth-wise              | yes                              |   in djikstra for find in shortest path and distance        |
| 2       | Pruning                        | Remove the not-required part                          | no                          | Eliminating           |
| 6       | Hierarchical Data and Trees    | Organization of data             | yes  |arranging the data of office and firestaion information  |
| 5       | Level Order Traversal          | From each level, left to right                        | YES                              | Traversal of nodes                                        |
| 7       | Edge Relaxation                | Select the minimum edge and make it part of solution   | YES                              | Optimization in finding the shortest path                 |
| 9       | Kleene Closure                 | Transitive property                                   | NO                               | Not applicable to pathfinding optimization      |
| 11      | Parental Dominance             | Maintain a priority data                              | NO                               | Not applicable to the current context of pathfinding      |
| 12      | Prefix and Suffix              | Generate prefix and suffix                            | NO                               |not applicable to pathfinding optimization      |
