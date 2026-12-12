# Chapter 037 - Handle Negative Edges with Bellman–Ford

## Core idea

Bellman–Ford relaxes every edge V−1 times. Any shortest simple path has at most V−1 edges. A further possible relaxation means a reachable negative-weight cycle exists, so no finite shortest distance is defined for affected paths. Unreachable vertices must not be relaxed from an infinite distance.

## Worked example

With edges 0→1(4), 0→2(5), 2→1(-3), two passes produce dist[1]=2.

## Complexity

O(VE) time and O(V) distance space.

## Practice - solved

**Question:** How many full relaxation passes are sufficient without a reachable negative cycle? Answer: V−1.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Return distances and report a reachable negative cycle.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
struct E{int u,v,w;};
int main(){int n=3,s=0;vector<E>e{{0,1,4},{0,2,5},{2,1,-3}};const long long I=1LL<<60;vector<long long>d(n,I);d[s]=0;for(int i=1;i<n;++i)for(auto x:e)if(d[x.u]!=I&&d[x.u]+x.w<d[x.v])d[x.v]=d[x.u]+x.w;bool neg=false;for(auto x:e)if(d[x.u]!=I&&d[x.u]+x.w<d[x.v])neg=true;cout<<d[1]<<' '<<neg;}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Shortest Paths](https://algs4.cs.princeton.edu/44sp/)
