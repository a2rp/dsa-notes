# Chapter 062 - Make Local Choices with Greedy Algorithms

## Core idea

A greedy algorithm commits to a locally best choice and does not revise it. This is correct only when a proof establishes that a locally optimal choice can be part of a global optimum. Exchange arguments and cut properties are common proofs. Interval scheduling by earliest finish time is a classic example; coin change is not greedy for every denomination system.

## Worked example

Intervals [1,3], [2,5], [3,4], [4,6]: choose [1,3], skip [2,5], then [3,4], then [4,6].

## Complexity

O(n log n) time due to sorting and O(n) storage for the copied input.

## Practice - solved

**Question:** Does trying a plausible greedy rule prove it works? Answer: no; provide a proof or find a counterexample.

**Answer:** Use the stated precondition and trace; the worked example gives one concrete check. Explain not only what the answer is, but why another tempting choice might fail.

## Coding challenge - solved

**Task:** Select the maximum number of non-overlapping intervals.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int schedule(vector<pair<int,int>> a){sort(a.begin(),a.end(),[](auto x,auto y){return x.second<y.second;});int count=0,last=-1;for(auto [start,end]:a)if(start>=last){++count;last=end;}return count;}
int main(){cout<<schedule({{1,3},{2,5},{3,4},{4,6}});}
```

**Checkpoint:** Modify one input, predict the output before running, and test empty or smallest valid input wherever the task permits it.

## References

- [Princeton Algorithms: Greedy Algorithms](https://algs4.cs.princeton.edu/)
