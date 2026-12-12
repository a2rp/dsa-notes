# Chapter 059 - Speed Up Recursion with Memoization

## Core idea

Memoization is top-down dynamic programming: solve recursively, save each state result, and reuse it instead of recomputing. Identify a state by all information that affects its answer; define base cases; make sure dependencies move toward base cases. Memoization trades memory for reduced repeated work.

## Worked example

Naive Fibonacci recomputes fib(3) multiple times. A cache stores fib(3) once, so each index is solved once.

## Complexity

O(n) time and O(n) memo plus recursion stack for Fibonacci.

## Practice - solved

**Question:** What belongs in the memoization key? Answer: every parameter that can change the subproblem's answer.

**Answer:** The answer follows from the state or invariant described above. Test the boundary values and make the assumptions explicit before generalizing the result.

## Coding challenge - solved

**Task:** Compute Fibonacci with a memo table.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
long long fib(int n,vector<long long>&memo){if(n<2)return n;if(memo[n]!=-1)return memo[n];return memo[n]=fib(n-1,memo)+fib(n-2,memo);}
int main(){int n=10;vector<long long>memo(n+1,-1);cout<<fib(n,memo);}
```

**Check:** Run the supplied example and compare it with a hand calculation. Then test the smallest legal input and a case where the optimal/expected answer is not the greedy-looking first choice.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/)
