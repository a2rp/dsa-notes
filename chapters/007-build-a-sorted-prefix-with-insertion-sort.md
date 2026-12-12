# Chapter 007 - Build a Sorted Prefix with Insertion Sort

## Core idea

Insertion sort grows a sorted prefix one item at a time. Save the next key, shift larger prefix values right, and put the key in the gap. It is stable when the shift condition is strictly greater-than. It is a good choice for tiny or nearly sorted inputs.

## Worked trace

[7, 4, 5, 2]: insert 4 → [4,7,5,2]; insert 5 → [4,5,7,2]; insert 2 → [2,4,5,7].

## Complexity

Best O(n); average/worst Θ(n²); O(1) extra space.

## Practice - solved

**Question:** How many shifts can reverse-sorted input require? About n(n−1)/2, so the worst case is Θ(n²).

## Coding challenge - solved

**Task:** Implement insertion sort and preserve the order of equal values.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
void insertionSort(vector<int>& a) {
    for (size_t i=1; i<a.size(); ++i) {
        int key=a[i]; size_t j=i;
        while (j>0 && a[j-1]>key) { a[j]=a[j-1]; --j; }
        a[j]=key;
    }
}
int main(){vector<int>a{7,4,5,2};insertionSort(a);for(int x:a)cout<<x<<' ';}
```

**How to check it:** Trace the supplied example, then test an empty sequence, a single item, duplicates, and values already in order. For algorithms with preconditions, validate or document those preconditions before calling the function.

## References

- [Princeton Algorithms: Elementary Sorts](https://algs4.cs.princeton.edu/21elementary/)
