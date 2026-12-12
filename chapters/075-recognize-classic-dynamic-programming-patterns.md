# Chapter 075 - Recognize Classic Dynamic Programming Patterns

## A DP problem has states and transitions

Dynamic programming (DP) is useful when subproblems repeat and an optimal answer can be built from smaller answers. Define exactly what each state means, write the recurrence, set base cases, and choose memoization or tabulation.

## Longest increasing subsequence

The longest increasing subsequence (LIS) is not required to be contiguous. The O(n^2) state dp[i] is the length of the longest increasing subsequence ending at i.

~~~cpp
#include <algorithm>
#include <vector>
using namespace std;
int lisLength(const vector<int>& a) {
    vector<int> dp(a.size(), 1);
    int answer = 0;
    for (int i = 0; i < static_cast<int>(a.size()); ++i) {
        for (int j = 0; j < i; ++j)
            if (a[j] < a[i]) dp[i] = max(dp[i], dp[j] + 1);
        answer = max(answer, dp[i]);
    }
    return answer;
}
~~~

For [3, 1, 2, 5, 4], the answer is 3, for example [1, 2, 5]. An optimized tails method runs in O(n log n) for length, but its tails array is not itself always an actual subsequence.

## Longest common subsequence

For strings a and b, dp[i][j] is the LCS length using the first i and first j characters. Matching characters extend the diagonal; otherwise choose the better result from skipping one character.

~~~cpp
#include <algorithm>
#include <string>
#include <vector>
using namespace std;
int lcsLength(const string& a, const string& b) {
    vector<vector<int>> dp(a.size() + 1, vector<int>(b.size() + 1));
    for (int i = 1; i <= static_cast<int>(a.size()); ++i)
        for (int j = 1; j <= static_cast<int>(b.size()); ++j)
            dp[i][j] = a[i - 1] == b[j - 1]
                ? dp[i - 1][j - 1] + 1
                : max(dp[i - 1][j], dp[i][j - 1]);
    return dp[a.size()][b.size()];
}
~~~

Time and space are O(nm). Space can be reduced to O(min(n, m)) if only the length is needed, but reconstruction needs additional information or recomputation.

## Edit distance

Edit distance counts the minimum insertions, deletions, and substitutions needed to transform one string into another. Let dp[i][j] be the distance between prefixes of lengths i and j. If the last characters match, carry dp[i-1][j-1]; otherwise take one plus the minimum of delete, insert, and replace.

~~~cpp
#include <algorithm>
#include <string>
#include <vector>
using namespace std;
int editDistance(const string& a, const string& b) {
    vector<vector<int>> dp(a.size() + 1, vector<int>(b.size() + 1));
    for (int i = 0; i <= static_cast<int>(a.size()); ++i) dp[i][0] = i;
    for (int j = 0; j <= static_cast<int>(b.size()); ++j) dp[0][j] = j;
    for (int i = 1; i <= static_cast<int>(a.size()); ++i)
        for (int j = 1; j <= static_cast<int>(b.size()); ++j)
            dp[i][j] = a[i - 1] == b[j - 1]
                ? dp[i - 1][j - 1]
                : 1 + min({dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]});
    return dp[a.size()][b.size()];
}
~~~

## Coin change

For unlimited use of each positive coin denomination, dp[x] can store the fewest coins needed for amount x. Initialize dp[0] = 0 and all other entries to an unreachable sentinel.

~~~cpp
#include <algorithm>
#include <vector>
using namespace std;
int minCoins(const vector<int>& coins, int amount) {
    const int INF = amount + 1;
    vector<int> dp(amount + 1, INF);
    dp[0] = 0;
    for (int value = 1; value <= amount; ++value)
        for (int coin : coins)
            if (coin > 0 && coin <= value)
                dp[value] = min(dp[value], dp[value - coin] + 1);
    return dp[amount] == INF ? -1 : dp[amount];
}
~~~

For coins [1, 3, 4] and amount 6, the minimum is 2 (3 + 3). A greedy choice of the largest coin would give 4 + 1 + 1, so greedy is not generally correct.

## 0/1 versus unbounded choices

In 0/1 knapsack each item can be used once. When using a one-dimensional capacity array, process capacities downward so the current item is not reused. For unbounded knapsack, process capacities upward to allow reuse. Loop direction changes the meaning of the recurrence.

## Grid paths

If movement is allowed only right and down, paths to a cell can come from above or from the left: dp[r][c] = dp[r-1][c] + dp[r][c-1], with blocked cells set to zero. This is a simple two-dimensional DP pattern.

## Exercises - solved

1. Is a subsequence required to be contiguous?  
   **Answer:** No. Elements keep their relative order, but may have gaps.

2. Why does edit distance initialize the first row and column?  
   **Answer:** Transforming an empty string into a prefix of length j needs j insertions; transforming a prefix of length i into empty needs i deletions.

3. Why does 0/1 knapsack iterate capacity downward in a one-dimensional array?  
   **Answer:** It prevents a value computed using the current item from being reused again in the same iteration.

4. Is taking the largest available coin always optimal?  
   **Answer:** No. With denominations [1, 3, 4] and amount 6, greedy uses three coins while the optimum uses two.

## Coding challenge - solved

**Task:** Return the minimum number of coins for an amount, or -1 if impossible.

Use minCoins above. For coins [2, 5, 7] and amount 11, the result is 3 (2 + 2 + 7). For amount 1, the result is -1. The algorithm takes O(amount * numberOfCoins) time and O(amount) space.

## Designing a DP solution

Write down the state in one sentence. Then state how the answer depends on smaller states, list base cases, choose an evaluation order, and test empty or smallest inputs. If the task asks for the actual chosen path or items, save decisions or reconstruct them from the table.

## References

- [MIT Introduction to Algorithms course materials](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/)
