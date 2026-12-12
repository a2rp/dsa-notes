# Chapter 015 - Understand Linked-List Memory

## Core idea

A node typically contains a payload and one or more pointers. Nodes are allocated separately, so a list pays pointer and allocator overhead and often has weaker cache locality than a vector. In C++, ownership must be clear: smart pointers can express who destroys nodes. A raw pointer may be a non-owning observer, but should not be mistaken for automatic ownership.

## Worked example

If node A stores next=&B, A remains connected only while B is alive. Deleting B without updating A leaves a dangling link; dereferencing it is undefined behavior.

## Complexity

Building and traversing n nodes is O(n); the chain uses O(n) node storage.

## Practice - solved

**Question:** What is a dangling pointer? Answer: a pointer that still refers to an object whose lifetime has ended.

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** Use unique ownership for a two-node chain and print both values.

**C++17 solution:**

```cpp
#include <iostream>
#include <memory>
using namespace std;
struct Node{int value;unique_ptr<Node> next;Node(int v):value(v){}};
int main(){auto first=make_unique<Node>(3);first->next=make_unique<Node>(8);for(Node*p=first.get();p;p=p->next.get())cout<<p->value<<' ';}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
