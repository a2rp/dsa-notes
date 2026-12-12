# Chapter 055 - Find a Greatest Common Divisor with Euclid

## Core idea

The Euclidean algorithm uses gcd(a,b)=gcd(b,a mod b). Each remainder is smaller than the previous divisor, so the process reaches zero. The last nonzero value is the GCD. Normalize negative inputs when needed; gcd(0,0) is conventionally returned as 0 by C++ std::gcd.

## Worked example

gcd(48,18): (48,18) → (18,12) → (12,6) → (6,0); answer 6.

## Complexity

O(log min(a,b)) time and O(1) extra space.

## Practice - solved

**Question:** Why does replacing (a,b) with (b,a mod b) preserve the common divisors? Answer: a multiple of b plus the remainder reconstructs a, so divisors common to a,b are common to b,remainder and vice versa.

**Answer:** The answer follows from the state or invariant described above. Test the boundary values and make the assumptions explicit before generalizing the result.

## Coding challenge - solved

**Task:** Implement iterative GCD.

**C++17 solution:**

```cpp
#include <iostream>
#include <cstdlib>
using namespace std;
long long gcdValue(long long a,long long b){a=llabs(a);b=llabs(b);while(b){long long r=a%b;a=b;b=r;}return a;}
int main(){cout<<gcdValue(48,18)<<' '<<gcdValue(-21,14);}
```

**Check:** Run the supplied example and compare it with a hand calculation. Then test the smallest legal input and a case where the optimal/expected answer is not the greedy-looking first choice.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
