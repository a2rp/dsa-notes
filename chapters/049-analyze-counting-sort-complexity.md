# Chapter 049 - Analyze Counting Sort Complexity

## Core idea

Counting sort depends on both item count n and key range k. It counts each key, then reconstructs output, taking O(n+k) time. Stable versions use cumulative counts and an output buffer, costing O(n+k) space; a simple in-place reconstruction may not preserve stability.

## Worked example

With n=6 values in range 0..9, count storage has k=10 cells; work is proportional to roughly 16, not all value pairs.

## Complexity summary

O(n+k) time and O(k) space in this reconstruction version.

## Practice - solved

**Question:** Why is O(n+k) not always better than O(n log n)? Answer: k can be much larger than n.

**Answer:** With n=6 values in range 0..9, count storage has k=10 cells; work is proportional to roughly 16, not all value pairs.

## Coding challenge - solved

**Task:** Estimate work when n=100 and k=1,000,000. Answer: range initialization dominates; O(n+k) is about a million-scale operation count.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
void countSort(vector<int>&a,int k){vector<int>c(k);for(int x:a)++c[x];int i=0;for(int v=0;v<k;++v)while(c[v]--)a[i++]=v;}
int main(){vector<int>a{4,2,2,1};countSort(a,5);for(int x:a)cout<<x<<' ';}
```

**Takeaway:** Report assumptions, input size parameters (such as n, k, or d), time, and auxiliary space. An asymptotic class is a growth description, not a promise of exact runtime.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
