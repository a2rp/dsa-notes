# Chapter 065 - Check Understanding with a Solved DSA Quiz

## Core idea

Answer these review questions before moving on. The answers are included so the chapter functions as both a quiz and a correction guide.

## Worked example

1) Array index read? O(1). 2) Unsorted search? Linear. 3) Sorted search? Binary. 4) FIFO structure? Queue. 5) LIFO? Stack. 6) BST sorted traversal? Inorder. 7) Negative-edge shortest path? Bellman–Ford. 8) MST algorithm using edge sorting? Kruskal. 9) Hash lookup expected? O(1). 10) Merge sort extra array memory? O(n).

## Complexity

O(q) time and O(q) storage for q answers; the score alone can use O(1) extra space.

## Practice - solved

**Question:** What is the key condition for Dijkstra? Answer: edge weights must be nonnegative.

**Answer:** Use the stated precondition and trace; the worked example gives one concrete check. Explain not only what the answer is, but why another tempting choice might fail.

## Coding challenge - solved

**Task:** Write a small quiz checker for a chosen answer key.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
int main(){vector<char>key{'B','A','C','D'},answer{'B','A','B','D'};int score=0;for(size_t i=0;i<key.size();++i)score+=key[i]==answer[i];cout<<score<<"/"<<key.size();}
```

**Checkpoint:** Modify one input, predict the output before running, and test empty or smallest valid input wherever the task permits it.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
