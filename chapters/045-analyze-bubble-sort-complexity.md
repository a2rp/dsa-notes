# Chapter 045 - Analyze Bubble Sort Complexity

## Core idea

Bubble sort performs shrinking adjacent-comparison passes. Its worst and average comparisons are Θ(n²); with a swapped flag, already sorted input takes Θ(n). It is in-place with O(1) auxiliary space and stable if equal values are not exchanged.

## Worked example

For n=5, unoptimized comparisons are 4+3+2+1=10. Reversing the input triggers many swaps; sorted input with early exit needs one pass.

## Complexity summary

Worst/average Θ(n²); best Θ(n) with early exit; extra space O(1).

## Practice - solved

**Question:** What is the optimized best case? Answer: O(n), one pass checks that no swap is needed.

**Answer:** For n=5, unoptimized comparisons are 4+3+2+1=10. Reversing the input triggers many swaps; sorted input with early exit needs one pass.

## Coding challenge - solved

**Task:** Count bubble-sort comparisons.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
long long comparisons(const vector<int>&a){long long c=0;for(size_t end=a.size();end>1;--end)for(size_t i=1;i<end;++i)++c;return c;}
int main(){cout<<comparisons({5,4,3,2,1});}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [Princeton Algorithms: Elementary Sorts](https://algs4.cs.princeton.edu/21elementary/)
