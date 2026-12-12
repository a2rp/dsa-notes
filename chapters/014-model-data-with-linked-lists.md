# Chapter 014 - Model Data with Linked Lists

## Core idea

A linked list is a sequence of nodes where each node stores a value and a link to the next node. Unlike an array, nodes need not be adjacent in memory. A head pointer identifies the first node; a null next pointer marks the end. Indexing is not constant time: reaching position i requires walking i links.

## Worked example

head → 12 → 7 → 19 → null. To find 19, follow two next links. To prepend 4, allocate a node whose next is the old head, then make it the new head.

## Complexity

Counting takes O(n) time and O(1) extra space; each link is followed once.

## Practice - solved

**Question:** Why can a singly linked list not move directly to item 500? Answer: nodes only know the next address, so traversal starts at head and follows links one by one.

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** Create a list from values and count its nodes.

**C++17 solution:**

```cpp
#include <iostream>
#include <memory>
using namespace std;
struct Node{int value;unique_ptr<Node> next;Node(int v):value(v){}};
int count(const Node* p){int n=0;for(;p;p=p->next.get())++n;return n;}
int main(){auto h=make_unique<Node>(12);h->next=make_unique<Node>(7);h->next->next=make_unique<Node>(19);cout<<count(h.get());}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [NIST: Linked list](https://www.nist.gov/dads/HTML/linkedList.html)
