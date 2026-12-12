# Chapter 071 - Add Essential Graph Tools

## Directed acyclic graphs and topological order

A topological ordering of a directed graph places every vertex before all vertices it points to. It exists only when the graph is a DAG. It is useful for course prerequisites, build dependencies, and scheduling.

Kahn's algorithm repeatedly removes a vertex whose indegree is zero. If fewer than V vertices are emitted, the graph contains a directed cycle.

~~~cpp
#include <queue>
#include <vector>
using namespace std;

vector<int> topologicalOrder(const vector<vector<int>>& graph) {
    int n = static_cast<int>(graph.size());
    vector<int> indegree(n, 0);
    for (const auto& edges : graph)
        for (int v : edges) ++indegree[v];

    queue<int> ready;
    for (int v = 0; v < n; ++v)
        if (indegree[v] == 0) ready.push(v);

    vector<int> order;
    while (!ready.empty()) {
        int u = ready.front(); ready.pop();
        order.push_back(u);
        for (int v : graph[u])
            if (--indegree[v] == 0) ready.push(v);
    }
    if (static_cast<int>(order.size()) != n) return {}; // cycle
    return order;
}
~~~

For edges 0->2, 1->2, 2->3, both [0, 1, 2, 3] and [1, 0, 2, 3] are valid. Complexity is O(V + E).

## All-pairs shortest paths with Floyd-Warshall

Floyd-Warshall computes the shortest distance between every pair of vertices. It progressively allows each vertex k as an intermediate point.

~~~cpp
#include <algorithm>
#include <vector>
using namespace std;
const long long INF = (1LL << 60);

void floydWarshall(vector<vector<long long>>& dist) {
    int n = static_cast<int>(dist.size());
    for (int k = 0; k < n; ++k)
        for (int i = 0; i < n; ++i)
            for (int j = 0; j < n; ++j)
                if (dist[i][k] != INF && dist[k][j] != INF)
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
}
~~~

Initialize dist[i][i] to 0, direct edges to their weights, and absent edges to INF. It supports negative edges but not a negative cycle on a reachable route. After the algorithm, dist[v][v] < 0 indicates a negative cycle. Time is O(V^3), space O(V^2).

## Disjoint-set union

Disjoint-set union (DSU), also called union-find, tracks a collection of non-overlapping groups. It supports finding a representative and merging groups. Path compression and union by size make operations nearly constant on average: O(alpha(n)) amortized, where alpha grows extremely slowly.

~~~cpp
#include <numeric>
#include <vector>
using namespace std;

class DSU {
    vector<int> parent, size;
public:
    explicit DSU(int n) : parent(n), size(n, 1) {
        iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    bool unite(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;
        if (size[a] < size[b]) swap(a, b);
        parent[b] = a;
        size[a] += size[b];
        return true;
    }
};
~~~

DSU is particularly useful in Kruskal's minimum spanning tree algorithm: accept an edge only if it joins two different components. It handles undirected connectivity but does not directly answer directed reachability.

## Strongly connected components

In a directed graph, a strongly connected component (SCC) is a maximal group where every vertex can reach every other vertex. Kosaraju's algorithm uses two DFS passes: record finishing order in the original graph, then explore the reversed graph in reverse finishing order.

~~~cpp
#include <algorithm>
#include <vector>
using namespace std;

void finishDfs(int u, const vector<vector<int>>& g,
               vector<char>& seen, vector<int>& order) {
    seen[u] = true;
    for (int v : g[u]) if (!seen[v]) finishDfs(v, g, seen, order);
    order.push_back(u);
}
void collectDfs(int u, const vector<vector<int>>& reverseGraph,
                vector<char>& seen, vector<int>& component) {
    seen[u] = true;
    component.push_back(u);
    for (int v : reverseGraph[u])
        if (!seen[v]) collectDfs(v, reverseGraph, seen, component);
}
vector<vector<int>> stronglyConnectedComponents(
    const vector<vector<int>>& g) {
    int n = static_cast<int>(g.size());
    vector<vector<int>> reverseGraph(n);
    for (int u = 0; u < n; ++u)
        for (int v : g[u]) reverseGraph[v].push_back(u);

    vector<char> seen(n, false);
    vector<int> order;
    for (int v = 0; v < n; ++v)
        if (!seen[v]) finishDfs(v, g, seen, order);

    fill(seen.begin(), seen.end(), false);
    vector<vector<int>> result;
    for (auto it = order.rbegin(); it != order.rend(); ++it) {
        if (!seen[*it]) {
            vector<int> component;
            collectDfs(*it, reverseGraph, seen, component);
            result.push_back(component);
        }
    }
    return result;
}
~~~

Kosaraju takes O(V + E) time and O(V + E) space. Recursive DFS may need an iterative version for extremely deep graphs.

## Bridges and articulation points: the idea

A bridge is an undirected edge whose removal increases the number of connected components. An articulation point is a vertex whose removal disconnects a component. DFS discovery times and low-link values identify whether a subtree has a back edge reaching above its parent. These are useful for network reliability and are commonly implemented with one DFS traversal in O(V + E).

## Exercises - solved

1. Can a graph with a directed cycle have a topological ordering?  
   **Answer:** No. The cycle would require each vertex to appear before the next and eventually before itself.

2. Which shortest-path tool is appropriate for distances between all pairs in a small weighted graph?  
   **Answer:** Floyd-Warshall, especially when O(V^3) time and O(V^2) memory are acceptable.

3. Why does Kruskal use DSU?  
   **Answer:** To test whether an edge joins separate components. If its endpoints already share a representative, adding it would create a cycle.

4. What makes two vertices members of the same SCC?  
   **Answer:** Each can reach the other by directed paths.

## Coding challenge - solved

**Task:** Given course prerequisite edges prerequisite -> course, return a valid order or an empty vector if a cycle prevents scheduling.

**Answer:** Build adjacency lists and use Kahn's indegree algorithm above. For prerequisites 0->2, 1->2, 2->3, one valid result is [0, 1, 2, 3]. If edges also include 3->1, the graph is cyclic and the result is empty.

## Choosing an algorithm

| Need | Method |
|---|---|
| Order dependency tasks | Topological sort |
| All-pairs shortest distances, moderate graph size | Floyd-Warshall |
| Merge connectivity groups | DSU |
| Partition directed graph into mutual-reachability groups | Strongly connected components |
| Identify fragile links or vertices | Bridges and articulation points |

## References

- [Princeton Algorithms: Graphs](https://algs4.cs.princeton.edu/41graph/)
