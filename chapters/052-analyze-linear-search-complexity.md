# Chapter 052 - Analyze Linear Search Complexity

## Core idea

Linear search compares a target with values one at a time. Best case is O(1) when the first item matches; worst case is O(n) when absent or last. It needs no sorted order and uses O(1) extra space.

## Worked example

In [8,4,9,2], target 9 needs 3 comparisons; target 7 needs 4.

## Complexity summary

Best O(1), worst O(n) time; O(1) extra space.

## Practice - solved

**Question:** When can linear search be preferable to binary search? Answer: on unsorted data, tiny data, or data that changes often enough that sorting would not pay off.

**Answer:** In [8,4,9,2], target 9 needs 3 comparisons; target 7 needs 4.

## Coding challenge - solved

**Task:** Return the comparison count for a target at index i. Answer: i+1, if found by first-occurrence scan.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
int comparisons(const vector<int>&a,int x){int c=0;for(int v:a){++c;if(v==x)break;}return c;}
int main(){cout<<comparisons({8,4,9,2},9);}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [NIST: Sequential search](https://www.nist.gov/dads/HTML/sequentialSearch.html)
