Welcome to the dectrees wiki!
This app represents a prototype for interactive decision trees applied to big data benchmark comparison.

The following three images show the decision tree in its optimized display mode, complete displaymode and the specific tree selection.

![OptimizedSwimming](https://user-images.githubusercontent.com/75834689/179480209-e37676d3-06c7-423d-b683-49fc58926188.png)
The optimized mode sorts all decision criteria starting with the highest number of distinct labels which in this case is the price with three different kinds of prices. Also for the next criterion, the one is chosen which splits the three created subgroups (Taunabad & Seedammbad, Eschersheim & Brentanobad, Kronberg) of the distinct prices the best by having the highest number of distinctive labels within each subgroup. This process of finding the best splitting criterium for the remaining subgroups of the tree is repeated recursively until the leaf nodes are reached. In contrast to the ML model, each decision criterium can only be applied once for each subgroup.
As Kronberg was already identified by its price and the leaf node was reached with a single decision, Eschersheim and Brentanobad can be differentiated by a second decision criterion of free parking. For Taunabad and Seedammbad free parking is not chosen to split the two as they have the same labels. Instead crowded is chosen here. The optimized tree shows all swimming pools selected, except for free parking with a label of "No". In this figure, only Brentanobad was deselected by the decision process. The optimized mode is intended to be used for large data sets where conciseness is more important than the full transparency of every decision node. Therefore, it minimizes the tree depth to reach the leaf nodes as fast as possible.
![SwimmingTreeFull](https://user-images.githubusercontent.com/75834689/179480232-44b2b4cc-00f9-4130-90a6-99c3040293c6.png)
![SwimmingTreeSelected](https://user-images.githubusercontent.com/75834689/179480244-259e7148-d624-4a2a-b000-9d19166f35a1.png)

