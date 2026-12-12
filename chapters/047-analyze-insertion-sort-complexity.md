# Chapter 047 - Analyze Insertion Sort Complexity

## Core idea

Insertion sort shifts a sorted prefix to make a place for the next key. Already sorted data needs one comparison per item, so best time is Θ(n); reverse order needs Θ(n²) shifts. It is stable and in-place, and often performs well on small or nearly sorted ranges.

## Worked example

For [1,2,3,4], 3 keys are inserted with no shifts. For [4,3,2,1], shifts total 1+2+3=6.

## Complexity summary

Best Θ(n), average/worst Θ(n²); O(1) extra space.

## Practice - solved

**Question:** Why is insertion sort useful inside hybrid sorting algorithms? Answer: its low overhead is efficient on small, nearly sorted partitions.

**Answer:** For [1,2,3,4], 3 keys are inserted with no shifts. For [4,3,2,1], shifts total 1+2+3=6.

## Coding challenge - solved

**Task:** Count shifts needed by insertion sort.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
long long shifts(vector<int>a){long long s=0;for(size_t i=1;i<a.size();++i){int key=a[i];size_t j=i;while(j>0&&a[j-1]>key){a[j]=a[j-1];--j;++s;}a[j]=key;}return s;}
int main(){cout<<shifts({4,3,2,1});}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [Princeton Algorithms: Elementary Sorts](https://algs4.cs.princeton.edu/21elementary/)
