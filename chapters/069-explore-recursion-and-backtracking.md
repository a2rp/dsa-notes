# Chapter 069 - Explore Recursion and Backtracking

## Core idea

Recursion solves a problem by calling the same function on smaller input. A correct recursive function needs a base case, progress toward that case, and a way to combine smaller answers.

Backtracking explores choices one at a time. It records a choice, explores its consequences, then undoes the choice before trying another. It is useful when a problem asks for all valid arrangements or one arrangement satisfying constraints.

## A small recursive example

The sum from 1 through n is n + sum(n - 1), with sum(0) = 0.

~~~cpp
int sumTo(int n) {
    if (n <= 0) return 0;     // base case
    return n + sumTo(n - 1); // smaller input
}
~~~

For n = 4, the calls represent 4 + 3 + 2 + 1 + 0. The answer is 10. Recursion uses call-stack space, so a very deep call chain may overflow the stack.

## Backtracking pattern

1. Check whether the partial solution is complete.
2. Generate a candidate choice.
3. Skip choices that violate a constraint.
4. Apply the choice and recurse.
5. Undo the choice before trying the next candidate.

## Worked example: generate subsets

For [A, B], each item is either excluded or included. The recursion forms an include/exclude decision tree and emits the current selection at each leaf.

~~~cpp
#include <iostream>
#include <vector>
using namespace std;

void subsets(const vector<int>& a, int i, vector<int>& chosen) {
    if (i == static_cast<int>(a.size())) {
        cout << "{";
        for (int x : chosen) cout << x << " ";
        cout << "}\\n";
        return;
    }
    subsets(a, i + 1, chosen); // exclude a[i]
    chosen.push_back(a[i]);    // include a[i]
    subsets(a, i + 1, chosen);
    chosen.pop_back();         // undo choice
}

int main() {
    vector<int> a{2, 5};
    vector<int> chosen;
    subsets(a, 0, chosen);
}
~~~

The output contains the empty set, {5}, {2}, and {2, 5}. There are 2^n subsets, so listing all of them requires exponential output time.

## Solved challenge: N-Queens

Place n queens on an n by n board so that no two share a column or diagonal. Process one row at a time. A candidate column is safe when its column and both diagonal directions are unused.

~~~cpp
#include <iostream>
#include <vector>
using namespace std;

bool placeQueen(int row, int n, vector<int>& col,
                vector<bool>& usedCol, vector<bool>& diagDown,
                vector<bool>& diagUp) {
    if (row == n) return true;
    for (int c = 0; c < n; ++c) {
        int down = row - c + n - 1;
        int up = row + c;
        if (usedCol[c] || diagDown[down] || diagUp[up]) continue;

        col[row] = c;
        usedCol[c] = diagDown[down] = diagUp[up] = true;
        if (placeQueen(row + 1, n, col, usedCol, diagDown, diagUp))
            return true;
        usedCol[c] = diagDown[down] = diagUp[up] = false; // backtrack
    }
    return false;
}

int main() {
    int n = 4;
    vector<int> col(n);
    vector<bool> usedCol(n), down(2 * n - 1), up(2 * n - 1);
    if (placeQueen(0, n, col, usedCol, down, up)) {
        for (int r = 0; r < n; ++r) {
            for (int c = 0; c < n; ++c) cout << (col[r] == c ? "Q " : ". ");
            cout << '\\n';
        }
    } else cout << "No solution\\n";
}
~~~

A valid 4-queen arrangement is found, for example columns [1, 3, 0, 2]. The search may examine many placements; pruning unsafe choices prevents exploring impossible branches.

## Recursion versus backtracking

Plain recursion can compute one answer, such as factorial. Backtracking is a search strategy layered on recursion: it explores alternatives and undoes temporary state. Dynamic programming can improve recursion when different branches ask for the same subproblem.

## Common mistakes

- Missing a base case or not moving toward it.
- Forgetting to undo mutable state before trying the next branch.
- Copying a large state unnecessarily at every recursive call.
- Claiming polynomial time when the output itself has exponential size.
- Ignoring recursion depth limits.

## Exercises - solved

1. What are the three basic ingredients of a safe recursive function?  
   **Answer:** A base case, progress toward it, and a rule for combining or returning results.

2. Why does subset generation need at least 2^n output work?  
   **Answer:** There are 2^n distinct subsets to emit, so no algorithm can list all of them in less than the output size.

3. In backtracking, why undo a choice after recursion returns?  
   **Answer:** The same state container is reused to explore a sibling choice. Undoing prevents one branch from contaminating another.

## Coding challenge - solved

**Task:** List every permutation of a vector of distinct integers.

~~~cpp
#include <algorithm>
#include <vector>
using namespace std;

void permuteAt(vector<int>& a, int start, vector<vector<int>>& out) {
    if (start == static_cast<int>(a.size())) {
        out.push_back(a);
        return;
    }
    for (int i = start; i < static_cast<int>(a.size()); ++i) {
        swap(a[start], a[i]);
        permuteAt(a, start + 1, out);
        swap(a[start], a[i]); // restore before next choice
    }
}
vector<vector<int>> permutations(vector<int> a) {
    vector<vector<int>> out;
    permuteAt(a, 0, out);
    return out;
}
~~~

For [1, 2, 3], there are 3! = 6 permutations. The running time is O(n · n!) when copying each output, and recursion depth is O(n).

## Complexity reminder

Backtracking complexity depends on the number of states explored and work per state. State-space pruning can greatly improve practical performance, but it does not always change the worst-case exponential bound.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/)
