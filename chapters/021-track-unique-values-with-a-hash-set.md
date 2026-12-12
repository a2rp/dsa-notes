# Chapter 021 - Track Unique Values with a Hash Set

## Core idea

A set stores distinct keys. An unordered_set uses hashing and offers average O(1) membership, insertion, and removal; it does not promise sorted iteration. A std::set keeps keys ordered and usually provides O(log n) operations. Pick based on whether order matters.

## Worked example

Insert 4, 2, 4 into a set: the stored values are {2,4} in std::set, with the repeated 4 ignored.

## Complexity

Expected O(n) time and O(n) space with hashing.

## Practice - solved

**Question:** Choose unordered_set or set when values must print in sorted order. Answer: std::set.

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** Remove duplicate integers while retaining first-seen order.

**C++17 solution:**

```cpp
#include <iostream>
#include <unordered_set>
#include <vector>
using namespace std;
int main(){vector<int>a{4,2,4,7,2};unordered_set<int> seen;for(int x:a)if(seen.insert(x).second)cout<<x<<' ';}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [Princeton Algorithms: Hash Tables](https://algs4.cs.princeton.edu/34hash/)
