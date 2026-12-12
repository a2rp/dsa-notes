# Chapter 018 - Use a Stack for Last-In, First-Out Work

## Core idea

A stack exposes push, top/peek, and pop. The most recently added item leaves first (LIFO). It models undo history, function calls, and delimiter checking. In C++, std::stack is an adapter; check empty() before top() or pop().

## Worked example

push A, push B, push C → top is C; pop removes C; next top is B.

## Complexity

Each character is pushed and popped once: O(n) time and O(n) space.

## Practice - solved

**Question:** Which item is removed first after pushing 4, 8, 1? Answer: 1.

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** Reverse a word with a stack.

**C++17 solution:**

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;
string reverseText(const string&s){stack<char> st;for(char c:s)st.push(c);string out;while(!st.empty()){out+=st.top();st.pop();}return out;}
int main(){cout<<reverseText("stack");}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [Princeton Algorithms: Stacks and Queues](https://algs4.cs.princeton.edu/13stacks/)
