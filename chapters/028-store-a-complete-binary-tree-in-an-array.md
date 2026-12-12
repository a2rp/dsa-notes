# Chapter 028 - Store a Complete Binary Tree in an Array

## Core idea

For a complete binary tree stored in a zero-based array, node i has left child 2i+1 and right child 2i+2; a child j has parent (j−1)/2. This representation avoids pointers and is space-efficient for complete shapes, especially heaps. Sparse trees waste many unused array slots.

## Worked trace

Array [A,B,C,D,E] has A at 0, children B/C at 1/2; B's children D/E are at 3/4.

## Complexity

Index calculations take O(1) time and space.

## Practice - solved

**Question:** What is the right-child index of node 4? Answer: 2·4+2=10.

**Answer:** The rule and trace above show the result. State the shape or input assumptions when explaining tree complexity; height, not just node count, controls many operations.

## Coding challenge - solved

**Task:** Return the parent index, or -1 for the root.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
int parentIndex(int i){return i<=0?-1:(i-1)/2;}
int main(){for(int i=0;i<5;++i)cout<<i<<" -> "<<parentIndex(i)<<'\\n';}
```

**Check:** Trace a tiny tree by hand, then try empty, single-node, balanced, and skewed shapes. For pointer-based examples, keep node lifetimes valid.

## References

- [Princeton Algorithms: Binary Heaps](https://algs4.cs.princeton.edu/24pq/)
