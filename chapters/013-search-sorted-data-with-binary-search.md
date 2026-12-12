# Chapter 013 - Search Sorted Data with Binary Search

## Core idea

Binary search repeatedly halves a sorted search interval. Maintain a precise invariant: if the target exists, it remains inside [low, high]. Sorting is a precondition; duplicates require a defined choice of occurrence. Use low+(high-low)/2 to avoid midpoint overflow.

## Worked trace

Search 7 in [1,3,5,7,9,11]: middle index 2 has 5, discard left half; next middle has 9, discard right; then find 7.

## Complexity

O(log n) time and O(1) extra space.

## Practice - solved

**Question:** How many elements remain after k halvings? About n/2^k; after O(log n) steps the interval is empty or one item.

## Coding challenge - solved

**Task:** Return any matching index in a sorted vector, or -1.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
int binarySearch(const vector<int>&a,int target){int lo=0,hi=(int)a.size()-1;while(lo<=hi){int mid=lo+(hi-lo)/2;if(a[mid]==target)return mid;if(a[mid]<target)lo=mid+1;else hi=mid-1;}return -1;}
int main(){cout<<binarySearch({1,3,5,7,9,11},7)<<' '<<binarySearch({1,3,5},4);}
```

**How to check it:** Trace the supplied example, then test an empty sequence, a single item, duplicates, and values already in order. For algorithms with preconditions, validate or document those preconditions before calling the function.

## References

- [NIST: Binary search](https://www.nist.gov/dads/HTML/binarySearch.html)
