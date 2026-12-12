# Chapter 035 - Choose a Shortest-Path Method

## Core idea

Shortest path minimizes total edge weight. BFS fits unweighted/equal-weight edges. Dijkstra fits nonnegative weights. Bellman–Ford permits negative edges and can detect reachable negative cycles. Floyd–Warshall computes all-pairs distances in O(V³). Define what unreachable means and whether negative weights are allowed before choosing.

## Worked example

A→B cost 4, A→C cost 1, C→B cost 1: the shortest A-to-B route is A-C-B with cost 2, not the direct edge.

## Complexity

Algorithm choice sets complexity: BFS O(V+E), Dijkstra typically O((V+E) log V), Bellman–Ford O(VE).

## Practice - solved

**Question:** Can Dijkstra safely handle a negative-weight edge? Answer: no; its greedy finalized-distance assumption fails.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Name a suitable algorithm for unweighted shortest paths. Answer: BFS.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
int main(){cout<<"Unweighted: BFS\\nNonnegative weights: Dijkstra\\nNegative edges: Bellman-Ford\\nAll pairs, small V: Floyd-Warshall\\n";}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Shortest Paths](https://algs4.cs.princeton.edu/44sp/)
