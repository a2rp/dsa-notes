# Chapter 073 - Search Text with Tries and String Algorithms

## Trie: store shared prefixes

A trie stores strings by characters along paths from a root. It is useful for prefix lookup, autocomplete, and dictionary membership. A terminal marker distinguishes a complete stored word from a prefix of a longer word.

This example accepts lowercase English letters a-z.

~~~cpp
#include <array>
#include <string>
#include <vector>
using namespace std;

struct TrieNode {
    array<int, 26> next;
    bool terminal = false;
    TrieNode() { next.fill(-1); }
};
class Trie {
    vector<TrieNode> nodes{1};
public:
    void insert(const string& word) {
        int node = 0;
        for (char ch : word) {
            int c = ch - 'a';
            if (nodes[node].next[c] == -1) {
                nodes[node].next[c] = static_cast<int>(nodes.size());
                nodes.emplace_back();
            }
            node = nodes[node].next[c];
        }
        nodes[node].terminal = true;
    }
    bool contains(const string& word) const {
        int node = 0;
        for (char ch : word) {
            int c = ch - 'a';
            if (c < 0 || c >= 26 || nodes[node].next[c] == -1) return false;
            node = nodes[node].next[c];
        }
        return nodes[node].terminal;
    }
    bool hasPrefix(const string& prefix) const {
        int node = 0;
        for (char ch : prefix) {
            int c = ch - 'a';
            if (c < 0 || c >= 26 || nodes[node].next[c] == -1) return false;
            node = nodes[node].next[c];
        }
        return true;
    }
};
~~~

If n words contain L total characters, insertion and lookup take O(L) across the processed characters. A trie may use more memory than a hash set because each node reserves child links.

## KMP: avoid rechecking text

Knuth-Morris-Pratt (KMP) searches for a pattern in linear time. Its prefix table records the longest proper prefix that is also a suffix for each pattern prefix. On mismatch, the table tells how far the pattern can shift without rechecking known matches.

~~~cpp
#include <string>
#include <vector>
using namespace std;

vector<int> prefixFunction(const string& pattern) {
    vector<int> pi(pattern.size());
    for (int i = 1; i < static_cast<int>(pattern.size()); ++i) {
        int j = pi[i - 1];
        while (j > 0 && pattern[i] != pattern[j]) j = pi[j - 1];
        if (pattern[i] == pattern[j]) ++j;
        pi[i] = j;
    }
    return pi;
}
vector<int> findAllKmp(const string& text, const string& pattern) {
    vector<int> positions;
    if (pattern.empty()) return positions;
    vector<int> pi = prefixFunction(pattern);
    int j = 0;
    for (int i = 0; i < static_cast<int>(text.size()); ++i) {
        while (j > 0 && text[i] != pattern[j]) j = pi[j - 1];
        if (text[i] == pattern[j]) ++j;
        if (j == static_cast<int>(pattern.size())) {
            positions.push_back(i - j + 1);
            j = pi[j - 1]; // allow overlapping matches
        }
    }
    return positions;
}
~~~

For text "abababa" and pattern "aba", KMP returns positions 0, 2, 4. Complexity is O(n + m) time and O(m) space, where n is text length and m is pattern length.

## Rabin-Karp: compare rolling hashes

Rabin-Karp hashes a pattern and each same-length text window. A rolling hash updates in constant time when the window moves. Hash collisions are possible, so verify matching windows character by character when correctness is essential. With a good hash, expected time is O(n + m); worst-case time can be O(nm) due to collisions and verification.

A basic polynomial rolling hash uses a base and a modulus. Production implementations should use a sufficiently large modulus or two independent hashes to reduce collision risk.

## Choosing a method

- Prefix queries and autocomplete: trie.
- Guaranteed linear single-pattern search: KMP.
- Search many fixed-length candidate windows or compare fingerprints: Rabin-Karp.
- Exact dictionary membership without prefix operations: a hash set may use less memory.

C++ std::string indexes bytes. For multi-byte UTF-8 text, one visible character may occupy multiple bytes; Unicode-aware algorithms must decode code points or grapheme clusters first.

## Exercises - solved

1. If the trie contains "star", is "sta" a word?  
   **Answer:** No, unless its terminal marker was set. It may still be a valid prefix.

2. Why does KMP use the prefix table after a mismatch?  
   **Answer:** It preserves the longest suffix that could still begin a match, avoiding text positions already known to match.

3. Can equal hashes prove two strings are equal?  
   **Answer:** No. A collision can produce equal hashes for different strings. Compare the actual strings when exact equality is required.

## Coding challenge - solved

**Task:** Find all positions where a pattern occurs in a text, including overlapping occurrences.

Use findAllKmp above. For text "aaaaa" and pattern "aa", the answer is [0, 1, 2, 3]. After a match, continue from the prefix-table fallback instead of resetting the pattern index to zero.

## Complexity summary

| Tool | Main operation | Complexity |
|---|---|---:|
| Trie | Insert or test a string | O(length) |
| KMP | Find pattern in text | O(n + m) |
| Rabin-Karp | Expected search | O(n + m), collision-dependent worst case |

## References

- [Princeton Algorithms: Tries](https://algs4.cs.princeton.edu/52trie/)
