# Chapter 011 - Merge Sorted Halves with Merge Sort

## Core idea

Merge sort divides the range into halves, sorts each half, then merges them into order. Its split is balanced, so its Θ(n log n) time does not depend on input order. A temporary buffer costs O(n) space. The merge can be stable by taking from the left half when keys are equal.

## Worked trace

[8,3,6,2] splits into [8,3] and [6,2], sorts to [3,8] and [2,6], then merges to [2,3,6,8].

## Complexity

Θ(n log n) time and O(n) auxiliary space.

## Practice - solved

**Question:** Why is merge sort useful for linked lists and external sorting? Answer: merging is sequential and predictable, and it does not require random access.

## Coding challenge - solved

**Task:** Implement stable merge sort for a vector of integers.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
void mergeRange(vector<int>&a,vector<int>&tmp,int l,int m,int r){int i=l,j=m,k=l;while(i<m&&j<r)tmp[k++]=(a[i]<=a[j]?a[i++]:a[j++]);while(i<m)tmp[k++]=a[i++];while(j<r)tmp[k++]=a[j++];for(int x=l;x<r;++x)a[x]=tmp[x];}
void sortRange(vector<int>&a,vector<int>&t,int l,int r){if(r-l<2)return;int m=l+(r-l)/2;sortRange(a,t,l,m);sortRange(a,t,m,r);mergeRange(a,t,l,m,r);}
void mergeSort(vector<int>&a){vector<int>t(a.size());sortRange(a,t,0,(int)a.size());}
int main(){vector<int>a{8,3,6,2};mergeSort(a);for(int x:a)cout<<x<<' ';}
```

**How to check it:** Trace the supplied example, then test an empty sequence, a single item, duplicates, and values already in order. For algorithms with preconditions, validate or document those preconditions before calling the function.

## References

- [Princeton Algorithms: Mergesort](https://algs4.cs.princeton.edu/22mergesort/)
