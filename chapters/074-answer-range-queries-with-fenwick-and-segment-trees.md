# Chapter 074 - Answer Range Queries with Fenwick and Segment Trees

## Why range-query structures exist

A prefix-sum array answers static range sums quickly, but changing one value forces many later prefix entries to change. Fenwick trees and segment trees support updates and queries without rebuilding the entire array.

## Fenwick tree

A Fenwick tree, also called a binary indexed tree, stores partial sums in an array. It supports point updates and prefix-sum queries in O(log n), using O(n) space. This version uses one-based indices.

~~~cpp
#include <vector>
using namespace std;

class Fenwick {
    vector<long long> bit;
public:
    explicit Fenwick(int n) : bit(n + 1, 0) {}
    void add(int index, long long delta) {
        for (int i = index; i < static_cast<int>(bit.size()); i += i & -i)
            bit[i] += delta;
    }
    long long prefixSum(int index) const {
        long long sum = 0;
        for (int i = index; i > 0; i -= i & -i) sum += bit[i];
        return sum;
    }
    long long rangeSum(int left, int right) const {
        return prefixSum(right) - prefixSum(left - 1);
    }
};
~~~

To initialize from values, call add(i, values[i - 1]) for each one-based index i. To assign an element a new value, keep the old value and add the difference. For example, changing position 3 from 5 to 8 means add(3, 3).

## Segment tree

A segment tree divides an array into intervals. Each node stores a summary for its interval, such as a sum, minimum, maximum, or greatest common divisor. Point updates and range queries take O(log n); storage is O(n).

~~~cpp
#include <vector>
using namespace std;

class SumSegmentTree {
    int n;
    vector<long long> tree;
    void build(int node, int left, int right, const vector<int>& a) {
        if (left == right) { tree[node] = a[left]; return; }
        int mid = (left + right) / 2;
        build(node * 2, left, mid, a);
        build(node * 2 + 1, mid + 1, right, a);
        tree[node] = tree[node * 2] + tree[node * 2 + 1];
    }
    void setValue(int node, int left, int right, int index, int value) {
        if (left == right) { tree[node] = value; return; }
        int mid = (left + right) / 2;
        if (index <= mid) setValue(node * 2, left, mid, index, value);
        else setValue(node * 2 + 1, mid + 1, right, index, value);
        tree[node] = tree[node * 2] + tree[node * 2 + 1];
    }
    long long query(int node, int left, int right, int ql, int qr) const {
        if (qr < left || right < ql) return 0;
        if (ql <= left && right <= qr) return tree[node];
        int mid = (left + right) / 2;
        return query(node * 2, left, mid, ql, qr) +
               query(node * 2 + 1, mid + 1, right, ql, qr);
    }
public:
    explicit SumSegmentTree(const vector<int>& a)
        : n(static_cast<int>(a.size())), tree(4 * a.size(), 0) {
        if (n) build(1, 0, n - 1, a);
    }
    void setValue(int index, int value) {
        if (n) setValue(1, 0, n - 1, index, value);
    }
    long long rangeSum(int left, int right) const {
        return n ? query(1, 0, n - 1, left, right) : 0;
    }
};
~~~

This segment tree uses zero-based inclusive query bounds. Always keep interval conventions consistent. For min queries, replace the merge operation with min and use an appropriate identity value for disjoint ranges.

## Lazy propagation: range updates

If an update changes an entire interval, applying it to every leaf can be slow. Lazy propagation stores a pending update at a node and pushes it to children only when a later operation needs those children. This can support range updates and range queries in O(log n), but the implementation depends on the operation and summary. For example, range addition with range sums needs both a stored segment sum and a pending addition.

## Sparse table

For immutable data and idempotent operations such as minimum or maximum, a sparse table answers range queries in O(1) after O(n log n) preprocessing. It does not handle arbitrary point updates efficiently. Use it when the array is static and queries are frequent.

## Worked comparison

For values [2, 1, 5, 3], the sum of indices 1 through 3 is 9. A point update changing index 2 from 5 to 7 changes that range sum to 11. A Fenwick or segment tree updates only O(log n) internal summaries rather than rebuilding all prefix sums.

## Exercises - solved

1. What does Fenwick add(4, 3) mean?  
   **Answer:** Add 3 to the value at one-based position 4 and update the internal partial sums that include that position.

2. Which structure is a good fit for a static range-minimum query workload?  
   **Answer:** A sparse table is suitable because minimum is idempotent and the data never changes.

3. Why does a sum segment tree return 0 for a disjoint interval?  
   **Answer:** Zero is the identity for addition: adding it does not change a partial sum.

## Coding challenge - solved

**Task:** Maintain point updates and answer inclusive range-sum queries.

Use Fenwick above. Initialize each one-based position with add(i, values[i - 1]). To set index i to x, compute delta = x - oldValue[i], call add(i, delta), then save x. Query [left, right] with rangeSum(left, right).

For [2, 1, 5, 3], rangeSum(2, 4) is 9. After setting position 3 to 7, rangeSum(2, 4) is 11. Each update and query takes O(log n).

## Choosing a structure

| Structure | Point update | Range query | Best fit |
|---|---:|---:|---|
| Prefix sums | O(n) | O(1) | Static sums |
| Fenwick tree | O(log n) | O(log n) | Point updates and prefix/range sums |
| Segment tree | O(log n) | O(log n) | Flexible summaries and updates |
| Sparse table | Not efficient | O(1) for min/max | Static idempotent queries |

## References

- [CP-Algorithms: Fenwick Tree](https://cp-algorithms.com/data_structures/fenwick.html)
