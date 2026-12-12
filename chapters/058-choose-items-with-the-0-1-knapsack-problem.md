# Chapter 058 - Choose Items with the 0/1 Knapsack Problem

## Core idea

Each item has a weight and value; choose each item at most once while keeping total weight within capacity. Dynamic programming defines dp[c] as best value achievable with capacity c. For one-dimensional storage, iterate capacities downward so an item cannot be reused during the same item pass.

## Worked example

Weights [2,3], values [4,5], capacity 3: choose the second item for value 5; both items weigh 5 and do not fit.

## Complexity

O(n·capacity) time and O(capacity) space; this is pseudo-polynomial, not polynomial in the bit-length of capacity.

## Practice - solved

**Question:** Why iterate capacity downward in 1D 0/1 knapsack? Answer: to ensure dp[c-weight] still represents the previous item set, preventing unlimited reuse.

**Answer:** The answer follows from the state or invariant described above. Test the boundary values and make the assumptions explicit before generalizing the result.

## Coding challenge - solved

**Task:** Return maximum value for weights and values.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int knapsack(const vector<int>&w,const vector<int>&v,int cap){vector<int>dp(cap+1);for(size_t i=0;i<w.size();++i)for(int c=cap;c>=w[i];--c)dp[c]=max(dp[c],dp[c-w[i]]+v[i]);return dp[cap];}
int main(){cout<<knapsack({2,3},{4,5},3);}
```

**Check:** Run the supplied example and compare it with a hand calculation. Then test the smallest legal input and a case where the optimal/expected answer is not the greedy-looking first choice.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/)
