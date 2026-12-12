# Chapter 043 - Find Augmenting Paths with Edmonds–Karp

## Core idea

Edmonds–Karp is Ford–Fulkerson with BFS to choose a shortest residual path by edge count. BFS makes path choice predictable and yields O(VE²) time, independent of the numeric maximum flow value. Update both forward and reverse residual capacities after each augmentation.

## Worked example

BFS explores residual neighbors level by level; when sink is reached, walk parent links backward to find the path bottleneck, then update residual edges.

## Complexity

O(VE²) time and O(V²) space for a capacity matrix; adjacency lists can reduce graph storage.

## Practice - solved

**Question:** What distinguishes Edmonds–Karp from basic Ford–Fulkerson? Answer: it uses BFS for every augmenting path.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Use BFS-based paths to compute maximum flow.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <algorithm>
using namespace std;
int maxFlow(vector<vector<int>>r,int s,int t){int n=r.size(),flow=0;vector<int>p(n);while(true){fill(p.begin(),p.end(),-1);queue<int>q;q.push(s);p[s]=s;while(!q.empty()&&p[t]==-1){int u=q.front();q.pop();for(int v=0;v<n;++v)if(p[v]==-1&&r[u][v]>0){p[v]=u;q.push(v);}}if(p[t]==-1)break;int add=1e9;for(int v=t;v!=s;v=p[v])add=min(add,r[p[v]][v]);for(int v=t;v!=s;v=p[v]){r[p[v]][v]-=add;r[v][p[v]]+=add;}flow+=add;}return flow;}
int main(){vector<vector<int>>r{{0,3,2,0},{0,0,1,2},{0,0,0,3},{0,0,0,0}};cout<<maxFlow(r,0,3);}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Maximum Flow](https://algs4.cs.princeton.edu/64maxflow/)
