# Chapter 060 - Build Solutions Bottom-Up with Tabulation

## Core idea

Tabulation is bottom-up dynamic programming. Write base states first, then fill a table in dependency order so each required smaller state is ready. It often removes recursion overhead and can reduce memory with rolling variables. The update order is crucial: changing it can silently change a 0/1 problem into an unlimited-use problem.

## Worked example

Fibonacci table: dp[0]=0, dp[1]=1; then dp[i]=dp[i-1]+dp[i-2], producing 0,1,1,2,3,5,8.

## Complexity

O(n) time and O(1) extra space using rolling values.

## Practice - solved

**Question:** How is tabulation different from memoization? Answer: tabulation fills states iteratively; memoization computes them recursively on demand and caches results.

**Answer:** The answer follows from the state or invariant described above. Test the boundary values and make the assumptions explicit before generalizing the result.

## Coding challenge - solved

**Task:** Compute nth Fibonacci iteratively.

**C++17 solution:**

```cpp
#include <iostream>
using namespace std;
long long fib(int n){if(n<2)return n;long long a=0,b=1;for(int i=2;i<=n;++i){long long c=a+b;a=b;b=c;}return b;}
int main(){cout<<fib(10);}
```

**Check:** Run the supplied example and compare it with a hand calculation. Then test the smallest legal input and a case where the optimal/expected answer is not the greedy-looking first choice.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/)
