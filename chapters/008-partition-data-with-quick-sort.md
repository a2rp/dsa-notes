# Chapter 008 - Partition Data with Quick Sort

## Core idea

Quicksort partitions values around a pivot, then recursively sorts the two partitions. Partitioning is in-place; pivot choices matter. A poor pivot on sorted data can create highly unbalanced partitions, so randomized pivots or introspective library sorts avoid relying on this simple version for every input.

## Worked trace

For [8, 3, 5, 1, 7] with last value 7 as pivot, partition places values ≤7 before 7, then recursively sorts both sides.

## Complexity

Average O(n log n), worst O(n²); recursion uses average O(log n), worst O(n) stack.

## Practice - solved

**Question:** Why can quicksort become quadratic? Answer: when each pivot leaves one partition empty and the other with n−1 values, the work is n+(n−1)+... .

## Coding challenge - solved

**Task:** Write a small Lomuto-partition quicksort for educational integer examples.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
int part(vector<int>& a,int lo,int hi){int p=a[hi],i=lo;for(int j=lo;j<hi;++j)if(a[j]<=p)swap(a[i++],a[j]);swap(a[i],a[hi]);return i;}
void quickSort(vector<int>&a,int lo,int hi){if(lo>=hi)return;int p=part(a,lo,hi);quickSort(a,lo,p-1);quickSort(a,p+1,hi);}
int main(){vector<int>a{8,3,5,1,7};quickSort(a,0,(int)a.size()-1);for(int x:a)cout<<x<<' ';}
```

**How to check it:** Trace the supplied example, then test an empty sequence, a single item, duplicates, and values already in order. For algorithms with preconditions, validate or document those preconditions before calling the function.

## References

- [Princeton Algorithms: Quicksort](https://algs4.cs.princeton.edu/23quicksort/)
