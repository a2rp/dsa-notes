# Chapter 038 - Connect Every Vertex with a Minimum Spanning Tree

## Core idea

A spanning tree connects all vertices of a connected, undirected weighted graph without cycles. A minimum spanning tree (MST) minimizes total edge weight. If the graph is disconnected, the result is a minimum spanning forest. Negative weights are allowed; direction is not part of the ordinary MST model.

## Worked example

For triangle edges A-B=1, B-C=2, A-C=5, choose weights 1 and 2; total is 3.

## Complexity

Prim and Kruskal commonly run in O(E log V) or O(E log E), depending on representation.

## Practice - solved

**Question:** Does an MST contain a cycle? Answer: no; removing any cycle edge keeps connectivity and lowers or preserves cost.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** How many edges does an MST on V vertices have? Answer: V−1 when connected.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
int main(){cout<<"A spanning tree on V connected vertices has V-1 edges.\\n";}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Minimum Spanning Trees](https://algs4.cs.princeton.edu/43mst/)
