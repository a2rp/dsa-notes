# Chapter 024 - Represent a Binary Tree

## Core idea

Each binary-tree node has a value, a left child, and a right child. A tree can be sparse or complete; shape affects memory and operation costs. Recursive code often mirrors the structure. For an unbalanced tree, recursion depth can reach n, so very deep inputs may need iterative traversal.

## Worked trace

Root 10 with left 6 and right 15 represents three nodes. A null child means that branch is absent.

## Complexity

O(n) time and O(h) stack space.

## Practice - solved

**Question:** What is the maximum number of children per node in a binary tree? Answer: two.

**Answer:** The rule and trace above show the result. State the shape or input assumptions when explaining tree complexity; height, not just node count, controls many operations.

## Coding challenge - solved

**Task:** Compute the sum of all nodes in a binary tree.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
struct N{int v;N*l,*r;};
int sum(const N*n){return n?n->v+sum(n->l)+sum(n->r):0;}
int main(){N a{10,nullptr,nullptr},b{6,nullptr,nullptr},c{15,nullptr,nullptr};a.l=&b;a.r=&c;cout<<sum(&a);}
```

**Check:** Trace a tiny tree by hand, then try empty, single-node, balanced, and skewed shapes. For pointer-based examples, keep node lifetimes valid.

## References

- [Princeton Algorithms: Binary Search Trees](https://algs4.cs.princeton.edu/32bst/)
