# Chapter 067 - Plan a Practical DSA Study Schedule

## Core idea

Study in short, repeated sessions. For each topic: read the idea, hand-trace two inputs, implement from memory, test edge cases, and explain complexity aloud. Revisit difficult ideas after one day and one week. Keep a mistake log: record the bug, why it happened, and the test that would catch it.

## Worked example

A six-week path: Week 1 foundations/arrays/basic sorts; Week 2 search and linked structures; Week 3 stacks, queues, hashing, trees; Week 4 graphs and traversal; Week 5 shortest paths/MST/complexity; Week 6 DP, greedy, revision projects.

## Complexity

Tracking a fixed study list takes O(n) space; the goal is consistent practice, not a speed contest.

## Practice - solved

**Question:** What is more useful than copying a finished implementation? Answer: rebuilding it from a blank file, tracing it, and testing cases that could break its assumptions.

**Answer:** Use the stated precondition and trace; the worked example gives one concrete check. Explain not only what the answer is, but why another tempting choice might fail.

## Coding challenge - solved

**Task:** Implement a small personal progress record that counts completed topics.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;
int main(){vector<string>done{"arrays","binary search","BFS"};vector<string>next{"linked lists","trees","dynamic programming"};cout<<"Completed "<<done.size()<<" topics; next: "<<next.front()<<'\\n';}
```

**Checkpoint:** Modify one input, predict the output before running, and test empty or smallest valid input wherever the task permits it.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/)
