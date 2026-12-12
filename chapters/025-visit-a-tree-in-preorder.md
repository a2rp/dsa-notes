# Chapter 025 - Visit a Tree in Preorder

## Core idea

Preorder visits Root, Left, Right (NLR). It is useful when the parent must be processed before descendants, such as serializing a tree with structure markers or copying it.

## Worked trace

For root 8, left 3, right 10, preorder is 8, 3, 10.

## Complexity

O(n) time, O(h) recursion stack.

## Practice - solved

**Question:** What is the first visited node in preorder? Answer: the root.

**Answer:** The rule and trace above show the result. State the shape or input assumptions when explaining tree complexity; height, not just node count, controls many operations.

## Coding challenge - solved

**Task:** Print a binary tree in preorder.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
struct N{int v;N*l,*r;};
void preorder(const N*n){if(!n)return;cout<<n->v<<' ';preorder(n->l);preorder(n->r);}
int main(){N l{3,nullptr,nullptr},r{10,nullptr,nullptr},root{8,&l,&r};preorder(&root);}
```

**Check:** Trace a tiny tree by hand, then try empty, single-node, balanced, and skewed shapes. For pointer-based examples, keep node lifetimes valid.

## References

- [Princeton Algorithms: Binary Search Trees](https://algs4.cs.princeton.edu/32bst/)
