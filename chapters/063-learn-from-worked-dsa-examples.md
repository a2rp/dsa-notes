# Chapter 063 - Learn from Worked DSA Examples

## Core idea

A worked example should show the input, invariant, intermediate state, final output, and complexity. For search, write the interval after every comparison. For sorting, show one pass or merge. For graphs, state neighbor order and edge assumptions. Small traces expose errors that large random tests hide.

## Worked example

Array [2,7,4]: linear search for 4 examines indexes 0,1,2; insertion of 5 at index 1 shifts 7 and 4; a stack of 2,7,4 pops 4 first.

## Complexity

Expected O(n) time and O(n) extra space.

## Practice - solved

**Question:** Why document neighbor order in a traversal trace? Answer: different adjacency orders can produce different valid BFS/DFS visitation sequences.

**Answer:** Use the stated precondition and trace; the worked example gives one concrete check. Explain not only what the answer is, but why another tempting choice might fail.

## Coding challenge - solved

**Task:** Implement a stable unique pass that keeps the first occurrence of each value.

**C++17 solution:**

```cpp
#include <iostream>
#include <unordered_set>
#include <vector>
using namespace std;
vector<int> uniqueFirst(const vector<int>&a){unordered_set<int>s;vector<int>out;for(int x:a)if(s.insert(x).second)out.push_back(x);return out;}
int main(){for(int x:uniqueFirst({2,7,2,4,7}))cout<<x<<' ';}
```

**Checkpoint:** Modify one input, predict the output before running, and test empty or smallest valid input wherever the task permits it.

## References

- [Princeton Algorithms, 4th Edition](https://algs4.cs.princeton.edu/home/)
