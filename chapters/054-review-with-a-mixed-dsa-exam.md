# Chapter 054 - Review with a Mixed DSA Exam

## Core idea

A good solution states its assumptions, picks the structure that supports required operations, proves correctness with an invariant or argument, and analyzes time and memory. This review mixes arrays, sorting, searching, trees, graphs, and complexity. Treat edge cases as part of the problem statement, not an afterthought.

## Worked example

Question: can binary search be used on [3,1,4]? Not safely, because the vector is unsorted. Sort first (O(n log n)) or use linear search (O(n)).

## Complexity

O(n) time and O(1) extra space.

## Practice - solved

**Question:** A connected unweighted graph needs fewest edges from one source. Answer: BFS, O(V+E) with adjacency lists.

**Answer:** The answer follows from the state or invariant described above. Test the boundary values and make the assumptions explicit before generalizing the result.

## Coding challenge - solved

**Task:** Write a verifier that checks whether a vector is nondecreasing.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
bool isSorted(const vector<int>&a){for(size_t i=1;i<a.size();++i)if(a[i]<a[i-1])return false;return true;}
int main(){cout<<boolalpha<<isSorted({1,2,2,5})<<' '<<isSorted({1,4,3});}
```

**Check:** Run the supplied example and compare it with a hand calculation. Then test the smallest legal input and a case where the optimal/expected answer is not the greedy-looking first choice.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/)
