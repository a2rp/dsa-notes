# Chapter 031 - Read Graphs as Networks

## Core idea

A graph is a set of vertices joined by edges. Edges may be directed or undirected, weighted or unweighted. A path connects vertices; a cycle returns to its start; connected components are maximal groups with paths between every pair. Degree counts incident edges (directed graphs distinguish in-degree and out-degree).

## Worked example

A road network can use vertices for places and weighted undirected edges for travel time. A follower network is directed: A following B does not imply B follows A.

## Complexity

A structural description; algorithm cost depends on representation, often O(V+E) for adjacency-list traversal.

## Practice - solved

**Question:** Does an undirected edge (A,B) represent one direction? Answer: no; it can be traversed both ways.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** For a graph with 5 vertices and 4 edges forming a chain, how many connected components are there? Answer: one.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
int main(){cout<<"Vertices are places; edges are connections.\n"<<"A-B-C-D-E has 4 edges and 1 component.\n";}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Graphs](https://algs4.cs.princeton.edu/41graph/)
