# Chapter 056 - Compress Symbols with Huffman Coding

## Core idea

Huffman coding assigns shorter prefix-free bit strings to frequent symbols and longer strings to rare ones. Repeatedly combine the two least-frequent tree nodes; the resulting binary tree defines codes. Prefix-free means no symbol code is the prefix of another, so decoding is unambiguous. Ties can produce different but equally optimal codes.

## Worked example

Frequencies A:5, B:2, C:1, D:1. Combine C+D=2, then with B=4, then with A=5; frequent A receives a short code.

## Complexity

With a min-heap, tree construction is O(k log k) for k symbols; outputting codes is O(k) nodes plus total code length.

## Practice - solved

**Question:** Why is prefix-free useful? Answer: a bit stream can be decoded left-to-right without separators.

**Answer:** The answer follows from the state or invariant described above. Test the boundary values and make the assumptions explicit before generalizing the result.

## Coding challenge - solved

**Task:** Build a Huffman tree and output each leaf's code.

**C++17 solution:**

```cpp
#include <iostream>
#include <queue>
#include <string>
#include <vector>
using namespace std;
struct N{char ch;int f;N*l,*r;};
struct C{bool operator()(N*a,N*b){return a->f>b->f;}};
void show(N*n,string s){if(!n)return;if(!n->l&&!n->r)cout<<n->ch<<' '<<(s.empty()?"0":s)<<'\\n';show(n->l,s+"0");show(n->r,s+"1");}
int main(){priority_queue<N*,vector<N*>,C>q;for(auto [c,f]:vector<pair<char,int>>{{'A',5},{'B',2},{'C',1},{'D',1}})q.push(new N{c,f,nullptr,nullptr});while(q.size()>1){N*a=q.top();q.pop();N*b=q.top();q.pop();q.push(new N{'#',a->f+b->f,a,b});}show(q.top(),"");}
```

**Check:** Run the supplied example and compare it with a hand calculation. Then test the smallest legal input and a case where the optimal/expected answer is not the greedy-looking first choice.

## References

- [Princeton Algorithms: Data Compression](https://algs4.cs.princeton.edu/55compression/)
