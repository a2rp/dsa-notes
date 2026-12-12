# Chapter 006 - Place Minimums with Selection Sort

## Core idea

Selection sort keeps a sorted prefix. At position i, scan the unsorted suffix for its minimum, then swap that value into i. It performs the same number of comparisons regardless of input order, but only up to n swaps. It is usually not stable because swapping can move equal keys past one another.

## Worked trace

[29, 10, 14, 37, 13] → pick 10 → [10,29,14,37,13] → pick 13 → [10,13,14,37,29] → finish [10,13,14,29,37].

## Complexity

Θ(n²) comparisons, O(n) swaps, O(1) extra space.

## Practice - solved

**Question:** Does an already-sorted input make selection sort O(n)? Answer: no; it still scans each remaining suffix, so comparisons remain Θ(n²).

## Coding challenge - solved

**Task:** Sort an integer vector ascending by selecting the smallest remaining item.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
void selectionSort(vector<int>& a) {
    for (size_t i=0; i<a.size(); ++i) {
        size_t best=i;
        for (size_t j=i+1; j<a.size(); ++j) if (a[j]<a[best]) best=j;
        swap(a[i],a[best]);
    }
}
int main(){vector<int>a{29,10,14,37,13};selectionSort(a);for(int x:a)cout<<x<<' ';}
```

**How to check it:** Trace the supplied example, then test an empty sequence, a single item, duplicates, and values already in order. For algorithms with preconditions, validate or document those preconditions before calling the function.

## References

- [Princeton Algorithms: Elementary Sorts](https://algs4.cs.princeton.edu/21elementary/)
