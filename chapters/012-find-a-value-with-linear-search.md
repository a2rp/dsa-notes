# Chapter 012 - Find a Value with Linear Search

## Core idea

Linear search checks values in sequence and works on sorted or unsorted data. It can stop at the first match. Return an index or a clear not-found value such as -1. If duplicates exist, state whether the first, last, or any occurrence is required.

## Worked trace

Search 9 in [4,9,1,9]: compare 4, then 9; first match is index 1.

## Complexity

Best O(1), worst O(n) time, O(1) extra space.

## Practice - solved

**Question:** What is the worst-case number of comparisons in n items? Answer: n, so worst-case time is O(n).

## Coding challenge - solved

**Task:** Return the first index of a target, or -1 if absent.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
int linearSearch(const vector<int>&a,int target){for(size_t i=0;i<a.size();++i)if(a[i]==target)return (int)i;return -1;}
int main(){cout<<linearSearch({4,9,1,9},9)<<' '<<linearSearch({4,9,1},7);}
```

**How to check it:** Trace the supplied example, then test an empty sequence, a single item, duplicates, and values already in order. For algorithms with preconditions, validate or document those preconditions before calling the function.

## References

- [NIST: Sequential search](https://www.nist.gov/dads/HTML/sequentialSearch.html)
