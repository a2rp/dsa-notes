# Chapter 033 - Traverse Graphs with BFS and DFS

## Core idea

Breadth-first search (BFS) explores a graph level by level using a queue; on unweighted graphs it finds minimum-edge-count distances. Depth-first search (DFS) explores a path deeply before backtracking and is useful for components, cycle checks, and ordering. Mark vertices when enqueued or first entered to prevent repeated work.

## Worked example

From 0 with edges 0–1, 0–2, 1–3: BFS order may be 0,1,2,3; DFS order depends on neighbor order.

## Complexity

O(V+E) time and O(V) auxiliary space for adjacency lists.

## Practice - solved

**Question:** Which traversal gives shortest paths in an unweighted graph? Answer: BFS.

**Answer:** See the worked trace and the rule above; for graph questions, make edge direction, weights, and connectivity assumptions explicit.

## Coding challenge - solved

**Task:** Return BFS visitation order from a start vertex.

**C++17 solution:**

```cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;
vector<int>bfs(const vector<vector<int>>&g,int s){vector<bool>seen(g.size());vector<int>order;queue<int>q;seen[s]=true;q.push(s);while(!q.empty()){int u=q.front();q.pop();order.push_back(u);for(int v:g[u])if(!seen[v]){seen[v]=true;q.push(v);}}return order;}
int main(){vector<vector<int>>g{{1,2},{0,3},{0},{1}};for(int x:bfs(g,0))cout<<x<<' ';}
```

**Test:** Include disconnected vertices and a graph with only one vertex. For weighted algorithms, test ties and the weight constraints stated in the core idea.

## References

- [Princeton Algorithms: Graphs](https://algs4.cs.princeton.edu/41graph/)
