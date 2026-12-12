# Chapter 053 - Analyze Binary Search Complexity

## Core idea

Binary search halves a sorted search interval on each comparison. Its worst-case comparisons are O(log n); iterative form uses O(1) auxiliary space, recursive form O(log n) call stack. Sorting cost must be included if the data is not already sorted or reused.

## Worked example

A million sorted items need at most about 20 halvings because 2²⁰ is over one million.

## Complexity summary

O(log n) time; O(1) auxiliary space iteratively.

## Practice - solved

**Question:** If sorting costs O(n log n) but a single lookup is needed, is sorting always worthwhile? Answer: no; compare sort-plus-query cost with one O(n) scan.

**Answer:** A million sorted items need at most about 20 halvings because 2²⁰ is over one million.

## Coding challenge - solved

**Task:** Estimate binary-search rounds for 1,024 items. Answer: at most about 10 halvings (log₂1024=10).

**C++17 solution:**

```cpp
#include <iostream>
#include <cmath>
using namespace std;
int rounds(int n){int r=0;while(n>0){++r;n/=2;}return r;}
int main(){cout<<rounds(1024);}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [NIST: Binary search](https://www.nist.gov/dads/HTML/binarySearch.html)
