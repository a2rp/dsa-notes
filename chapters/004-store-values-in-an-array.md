# Chapter 004 - Store Values in an Array

## Core idea

An array stores same-type elements in indexed positions. In C++, std::vector is a resizable array: indexes start at 0, random access is O(1), and appending is amortized O(1). Inserting or removing near the front shifts later values, taking O(n). Check bounds before indexing; vector::at throws when an index is invalid.

## Worked example

For [14, 8, 21, 5], indexes are 0..3. Inserting 10 at index 1 shifts 8, 21, and 5 right, making [14, 10, 8, 21, 5].

## Complexity checkpoint

O(n) time and O(n) output space.

## Practice - solved

**Question:** What is the last valid index of a vector of size 7? Answer: 6, because indexes run from 0 through size-1.

## Coding challenge - solved

**Task:** Return a reversed copy without modifying the input.

**Solution (C++17):**

```cpp
#include <iostream>
#include <vector>
using namespace std;
vector<int> reversed(vector<int> a) {
    size_t left = 0, right = a.size();
    while (left < right) { --right; if (left >= right) break; swap(a[left++], a[right]); }
    return a;
}
int main() { for (int x : reversed({1, 2, 3, 4})) cout << x << ' '; }
```

**Why it works:** The implementation follows the stated operation directly, handles the example input, and keeps its state limited to the values described above. Test empty, one-element, duplicate, and already-ordered inputs where relevant.

## References

- [NIST: Array data structure](https://www.nist.gov/dads/HTML/array.html)
