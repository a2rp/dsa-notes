# Chapter 027 - Visit a Tree in Postorder

## Core idea

Postorder visits Left, Right, Root (LRN). It processes children before their parent, making it useful for deleting a tree, evaluating expression trees, or computing subtree properties.

## Worked trace

For root 8 with children 3 and 10, postorder is 3, 10, 8.

## Complexity

O(n) time, O(h) recursion stack.

## Practice - solved

**Question:** Which traversal visits a parent after both children? Answer: postorder.

**Answer:** The rule and trace above show the result. State the shape or input assumptions when explaining tree complexity; height, not just node count, controls many operations.

## Coding challenge - solved

**Task:** Print a binary tree in postorder.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
struct N{int v;N*l,*r;};
void postorder(const N*n){if(!n)return;postorder(n->l);postorder(n->r);cout<<n->v<<' ';}
int main(){N l{3,nullptr,nullptr},r{10,nullptr,nullptr},root{8,&l,&r};postorder(&root);}
```

**Check:** Trace a tiny tree by hand, then try empty, single-node, balanced, and skewed shapes. For pointer-based examples, keep node lifetimes valid.

## References

- [Princeton Algorithms: Binary Search Trees](https://algs4.cs.princeton.edu/32bst/)
