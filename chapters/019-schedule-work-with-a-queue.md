# Chapter 019 - Schedule Work with a Queue

## Core idea

A queue serves items in arrival order (FIFO). Enqueue adds at the back; dequeue removes from the front. Use std::queue for ordinary FIFO work. A deque allows operations at both ends, while a circular buffer can provide fixed-capacity storage without shifting items.

## Worked example

enqueue A, B, C → dequeue gives A; queue now starts at B.

## Complexity

Enqueue and dequeue are O(1) for std::queue's usual underlying container; storing n waiting items is O(n).

## Practice - solved

**Question:** A customer joins after A and B. Who is served first? Answer: A.

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** Simulate a queue and safely drain it.

**C++17 solution:**

```cpp
#include <iostream>
#include <queue>
using namespace std;
int main(){queue<string> q;q.push("A");q.push("B");q.push("C");while(!q.empty()){cout<<q.front()<<' ';q.pop();}}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [Princeton Algorithms: Stacks and Queues](https://algs4.cs.princeton.edu/13stacks/)
