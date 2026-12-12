# Chapter 017 - Perform Linked-List Operations

## Core idea

Prepending to a singly linked list is O(1). Appending is O(1) only when a tail pointer is maintained; otherwise locating the tail costs O(n). Deleting the first node is O(1); deleting a later node requires finding its predecessor. Always update head and tail correctly, including empty and one-node cases.

## Worked example

For head→5→9, prepend 2 by linking 2 to old head. Delete 5 by changing 2.next to 9. Each update preserves the path from head.

## Complexity

Search is O(n); prepend is O(1); smart-pointer destruction recursively releases the chain.

## Practice - solved

**Question:** After deleting the only node, what must head become? Answer: nullptr (and tail too, if maintained).

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** Implement push-front, search, and safe cleanup.

**C++17 solution:**

```cpp
#include <iostream>
#include <memory>
using namespace std;
struct N{int v;unique_ptr<N> next;N(int x):v(x){}};
void pushFront(unique_ptr<N>&h,int x){auto n=make_unique<N>(x);n->next=move(h);h=move(n);}
bool has(const N*p,int x){for(;p;p=p->next.get())if(p->v==x)return true;return false;}
int main(){unique_ptr<N> h;pushFront(h,9);pushFront(h,5);pushFront(h,2);cout<<has(h.get(),9);}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [NIST: Linked list](https://www.nist.gov/dads/HTML/linkedList.html)
