# Chapter 057 - Explore the Traveling Salesperson Problem

## Core idea

The traveling salesperson problem asks for a minimum-cost tour that visits every city once and returns to the start. Exact brute force tries permutations and becomes factorial, so it is practical only for tiny n. Dynamic programming with subsets improves this to O(n²2ⁿ), still exponential. Approximation and heuristics help for larger instances.

## Worked example

For a symmetric triangle with edge costs AB=2, BC=3, CA=4, the only tour cost is 9 (reverse order ties).

## Complexity

O((n−1)!·n) time and O(n) extra space; use only for small n.

## Practice - solved

**Question:** Why is brute force unsuitable for 20+ cities? Answer: the number of tours grows on the order of (n−1)!/2 for symmetric distances.

**Answer:** The answer follows from the state or invariant described above. Test the boundary values and make the assumptions explicit before generalizing the result.

## Coding challenge - solved

**Task:** Compute the shortest tour by permutation for a tiny distance matrix.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>
using namespace std;
int tsp(const vector<vector<int>>&d){int n=d.size();vector<int>p;for(int i=1;i<n;++i)p.push_back(i);int best=INT_MAX;do{int cost=0,prev=0;for(int v:p){cost+=d[prev][v];prev=v;}cost+=d[prev][0];best=min(best,cost);}while(next_permutation(p.begin(),p.end()));return best;}
int main(){vector<vector<int>>d{{0,2,4},{2,0,3},{4,3,0}};cout<<tsp(d);}
```

**Check:** Run the supplied example and compare it with a hand calculation. Then test the smallest legal input and a case where the optimal/expected answer is not the greedy-looking first choice.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/)
