# Chapter 016 - Choose a Linked-List Shape

## Core idea

A singly linked list moves forward; a doubly linked list also stores prev links; a circular list connects its tail back to a node, often the head. Singly lists minimize per-node links. Doubly lists make backward traversal and deletion of a known node easier but require consistent updates to both directions. Circular lists need explicit stopping rules because they have no null tail.

## Worked example

Singly: A→B→C→null. Doubly: null←A⇄B⇄C→null. Circular: A→B→C→A; a traversal can stop when it returns to A.

## Complexity

A circular traversal is O(k) for k visits; it must have a known visit count or explicit stop condition.

## Practice - solved

**Question:** Which shape supports reverse traversal? Answer: a doubly linked list, because each node has a previous link.

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** For a music playlist that repeatedly loops, explain a fitting representation.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
struct Node{const char* song;Node* next;};
int main(){Node a{"Intro",nullptr},b{"Verse",nullptr},c{"Outro",nullptr};a.next=&b;b.next=&c;c.next=&a;Node*p=&a;for(int i=0;i<6;++i){cout<<p->song<<' ';p=p->next;}}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
