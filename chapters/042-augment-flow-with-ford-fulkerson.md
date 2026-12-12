# Chapter 042 - Augment Flow with Ford–Fulkerson

## Core idea

Ford–Fulkerson repeatedly finds any residual source-to-sink path, sends the path's bottleneck amount, and adds reverse residual capacity. With integer capacities, each augmentation increases flow by at least one, so it terminates; runtime can depend on flow value and poor path choices. DFS is a simple path finder.

## Worked example

Residual path capacities 4, 2, 7: augment 2; subtract 2 from forward edges and add 2 to their reverse edges.

## Complexity

For integer capacities, DFS Ford–Fulkerson is O(E·F) in a common bound, where F is max flow; arbitrary real capacities need care.

## Practice - solved

**Question:** Why add reverse residual capacity? Answer: it lets later paths reroute or cancel part of an earlier decision.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Implement DFS-based augmentation on a small capacity matrix.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
bool dfs(int u,int t,vector<vector<int>>&r,vector<int>&p,vector<bool>&seen){seen[u]=true;if(u==t)return true;for(int v=0;v<(int)r.size();++v)if(!seen[v]&&r[u][v]>0){p[v]=u;if(dfs(v,t,r,p,seen))return true;}return false;}
int maxFlow(vector<vector<int>>r,int s,int t){int flow=0,n=r.size();vector<int>p(n);while(true){vector<bool>seen(n);fill(p.begin(),p.end(),-1);if(!dfs(s,t,r,p,seen))break;int add=1e9;for(int v=t;v!=s;v=p[v])add=min(add,r[p[v]][v]);for(int v=t;v!=s;v=p[v]){r[p[v]][v]-=add;r[v][p[v]]+=add;}flow+=add;}return flow;}
int main(){vector<vector<int>>r{{0,3,2,0},{0,0,1,2},{0,0,0,3},{0,0,0,0}};cout<<maxFlow(r,0,3);}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Maximum Flow](https://algs4.cs.princeton.edu/64maxflow/)
