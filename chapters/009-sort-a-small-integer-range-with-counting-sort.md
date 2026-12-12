# Chapter 009 - Sort a Small Integer Range with Counting Sort

## Core idea

Counting sort counts occurrences instead of comparing every pair. It works well when values are integers within a reasonably small known range. This version supports nonnegative values; the count array uses maxValue+1 cells, so a huge maximum can make it wasteful. For negative values, offset each value by the minimum.

## Worked trace

Input [4,2,2,1] gives counts [0,1,2,0,1], reconstructed as [1,2,2,4].

## Complexity

O(n + k) time and O(k) extra space, where k is the key range.

## Practice - solved

**Question:** When is counting sort a poor choice? Answer: when the key range is enormous compared with the number of items, because count-array space is O(range).

## Coding challenge - solved

**Task:** Sort nonnegative integers by frequency and reject negative input.

**C++17 solution:**

```cpp
#include <iostream>
#include <stdexcept>
#include <vector>
using namespace std;
void countingSort(vector<int>& a){if(a.empty())return;int mx=0;for(int x:a){if(x<0)throw invalid_argument("nonnegative values required");if(x>mx)mx=x;}vector<size_t> count((size_t)mx+1);for(int x:a)++count[x];size_t k=0;for(size_t v=0;v<count.size();++v)while(count[v]--)a[k++]=(int)v;}
int main(){vector<int>a{4,2,2,1};countingSort(a);for(int x:a)cout<<x<<' ';}
```

**How to check it:** Trace the supplied example, then test an empty sequence, a single item, duplicates, and values already in order. For algorithms with preconditions, validate or document those preconditions before calling the function.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
