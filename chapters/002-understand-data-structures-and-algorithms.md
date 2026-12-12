# Chapter 002 - Understand Data Structures and Algorithms

## Core idea

A data structure is a way to organize values; an algorithm is a sequence of clear steps that transforms input into output. They are chosen together: a set makes membership checks natural, while an array makes indexed access natural. An abstract data type describes allowed operations without committing to the internal representation. For example, a queue promises first-in, first-out behavior whether it is built from a ring buffer or linked nodes.

## Worked example

For checking whether a list contains a target, scan left to right and stop on a match. With 6 values the worst case examines all 6; the work grows linearly.

## Complexity checkpoint

O(n) worst-case time and O(1) extra space.

## Practice - solved

**Question:** When does an array suit a task better than a linked list? Answer: when frequent indexed reads and compact contiguous storage matter; arrays support O(1) indexing, while inserting in the middle may require shifting.

## Coding challenge - solved

**Task:** Implement membership search and report true when a target occurs.

**Solution (C++17):**

```cpp
#include <iostream>
#include <vector>
using namespace std;
bool contains(const vector<int>& a, int target) {
    for (int value : a) if (value == target) return true;
    return false;
}
int main() { cout << boolalpha << contains({4, 9, 2}, 9) << '\n'; }
```

**Why it works:** The implementation follows the stated operation directly, handles the example input, and keeps its state limited to the values described above. Test empty, one-element, duplicate, and already-ordered inputs where relevant.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
