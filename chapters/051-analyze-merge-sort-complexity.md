# Chapter 051 - Analyze Merge Sort Complexity

## Core idea

Merge sort always divides into balanced halves and merges all n items at each recursion level. There are O(log n) levels, so time is Θ(n log n) in best, average, and worst cases. Array merge sort uses O(n) temporary space; the standard merge is stable when equal keys are taken from the left first.

## Worked example

For n=8, merge levels combine 1-item runs into 2, 4, then 8 items: 3 levels, each processing 8 values.

## Complexity summary

Θ(n log n) time in all cases; O(n) auxiliary array space and O(log n) call stack.

## Practice - solved

**Question:** What is a common trade-off versus quicksort? Answer: predictable Θ(n log n) time and stability in exchange for O(n) extra array memory.

**Answer:** For n=8, merge levels combine 1-item runs into 2, 4, then 8 items: 3 levels, each processing 8 values.

## Coding challenge - solved

**Task:** Count merge levels for n=16. Answer: log₂16=4 levels.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
int levels(int n){int h=0;for(int width=1;width<n;width*=2)++h;return h;}
int main(){cout<<levels(16);}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [Princeton Algorithms: Mergesort](https://algs4.cs.princeton.edu/22mergesort/)
