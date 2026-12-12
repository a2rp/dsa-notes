# Chapter 040 - Build a Minimum Spanning Tree with Kruskal

## Core idea

Kruskal sorts all edges by weight and adds an edge only when its endpoints belong to different components. A disjoint-set union (DSU) structure supports this test efficiently with path compression and union by rank/size. Stop after V−1 accepted edges for a connected graph.

## Worked example

Sort triangle edges 1,2,5. Add weights 1 and 2; the weight-5 edge would form a cycle, so skip it.

## Complexity

O(E log E) for sorting; DSU operations are nearly constant amortized.

## Practice - solved

**Question:** What prevents Kruskal from adding a cycle? Answer: it checks whether endpoints are already in the same DSU component.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Return the MST total for an edge list.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
struct E{int u,v,w;};
struct DSU{vector<int>p,s;DSU(int n):p(n),s(n,1){for(int i=0;i<n;++i)p[i]=i;}int f(int x){return p[x]==x?x:p[x]=f(p[x]);}bool join(int a,int b){a=f(a);b=f(b);if(a==b)return false;if(s[a]<s[b])swap(a,b);p[b]=a;s[a]+=s[b];return true;}};
int main(){vector<E>e{{0,1,1},{1,2,2},{0,2,5}};sort(e.begin(),e.end(),[](auto a,auto b){return a.w<b.w;});DSU d(3);int total=0;for(auto x:e)if(d.join(x.u,x.v))total+=x.w;cout<<total;}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Minimum Spanning Trees](https://algs4.cs.princeton.edu/43mst/)
