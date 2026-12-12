# Chapter 041 - Model Maximum Flow in a Capacity Network

## Core idea

A flow sends units from source to sink without exceeding edge capacities and conserves flow at intermediate vertices. The maximum-flow value equals the capacity of a minimum source–sink cut. Residual edges describe how much additional flow can be sent and how previous choices can be undone.

## Worked example

For s→a capacity 3, a→t capacity 2, maximum flow is at most 2 because the second edge is the bottleneck.

## Complexity

Residual-network methods repeat augmentations; runtime depends on path-selection strategy and capacity model.

## Practice - solved

**Question:** Can intermediate vertices create or destroy flow? Answer: no; incoming flow must equal outgoing flow.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Find the bottleneck of a path whose residual capacities are 7, 3, and 5. Answer: 3.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int bottleneck(const vector<int>&path){int b=path[0];for(int c:path)b=min(b,c);return b;}
int main(){cout<<bottleneck({7,3,5});}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Maximum Flow](https://algs4.cs.princeton.edu/64maxflow/)
