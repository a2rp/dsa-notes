# Chapter 064 - Practice DSA with Solved Exercises

## Core idea

Use these exercises to connect concepts. Every answer states the relevant precondition, not just a data-structure name. Trace manually before running code and compare the expected output.

## Worked example

1) Find min in [5,-1,8]: -1 by a single scan. 2) Search sorted [1,4,9] for 7: absent, binary search returns -1. 3) Stack after push 2, push 6, pop: top is 2. 4) A tree with 9 vertices has 8 edges if it is a tree. 5) A 5-node connected unweighted graph shortest path: BFS.

## Complexity

Expected O(n) time and O(n) extra space; test duplicates such as target 6 with [3,3].

## Practice - solved

**Question:** How should a learner check an algorithm answer? Answer: use a tiny trace, include boundary/duplicate cases, and verify the stated complexity.

**Answer:** Use the stated precondition and trace; the worked example gives one concrete check. Explain not only what the answer is, but why another tempting choice might fail.

## Coding challenge - solved

**Task:** Solve the two-sum existence problem with a hash set.

**C++17 solution:**

```cpp
#include <iostream>
#include <unordered_set>
#include <vector>
using namespace std;
bool twoSum(const vector<int>&a,int target){unordered_set<int>seen;for(int x:a){if(seen.count(target-x))return true;seen.insert(x);}return false;}
int main(){cout<<boolalpha<<twoSum({3,8,1,6},9)<<' '<<twoSum({3,8},20);}
```

**Checkpoint:** Modify one input, predict the output before running, and test empty or smallest valid input wherever the task permits it.

## References

- [Princeton Algorithms, 4th Edition](https://algs4.cs.princeton.edu/home/)
