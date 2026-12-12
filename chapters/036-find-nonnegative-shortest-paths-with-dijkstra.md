# Chapter 036 - Find Nonnegative Shortest Paths with Dijkstra

## Core idea

Dijkstra repeatedly settles the not-yet-settled vertex with smallest known distance, then relaxes outgoing edges. It requires nonnegative edge weights. A min-priority queue may contain stale entries; skip an entry when its distance no longer equals dist[u]. Use a large sentinel and guard addition against overflow for production code.

## Worked example

Edges 0→1(4), 0→2(1), 2→1(2): settle 0, then 2; improve dist[1] from 4 to 3.

## Complexity

With a binary heap, O((V+E) log V) time and O(V+E) graph/queue space.

## Practice - solved

**Question:** Why does Dijkstra fail with negative edges? Answer: a later route can reduce a vertex already treated as final.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Compute distances from source 0 in a weighted directed graph.

**C++17 solution:**

```cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;
vector<long long>dijkstra(const vector<vector<pair<int,int>>>&g,int s){const long long INF=1LL<<60;vector<long long>d(g.size(),INF);priority_queue<pair<long long,int>,vector<pair<long long,int>>,greater<pair<long long,int>>>q;d[s]=0;q.push({0,s});while(!q.empty()){auto[du,u]=q.top();q.pop();if(du!=d[u])continue;for(auto[v,w]:g[u])if(du+w<d[v]){d[v]=du+w;q.push({d[v],v});}}return d;}
int main(){vector<vector<pair<int,int>>>g(3);g[0]={{1,4},{2,1}};g[2]={{1,2}};for(auto x:dijkstra(g,0))cout<<x<<' ';}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Shortest Paths](https://algs4.cs.princeton.edu/44sp/)
