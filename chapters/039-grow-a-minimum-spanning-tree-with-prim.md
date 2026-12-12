# Chapter 039 - Grow a Minimum Spanning Tree with Prim

## Core idea

Prim grows one tree: start at a vertex, repeatedly choose the lightest edge crossing from the included set to an outside vertex. A min-heap implementation discards edges leading to already-included vertices. It works with negative weights on an undirected graph; disconnected graphs require restarting per component.

## Worked example

For A-B=1, B-C=2, A-C=5, start A: choose A-B, then B-C; total 3.

## Complexity

O(E log V) time with adjacency lists and a binary heap.

## Practice - solved

**Question:** Does Prim need a source-to-destination target? Answer: no; it builds a spanning tree over the component.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Compute MST total weight using a priority queue from vertex 0.

**C++17 solution:**

```cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;
long long prim(const vector<vector<pair<int,int>>>&g){vector<bool>in(g.size());priority_queue<tuple<int,int,int>,vector<tuple<int,int,int>>,greater<tuple<int,int,int>>>q;q.push({0,0,-1});long long total=0;while(!q.empty()){auto[w,u,p]=q.top();q.pop();if(in[u])continue;in[u]=true;total+=w;for(auto[v,c]:g[u])if(!in[v])q.push({c,v,u});}return total;}
int main(){vector<vector<pair<int,int>>>g(3);g[0]={{1,1},{2,5}};g[1]={{0,1},{2,2}};g[2]={{0,5},{1,2}};cout<<prim(g);}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Minimum Spanning Trees](https://algs4.cs.princeton.edu/43mst/)
