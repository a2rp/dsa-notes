# Chapter 070 - Solve Array Problems with Reusable Patterns

## Why patterns help

Many array tasks share a structure. Recognizing that structure can replace a slow nested loop with a linear scan. These patterns usually depend on clear input assumptions: a sliding window with a moving left edge is straightforward when values are nonnegative, while negative values may invalidate the method.

## Prefix sums

A prefix sum stores the total before each position. If prefix[k] is the sum of the first k values, the sum of half-open range [left, right) is prefix[right] - prefix[left].

~~~cpp
#include <vector>
using namespace std;

vector<long long> makePrefix(const vector<int>& a) {
    vector<long long> prefix(a.size() + 1, 0);
    for (size_t i = 0; i < a.size(); ++i)
        prefix[i + 1] = prefix[i] + a[i];
    return prefix;
}
// Range sum [left, right): prefix[right] - prefix[left].
~~~

For [4, -2, 7, 1], prefix is [0, 4, 2, 9, 10]. The sum from index 1 through 2 is prefix[3] - prefix[1] = 9 - 4 = 5. Build costs O(n), each range query O(1).

## Two pointers

Two pointers scan from different positions or move together. For a sorted array, the pair-sum pattern compares the current sum to the target: if too small, advance the left pointer; if too large, decrease the right pointer.

~~~cpp
#include <vector>
using namespace std;

bool hasPairSum(const vector<int>& sorted, long long target) {
    int left = 0, right = static_cast<int>(sorted.size()) - 1;
    while (left < right) {
        long long sum = static_cast<long long>(sorted[left]) + sorted[right];
        if (sum == target) return true;
        if (sum < target) ++left;
        else --right;
    }
    return false;
}
~~~

This is O(n) time and O(1) extra space. It relies on sorted input; sorting first changes total cost to O(n log n).

## Sliding window

A window is a contiguous range that grows and shrinks. For positive values, the following finds the longest subarray whose sum is at most limit.

~~~cpp
#include <algorithm>
#include <vector>
using namespace std;

int longestWindowAtMost(const vector<int>& a, long long limit) {
    int left = 0, best = 0;
    long long sum = 0;
    for (int right = 0; right < static_cast<int>(a.size()); ++right) {
        sum += a[right];
        while (left <= right && sum > limit) sum -= a[left++];
        best = max(best, right - left + 1);
    }
    return best;
}
~~~

With nonnegative values, removing from the left cannot make the sum larger, so the window invariant works. With negative values, this reasoning fails; use prefix-sum techniques or a different method.

## Monotonic stack

A monotonic stack keeps values in increasing or decreasing order. It can find the next greater element for every position in O(n), because each index is pushed and popped at most once.

~~~cpp
#include <vector>
using namespace std;

vector<int> nextGreater(const vector<int>& a) {
    vector<int> answer(a.size(), -1), stack;
    for (int i = 0; i < static_cast<int>(a.size()); ++i) {
        while (!stack.empty() && a[stack.back()] < a[i]) {
            answer[stack.back()] = a[i];
            stack.pop_back();
        }
        stack.push_back(i);
    }
    return answer;
}
~~~

For [2, 1, 3], the result is [3, 3, -1]. Store indices when the answer needs to refer back to positions.

## Monotonic deque

A deque can maintain candidates for a sliding-window maximum. Remove expired indices from the front and smaller values from the back.

~~~cpp
#include <deque>
#include <vector>
using namespace std;

vector<int> windowMaximum(const vector<int>& a, int k) {
    vector<int> answer;
    if (k <= 0 || k > static_cast<int>(a.size())) return answer;
    deque<int> q; // indices; values decrease from front to back
    for (int i = 0; i < static_cast<int>(a.size()); ++i) {
        while (!q.empty() && q.front() <= i - k) q.pop_front();
        while (!q.empty() && a[q.back()] <= a[i]) q.pop_back();
        q.push_back(i);
        if (i >= k - 1) answer.push_back(a[q.front()]);
    }
    return answer;
}
~~~

Each index enters and leaves the deque at most once, so time is O(n).

## Choosing the right pattern

- Many static range sums: prefix sums.
- Sorted input and pair/triplet constraints: two pointers.
- Contiguous interval with a maintainable condition: sliding window.
- Next/previous greater or smaller element: monotonic stack.
- Maximum/minimum for every fixed-size window: monotonic deque.

## Exercises - solved

1. For [3, 5, -2, 4], what is the sum from index 1 to index 3 inclusive using prefix sums?  
   **Answer:** Half-open range [1, 4): prefix[4] - prefix[1] = 10 - 3 = 7.

2. Why does the sorted pair-sum algorithm move the left pointer when the sum is too small?  
   **Answer:** The right value is already the largest remaining candidate. Advancing the left pointer is the only move that can increase the sum without discarding a potentially useful larger right value.

3. Can the simple longest-window code be used unchanged when values may be negative?  
   **Answer:** No. Removing a negative left value can increase the sum, so the shrink condition no longer preserves the required monotonic behavior.

## Coding challenge - solved

**Task:** Given a vector and window size k, return the maximum of each contiguous window.

~~~cpp
#include <deque>
#include <vector>
using namespace std;

vector<int> maximumPerWindow(const vector<int>& values, int k) {
    vector<int> result;
    if (k < 1 || k > static_cast<int>(values.size())) return result;
    deque<int> candidates;
    for (int right = 0; right < static_cast<int>(values.size()); ++right) {
        while (!candidates.empty() && candidates.front() <= right - k)
            candidates.pop_front();
        while (!candidates.empty() &&
               values[candidates.back()] <= values[right])
            candidates.pop_back();
        candidates.push_back(right);
        if (right >= k - 1) result.push_back(values[candidates.front()]);
    }
    return result;
}
~~~

For [1, 3, -1, -3, 5, 3, 6, 7] with k = 3, the result is [3, 3, 5, 5, 6, 7]. Complexity is O(n) time and O(k) extra space.

## Complexity habit

Explain both the invariant and why each pointer or index moves only a bounded number of times. That is often the key argument for a linear-time solution.

## References

- [Princeton Algorithms: Fundamentals](https://algs4.cs.princeton.edu/11model/)
