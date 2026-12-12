# Chapter 003 - Build a Simple Algorithm Step by Step

## Core idea

Turn a plain-language goal into input, output, assumptions, and steps before writing code. Keep a loop invariant: a statement that remains true after each iteration. Use small hand traces to find off-by-one and initialization errors.

## Worked example

To sum [3, 5, 2], start total=0; after each value totals are 3, 8, 10. The invariant is that total equals the sum of all values already visited.

## Complexity checkpoint

O(n) time and O(1) extra space.

## Practice - solved

**Question:** How many additions are performed for n values? Answer: n additions, so the loop is O(n); total uses constant extra memory, O(1).

## Coding challenge - solved

**Task:** Compute the sum of an integer vector, returning zero for an empty vector.

**Solution (C++17):**

```cpp
#include <iostream>
#include <vector>
using namespace std;
long long sum(const vector<int>& values) {
    long long total = 0;
    for (int value : values) total += value;
    return total;
}
int main() { cout << sum({3, 5, 2}) << '\n'; }
```

**Why it works:** The implementation follows the stated operation directly, handles the example input, and keeps its state limited to the values described above. Test empty, one-element, duplicate, and already-ordered inputs where relevant.

## References

- [Princeton Algorithms: Fundamentals](https://algs4.cs.princeton.edu/11model/)
