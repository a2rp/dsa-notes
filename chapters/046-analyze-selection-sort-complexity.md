# Chapter 046 - Analyze Selection Sort Complexity

## Core idea

Selection sort scans the unsorted suffix for the minimum on every pass. It makes Θ(n²) comparisons even when input is sorted, but at most n−1 swaps. It is in-place. The usual swap-based version is not stable.

## Worked example

For n=5 it compares 4+3+2+1=10 pairs of positions, independent of value order.

## Complexity summary

Θ(n²) time in best/average/worst cases; O(1) extra space.

## Practice - solved

**Question:** Which simple sort can minimize writes among these comparison sorts? Answer: selection sort, since it makes O(n) swaps.

**Answer:** For n=5 it compares 4+3+2+1=10 pairs of positions, independent of value order.

## Coding challenge - solved

**Task:** Calculate the number of comparison passes for n items.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
long long selectionComparisons(long long n){return n<2?0:n*(n-1)/2;}
int main(){cout<<selectionComparisons(5);}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [Princeton Algorithms: Elementary Sorts](https://algs4.cs.princeton.edu/21elementary/)
