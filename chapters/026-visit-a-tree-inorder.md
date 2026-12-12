# Chapter 026 - Visit a Tree Inorder

## Core idea

Inorder visits Left, Root, Right (LNR). In a binary search tree it prints keys in ascending order. Inorder is specific to binary trees because each node has a left and right position.

## Worked trace

For root 8, left 3, right 10, inorder is 3, 8, 10.

## Complexity

O(n) time, O(h) recursion stack.

## Practice - solved

**Question:** Why does BST inorder produce sorted values? Answer: every left subtree is smaller than its node and every right subtree is larger, recursively.

**Answer:** The rule and trace above show the result. State the shape or input assumptions when explaining tree complexity; height, not just node count, controls many operations.

## Coding challenge - solved

**Task:** Print a binary tree in inorder.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
struct N{int v;N*l,*r;};
void inorder(const N*n){if(!n)return;inorder(n->l);cout<<n->v<<' ';inorder(n->r);}
int main(){N l{3,nullptr,nullptr},r{10,nullptr,nullptr},root{8,&l,&r};inorder(&root);}
```

**Check:** Trace a tiny tree by hand, then try empty, single-node, balanced, and skewed shapes. For pointer-based examples, keep node lifetimes valid.

## References

- [Princeton Algorithms: Binary Search Trees](https://algs4.cs.princeton.edu/32bst/)
