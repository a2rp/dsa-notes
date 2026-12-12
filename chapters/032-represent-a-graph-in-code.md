# Chapter 032 - Represent a Graph in Code

## Core idea

An adjacency list stores each vertex's neighbors and is compact for sparse graphs: O(V+E) space. An adjacency matrix stores a V×V table, making edge checks O(1) but requiring O(V²) space. For an undirected edge, add each endpoint to the other's list. Avoid duplicate edges unless the model allows them.

## Worked example

Edges 0–1, 0–2, 1–2 yield lists 0:[1,2], 1:[0,2], 2:[0,1].

## Complexity

Build an adjacency list in O(V+E); iterate all neighbors in O(V+E).

## Practice - solved

**Question:** Which representation is usually better for a sparse graph? Answer: adjacency lists.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Build an undirected adjacency list and print neighbors.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
int main(){int n=4;vector<vector<int>> g(n);vector<pair<int,int>> edges{{0,1},{0,3},{1,2}};for(auto [u,v]:edges){g[u].push_back(v);g[v].push_back(u);}for(int u=0;u<n;++u){cout<<u<<":";for(int v:g[u])cout<<' '<<v;cout<<'\\n';}}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Graphs](https://algs4.cs.princeton.edu/41graph/)
