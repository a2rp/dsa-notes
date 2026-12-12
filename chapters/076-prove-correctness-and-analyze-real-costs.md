# Chapter 076 - Prove Correctness and Analyze Real Costs

## Time and space complexity

Complexity describes how resource use grows with input size, not how many seconds one particular computer takes. Big-O is an asymptotic upper bound; Big-Theta is a tight bound; Big-Omega is a lower bound. Constants and lower-order terms are ignored when describing growth.

For example, 3n^2 + 5n + 8 is Theta(n^2). Two nested loops over n items often take O(n^2), while a loop that halves n each iteration takes O(log n).

Space analysis should distinguish input storage from **auxiliary space** used by the algorithm. A recursive function may use O(h) call-stack space even if it creates no explicit container.

## Best, average, and worst cases

- **Best case:** least work among inputs of size n.
- **Average case:** expected work under a stated input distribution.
- **Worst case:** most work among inputs of size n.

Do not say “average” without describing the distribution or assumptions. Randomized algorithms often analyze expected time over their random choices.

## Amortized analysis

Amortized analysis bounds the average cost per operation over every sequence, without assuming random inputs. A dynamic array append is usually O(1), but an append that triggers resizing costs O(n). When capacity doubles, expensive copies happen rarely enough that any sequence of n appends costs O(n), or O(1) amortized per append.

Aggregate proof: capacities copied during growth are approximately 1 + 2 + 4 + ... + n, whose sum is less than 2n. Thus n appends perform O(n) total copying plus O(n) writes.

## Recurrences and the Master theorem

Divide-and-conquer algorithms often satisfy T(n) = aT(n/b) + f(n). The Master theorem compares f(n) with n^(log_b a).

- If f grows polynomially slower, T(n) = Theta(n^(log_b a)).
- If f has the same growth, T(n) = Theta(n^(log_b a) log n).
- If f grows polynomially faster and a regularity condition holds, T(n) = Theta(f(n)).

For merge sort, T(n) = 2T(n/2) + Theta(n), so T(n) = Theta(n log n). The theorem applies to this standard recurrence form; unusual or uneven recurrences may need another method.

## Proving an algorithm correct

A useful proof states a precondition, a postcondition, and why the implementation connects them.

For a loop, use an invariant:

1. **Initialization:** the invariant holds before the first iteration.
2. **Maintenance:** one iteration preserves it.
3. **Termination:** when the loop stops, the invariant plus the stopping condition implies the answer.

For binary search on a sorted array, an invariant is: if the target exists, it remains inside the inclusive interval [left, right]. Each comparison discards only a half that cannot contain the target. When the interval becomes empty, the target is absent.

For recursion, use induction: prove base cases, then assume smaller inputs are solved correctly and show the recursive step produces a correct answer.

For greedy algorithms, a common proof uses an exchange argument: show that some optimal solution can be changed to include the greedy choice without making it worse. A plausible rule or a few successful examples are not a proof.

## Lower bounds and choosing algorithms

A lower bound describes work any algorithm in a model must perform. Comparison sorting requires Omega(n log n) comparisons in the general case, so merge sort and heap sort are asymptotically optimal in that model. Counting sort can be faster when keys are small integers because it uses information beyond comparisons.

Use constraints to select a method: n around 10^5 often rules out quadratic work; memory limits may rule out a large DP table; sorted input may make binary search or two pointers possible.

## Exercises - solved

1. What is the auxiliary space of recursive DFS on a path of n vertices?  
   **Answer:** O(n) call-stack space in the worst case, in addition to the graph representation.

2. Why can dynamic-array append be O(1) amortized even though some appends copy all elements?  
   **Answer:** Capacity grows geometrically, so the total number of copied elements across n appends is O(n).

3. What must an average-case analysis state?  
   **Answer:** The assumed probability distribution or randomness model for inputs or algorithm choices.

4. Is testing five examples a correctness proof?  
   **Answer:** No. Tests can reveal bugs, but a proof needs a general argument such as an invariant or induction.

## Coding challenge - solved

**Task:** State and prove the correctness of iterative binary search on a sorted ascending vector.

~~~cpp
#include <vector>
using namespace std;

int binarySearch(const vector<int>& a, int target) {
    int left = 0, right = static_cast<int>(a.size()) - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
~~~

**Invariant:** If target occurs in the array, at least one occurrence is in the current interval [left, right]. It holds initially because the interval covers the entire array. If a[mid] is too small, sorted order proves no index at or left of mid can match, so moving left preserves the invariant. If a[mid] is too large, no index at or right of mid can match, so moving right preserves it. On a match, returning the index is correct. On termination, left > right, so the interval is empty; the invariant then implies the target is absent. Runtime is O(log n); auxiliary space is O(1).

## A practical review checklist

Before accepting an algorithm, record its input assumptions, correctness argument, worst-case time, auxiliary space, and important edge cases. Keep those claims tied to the actual implementation.

## References

- [Princeton Algorithms: Analysis of Algorithms](https://algs4.cs.princeton.edu/14analysis/)
