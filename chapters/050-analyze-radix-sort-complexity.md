# Chapter 050 - Analyze Radix Sort Complexity

## Core idea

Radix sort performs d stable passes over n keys. With base b and counting-based digit passes, time is O(d(n+b)); extra space is O(n+b). It can beat comparison sorting for fixed-width keys, but choosing a base trades pass count against bucket work and memory.

## Worked example

For 32-bit integers processed 8 bits per pass, there are 4 digit passes; each pass processes the full input and 256 buckets.

## Complexity summary

O(d(n+b)) time and O(n+b) auxiliary space.

## Practice - solved

**Question:** Is radix sort a comparison sort? Answer: no; it processes digit groups, so the comparison-sort lower bound does not apply.

**Answer:** For 32-bit integers processed 8 bits per pass, there are 4 digit passes; each pass processes the full input and 256 buckets.

## Coding challenge - solved

**Task:** Estimate passes for 6 decimal digits using one decimal digit per pass. Answer: d=6.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
int passes(unsigned long long maxValue,unsigned base){int d=0;do{++d;maxValue/=base;}while(maxValue);return d;}
int main(){cout<<passes(999999,10);}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
