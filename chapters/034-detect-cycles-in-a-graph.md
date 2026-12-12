# Chapter 034 - Detect Cycles in a Graph

## Core idea

Cycle rules depend on graph type. In an undirected DFS, seeing a visited neighbor other than the current node's parent indicates a cycle. In a directed graph, a back edge to a node currently on the recursion path indicates a cycle; merely seeing any visited node is insufficient. Self-loops and parallel edges need explicit policy.

## Worked example

Undirected triangle 0–1–2–0 has a cycle; a chain 0–1–2 does not.

## Complexity

O(V+E) time and O(V) visited state plus up to O(V) recursion.

## Practice - solved

**Question:** In undirected DFS, why ignore the parent edge? Answer: it is the same edge used to enter the current node, not a cycle.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Detect an undirected cycle using DFS and parent tracking.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
bool dfs(int u,int p,const vector<vector<int>>&g,vector<bool>&seen){seen[u]=true;for(int v:g[u]){if(!seen[v]){if(dfs(v,u,g,seen))return true;}else if(v!=p)return true;}return false;}
int main(){vector<vector<int>>g{{1,2},{0,2},{0,1}};vector<bool>s(g.size());cout<<dfs(0,-1,g,s);}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Graphs](https://algs4.cs.princeton.edu/41graph/)
