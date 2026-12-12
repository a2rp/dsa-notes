# Chapter 044 - Measure Growth with Time Complexity

## Core idea

Big-O describes an asymptotic upper-growth class, not an exact stopwatch time. O(1) stays bounded; O(log n) halves a search space; O(n) visits each item; O(n log n) often comes from divide-and-conquer; O(n²) often comes from all pairs. Also track auxiliary space separately from input/output storage. Ignore constants and lower-order terms when comparing growth.

## Worked example

For n=1,000, n steps are about 1,000; n² steps are about 1,000,000. A log₂ n search needs about 10 halvings.

## Complexity summary

The scan is O(n) time and O(1) auxiliary space.

## Practice - solved

**Question:** Which grows slower for large n: n log n or n²? Answer: n log n.

**Answer:** For n=1,000, n steps are about 1,000; n² steps are about 1,000,000. A log₂ n search needs about 10 halvings.

## Coding challenge - solved

**Task:** Implement a linear scan and state its time and auxiliary space.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
bool has(const vector<int>&a,int x){for(int v:a)if(v==x)return true;return false;}
int main(){cout<<boolalpha<<has({1,4,8},4);}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [Princeton Algorithms: Analysis of Algorithms](https://algs4.cs.princeton.edu/14analysis/)
