# Chapter 001 - Follow the DSA Learning Roadmap

## Why this topic matters

Data structures and algorithms (DSA) help you choose how to store information and how to process it. A contact list, a browser's back button, a map route, and a search box all rely on these choices. Learning DSA is not memorizing code: it is learning to model a problem, pick a useful representation, and explain the cost of a solution.

## A beginner's path

1. Learn to describe input, output, and constraints before coding.
2. Trace simple loops and arrays by hand.
3. Compare linear and binary search; learn why binary search needs sorted data.
4. Compare basic sorting methods before studying faster divide-and-conquer methods.
5. Learn linked lists, stacks, queues, sets, and maps by relating each to its operations.
6. Study trees and graphs as connected structures.
7. Analyze time and memory, then practice greedy and dynamic-programming problems.

## Example: describe a problem before solving it

Problem: find the largest score in `[12, 4, 19, 7]`.

- Input: a non-empty sequence of integers.
- Output: one integer, the maximum.
- Invariant: after examining the first `i` values, `best` is the largest among those values.
- Work: each value is visited once, so time is `O(n)` and extra space is `O(1)`.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int maximum(const vector<int>& values) {
    int best = values.at(0); // the stated precondition is non-empty input
    for (int value : values) {
        if (value > best) best = value;
    }
    return best;
}

int main() {
    cout << maximum({12, 4, 19, 7}) << '\n'; // 19
}
```

## Example: select a structure from required operations

If a task repeatedly asks “is this ID present?” and order does not matter, a hash set is a natural candidate. If the task needs the smallest ID first, an ordered set or a min-heap better expresses that need. Start from required operations rather than picking a structure by habit.

## Practice questions - solved

1. **What are the two parts of DSA?** A data structure organizes data; an algorithm is a finite procedure that transforms input into the desired output.
2. **Why write constraints down?** They reveal edge cases and input sizes, which affect both correctness and which complexity is practical.
3. **A program uses one loop over `n` values and a few variables. What are its extra time and space costs?** Usually `O(n)` time and `O(1)` auxiliary space.

## Coding challenge - solved: score summary

Return both the smallest and largest value. Empty input is rejected explicitly.

```cpp
#include <stdexcept>
#include <utility>
#include <vector>
using namespace std;

pair<int, int> minMax(const vector<int>& values) {
    if (values.empty()) throw invalid_argument("values must not be empty");
    int low = values[0], high = values[0];
    for (int value : values) {
        if (value < low) low = value;
        if (value > high) high = value;
    }
    return {low, high};
}
```

For `{8, -2, 11, 5}`, the result is `{-2, 11}`. The scan takes `O(n)` time and `O(1)` extra space.

## Checkpoint

Before moving on, explain a problem's input, output, assumptions, edge cases, and expected time and space costs in your own words.

## References

- [Princeton Algorithms, 4th Edition](https://algs4.cs.princeton.edu/home/)
