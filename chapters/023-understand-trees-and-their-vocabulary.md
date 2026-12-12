# Chapter 023 - Understand Trees and Their Vocabulary

## Core idea

A tree is a connected, acyclic hierarchy. The top node is the root; children descend from parents; nodes without children are leaves. Depth counts edges from root to a node; height is the longest downward path. A binary tree allows at most two children per node. Trees model folders, syntax, and hierarchical categories.

## Worked trace

In A→{B,C}, B and C have depth 1; if B has child D, D has depth 2. A tree with n nodes has exactly n−1 edges.

## Complexity

Each node is visited once: O(n) time and O(h) recursion stack, where h is height.

## Practice - solved

**Question:** Can a tree contain a cycle? Answer: no; a cycle would create a second path around the hierarchy and violate the tree definition.

**Answer:** The rule and trace above show the result. State the shape or input assumptions when explaining tree complexity; height, not just node count, controls many operations.

## Coding challenge - solved

**Task:** Count leaves in a binary tree.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
struct N{int v;N*l,*r;};
int leaves(const N*n){if(!n)return 0;if(!n->l&&!n->r)return 1;return leaves(n->l)+leaves(n->r);}
int main(){N d{4,nullptr,nullptr},b{2,&d,nullptr},c{3,nullptr,nullptr},a{1,&b,&c};cout<<leaves(&a);}
```

**Check:** Trace a tiny tree by hand, then try empty, single-node, balanced, and skewed shapes. For pointer-based examples, keep node lifetimes valid.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
