# Chapter 048 - Analyze Quick Sort Complexity

## Core idea

Quicksort partitions around pivots. Balanced partitions give Θ(n log n) work; repeated 0-versus-(n−1) splits give Θ(n²). In-place partitioning uses little temporary array space, but recursion consumes stack space. Randomized pivot selection reduces the chance of consistently bad splits; library implementations may use introspection.

## Worked example

A balanced split of 16 values has about 4 levels; a chain split has about 16 levels.

## Complexity summary

Average O(n log n), worst O(n²); average stack O(log n), worst O(n).

## Practice - solved

**Question:** What controls quicksort's recursion depth? Answer: how balanced the pivot partitions are.

**Answer:** A balanced split of 16 values has about 4 levels; a chain split has about 16 levels.

## Coding challenge - solved

**Task:** Show the recursive partition structure for balanced input sizes.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
long long levelsWork(int n){if(n<=1)return 0;int left=n/2,right=n-1-left;return n+levelsWork(left)+levelsWork(right);}
int main(){cout<<levelsWork(8);}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [Princeton Algorithms: Quicksort](https://algs4.cs.princeton.edu/23quicksort/)
