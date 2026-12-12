# Chapter 020 - Store Keys in a Hash Table

## Core idea

A hash table maps a key to a bucket using a hash function. Different keys can collide; a correct implementation resolves collisions and still compares keys for equality. Load factor and resizing affect performance. Average lookup is O(1), but adversarial collisions can make operations O(n). C++ unordered_map is the standard hash map.

## Worked example

Insert {"tea":2, "rice":1}; lookup "tea" returns 2. A hash value chooses a bucket, but equality decides whether the exact key matches.

## Complexity

Expected O(n) total word updates; worst case can reach O(n²) with pathological collisions.

## Practice - solved

**Question:** Does a hash collision mean two keys are equal? Answer: no; it means they map to the same bucket or hash value, and equality must still be checked.

**Answer:** The explanation above gives the rule and its edge cases; verify it by tracing the supplied small example.

## Coding challenge - solved

**Task:** Count each word's frequency.

**C++17 solution:**

```cpp
#include <iostream>
#include <unordered_map>
#include <vector>
#include <string>
using namespace std;
int main(){vector<string>w{"red","blue","red","green","blue","red"};unordered_map<string,int> f;for(const auto&s:w)++f[s];for(const auto&[word,n]:f)cout<<word<<':'<<n<<' ';}
```

**Test cases to try:** empty input, a single value, repeated values, and a value that is absent. Check ownership and boundary conditions before using pointers or container accessors.

## References

- [Princeton Algorithms: Hash Tables](https://algs4.cs.princeton.edu/34hash/)
