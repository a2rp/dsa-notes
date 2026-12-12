# Chapter 005 - Sort Values with Bubble Sort

## Core idea

Bubble sort repeatedly compares adjacent values and swaps an out-of-order pair. After each full pass, the largest remaining value has moved to the end. A swapped flag allows an already sorted input to stop early. It is stable when equal values are not swapped, but its quadratic average and worst case make it useful mainly for learning or tiny inputs.

## Worked example

[5, 1, 4, 2]: pass one gives [1,4,2,5]; pass two gives [1,2,4,5]; pass three detects no swaps and ends.

## Complexity checkpoint

O(n²) average/worst time, O(n) best time with early exit, O(1) extra space.

## Practice - solved

**Question:** How many comparisons does an unoptimized bubble sort make for n values? Answer: (n-1)+(n-2)+...+1 = n(n-1)/2, which is O(n²).

## Coding challenge - solved

**Task:** Implement ascending bubble sort with early exit.

**Solution (C++17):**

```cpp
#include <iostream>
#include <vector>
using namespace std;
void bubbleSort(vector<int>& a) {
    for (size_t end = a.size(); end > 1; --end) {
        bool changed = false;
        for (size_t i = 1; i < end; ++i) if (a[i-1] > a[i]) { swap(a[i-1], a[i]); changed = true; }
        if (!changed) break;
    }
}
int main() { vector<int> a{5,1,4,2}; bubbleSort(a); for(int x:a) cout<<x<<' '; }
```

**Why it works:** The implementation follows the stated operation directly, handles the example input, and keeps its state limited to the values described above. Test empty, one-element, duplicate, and already-ordered inputs where relevant.

## References

- [Princeton Algorithms: Elementary Sorts](https://algs4.cs.princeton.edu/21elementary/)
