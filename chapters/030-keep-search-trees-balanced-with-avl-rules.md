# Chapter 030 - Keep Search Trees Balanced with AVL Rules

## Core idea

An AVL tree is a BST that keeps each node's balance factor (height(left)−height(right)) between −1 and 1. Insertions update heights and use rotations to repair LL, RR, LR, or RL imbalance. This keeps height O(log n), so search and updates remain logarithmic.

## Worked trace

Insert 30, 20, 10: node 30 becomes left-heavy (LL). A right rotation makes 20 root with children 10 and 30.

## Complexity

AVL operations are O(log n) because height remains O(log n); a single rotation is O(1).

## Practice - solved

**Question:** What balance factors are allowed at an AVL node? Answer: −1, 0, or +1.

**Answer:** The rule and trace above show the result. State the shape or input assumptions when explaining tree complexity; height, not just node count, controls many operations.

## Coding challenge - solved

**Task:** Implement a right rotation, the primitive for the LL case.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
struct N{int key,h;N*l,*r;};
int height(N*n){return n?n->h:0;}
N* rightRotate(N*y){N*x=y->l;N*T=x->r;x->r=y;y->l=T;y->h=1+max(height(y->l),height(y->r));x->h=1+max(height(x->l),height(x->r));return x;}
int main(){N c{30,1,nullptr,nullptr},b{20,2,nullptr,&c},a{10,3,nullptr,&b};N*root=rightRotate(&a);cout<<root->key<<' '<<root->r->key;}
```

**Check:** Trace a tiny tree by hand, then try empty, single-node, balanced, and skewed shapes. For pointer-based examples, keep node lifetimes valid.

## References

- [NIST: AVL tree](https://www.nist.gov/dads/HTML/avltree.html)
