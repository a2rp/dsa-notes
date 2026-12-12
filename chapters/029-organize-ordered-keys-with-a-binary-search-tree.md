# Chapter 029 - Organize Ordered Keys with a Binary Search Tree

## Core idea

A BST keeps keys smaller than a node in its left subtree and larger keys in its right subtree. Search, insert, and delete follow one root-to-leaf path. Their time is O(h), where h is tree height: O(log n) for a balanced tree but O(n) for a chain. Define a duplicate-key policy.

## Worked trace

Insert 8, 3, 10, 1. Search 10 compares 8 (go right), then finds 10. Inorder prints 1,3,8,10.

## Complexity

O(h) per search/insert; recursive insertion uses O(h) stack.

## Practice - solved

**Question:** Can an ordinary BST guarantee O(log n) search regardless of insertion order? Answer: no; sorted input can create a height-n chain.

**Answer:** The rule and trace above show the result. State the shape or input assumptions when explaining tree complexity; height, not just node count, controls many operations.

## Coding challenge - solved

**Task:** Search an integer key in a BST.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
struct N{int v;N*l=nullptr,*r=nullptr;};
N* insert(N*n,int x){if(!n)return new N{x};if(x<n->v)n->l=insert(n->l,x);else if(x>n->v)n->r=insert(n->r,x);return n;}
bool find(N*n,int x){while(n){if(x==n->v)return true;n=x<n->v?n->l:n->r;}return false;}
int main(){N*r=nullptr;for(int x:{8,3,10,1})r=insert(r,x);std::cout<<find(r,10)<<' '<<find(r,7);}
```

**Check:** Trace a tiny tree by hand, then try empty, single-node, balanced, and skewed shapes. For pointer-based examples, keep node lifetimes valid.

## References

- [Princeton Algorithms: Binary Search Trees](https://algs4.cs.princeton.edu/32bst/)
