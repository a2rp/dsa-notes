# Chapter 010 - Sort Digits with Radix Sort

## Core idea

Least-significant-digit radix sort processes one digit position at a time. Each digit pass must be stable; otherwise earlier digit ordering is lost. The simple version here handles nonnegative integers and uses counting sort per digit. For decimal values with d digits, time is O(d(n+10)); large values and signed integers need a carefully chosen representation.

## Worked trace

For [170, 45, 75, 90], ones pass groups 0/5, tens pass orders 4/7/9, hundreds pass yields [45,75,90,170].

## Complexity

O(d(n+10)) time and O(n+10) extra space.

## Practice - solved

**Question:** Why must each digit pass be stable? Answer: equal current digits must retain their previous lower-digit order.

## Coding challenge - solved

**Task:** Implement decimal LSD radix sort for nonnegative integers.

**C++17 solution:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
void digitPass(vector<int>&a,long long exp){vector<int> out(a.size());int c[10]={};for(int x:a)++c[(x/exp)%10];for(int i=1;i<10;++i)c[i]+=c[i-1];for(int i=(int)a.size()-1;i>=0;--i){int d=(a[i]/exp)%10;out[--c[d]]=a[i];}a.swap(out);}
void radixSort(vector<int>&a){if(a.empty())return;int mx=0;for(int x:a){if(x<0)throw invalid_argument("nonnegative values required");if(x>mx)mx=x;}for(long long e=1;mx/e>0;e*=10)digitPass(a,e);}
int main(){vector<int>a{170,45,75,90};radixSort(a);for(int x:a)cout<<x<<' ';}
```

**How to check it:** Trace the supplied example, then test an empty sequence, a single item, duplicates, and values already in order. For algorithms with preconditions, validate or document those preconditions before calling the function.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
