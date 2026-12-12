# Chapter 022 - Map Keys to Values

## Core idea

A map associates each unique key with a value. std::map keeps keys ordered and provides O(log n) lookup/insert/erase; std::unordered_map uses hashing with average O(1) lookup but no sorted order. operator[] inserts a default value when a key is absent, so use find or at when insertion is not intended.

## Worked example

A score map can associate IDs with points: scores[42]=95. Iterating std::map visits IDs in ascending order.

## Complexity

Building a std::map count table takes O(n log u), where u is the number of distinct keys.

## Practice - solved

**Question:** Which container has predictable key ordering? Answer: std::map.

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** Count integers and print counts in ascending key order.

**C++17 solution:**

```cpp
#include <iostream>
#include <map>
#include <vector>
using namespace std;
int main(){vector<int>a{5,2,5,3,2,5};map<int,int> count;for(int x:a)++count[x];for(auto [key,n]:count)cout<<key<<':'<<n<<' ';}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [Princeton Algorithms: Hash Tables](https://algs4.cs.princeton.edu/34hash/)
