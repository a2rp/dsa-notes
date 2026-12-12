# Chapter 061 - Recognize and Design Dynamic Programming

## Core idea

Dynamic programming fits problems with overlapping subproblems and optimal substructure. Define a state precisely, write a recurrence, establish base cases, and choose top-down memoization or bottom-up tabulation. Prove that the state contains enough information; then analyze number of states times work per state.

## Worked example

Maximum subarray: at each index, bestEndingHere=max(value, bestEndingHere+value); globalBest=max(globalBest,bestEndingHere). For [-2,3,-1,4,-5], best rises to 6 for [3,-1,4].

## Complexity

O(n) time and O(1) space for Kadane's one-dimensional DP.

## Practice - solved

**Question:** When is DP a likely fit? Answer: when many recursive subproblems repeat and an optimal answer can be composed from optimal smaller answers.

**Answer:** Use the stated precondition and trace; the worked example gives one concrete check. Explain not only what the answer is, but why another tempting choice might fail.

## Coding challenge - solved

**Task:** Find the maximum sum of a non-empty contiguous subarray.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
long long maxSubarray(const vector<int>&a){if(a.empty())throw invalid_argument("non-empty input required");long long ending=a[0],best=a[0];for(size_t i=1;i<a.size();++i){ending=max<long long>(a[i],ending+a[i]);best=max(best,ending);}return best;}
int main(){cout<<maxSubarray({-2,3,-1,4,-5});}
```

**Checkpoint:** Modify one input, predict the output before running, and test empty or smallest valid input wherever the task permits it.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/)
