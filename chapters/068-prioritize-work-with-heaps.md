# Chapter 068 - Prioritize Work with Heaps

## What you will learn

A heap is a complete binary tree that keeps the highest-priority value at its root. Heaps support priority queues, scheduling, top-k queries, and heap sort.

## Heap rules

A max-heap keeps each parent greater than or equal to its children, so its largest value is at the root. A min-heap keeps each parent less than or equal to its children, so its smallest value is at the root. A heap is not fully sorted; only the parent-child rule is guaranteed.

A binary heap is commonly stored in an array. At zero-based index i, the parent is (i - 1) / 2, the left child is 2i + 1, and the right child is 2i + 2. Completeness keeps the height logarithmic. Root lookup is O(1); insertion and root removal are O(log n). Bottom-up heap construction is O(n).

## Worked trace

Insert 4, 10, 3, 5, 1 into a max-heap. After inserting 4 and then 10, swap 10 above 4. Insert 3 without a swap. Insert 5 and swap it above 4. Insert 1 without a swap. One valid heap array is [10, 5, 3, 4, 1]. The array is not sorted; it simply satisfies the heap rule.

## Implement a max-heap

~~~cpp
#include <iostream>
#include <vector>
#include <stdexcept>
using namespace std;

class MaxHeap {
    vector<int> data;
    void siftDown(size_t i) {
        while (true) {
            size_t largest = i, left = 2 * i + 1, right = 2 * i + 2;
            if (left < data.size() && data[left] > data[largest]) largest = left;
            if (right < data.size() && data[right] > data[largest]) largest = right;
            if (largest == i) break;
            swap(data[i], data[largest]);
            i = largest;
        }
    }
public:
    bool empty() const { return data.empty(); }
    int top() const {
        if (empty()) throw runtime_error("heap is empty");
        return data[0];
    }
    void push(int value) {
        data.push_back(value);
        size_t i = data.size() - 1;
        while (i > 0) {
            size_t parent = (i - 1) / 2;
            if (data[parent] >= data[i]) break;
            swap(data[parent], data[i]);
            i = parent;
        }
    }
    void pop() {
        if (empty()) throw runtime_error("heap is empty");
        data[0] = data.back();
        data.pop_back();
        if (!empty()) siftDown(0);
    }
};

int main() {
    MaxHeap jobs;
    for (int p : {3, 8, 2, 10}) jobs.push(p);
    while (!jobs.empty()) {
        cout << jobs.top() << ' '; // 10 8 3 2
        jobs.pop();
    }
}
~~~

Insertion appends at the end and moves the value upward while it outranks its parent. Removal moves the final item to the root and sifts it downward until the heap rule is restored.

## Standard priority queue

~~~cpp
#include <iostream>
#include <queue>
#include <vector>
#include <functional>
using namespace std;

int main() {
    priority_queue<int> maxHeap;
    maxHeap.push(4); maxHeap.push(9); maxHeap.push(1);
    cout << maxHeap.top() << '\\n'; // 9

    priority_queue<int, vector<int>, greater<int>> minHeap;
    minHeap.push(4); minHeap.push(9); minHeap.push(1);
    cout << minHeap.top() << '\\n'; // 1
}
~~~

Prefer the standard container adapter in regular programs. The default is a max-heap; greater<int> changes it to a min-heap. Always check that the queue is nonempty before calling top or pop.

## Heap sort

Heap sort builds a max-heap, repeatedly moves its root to the end, and restores the heap over the remaining prefix. It runs in O(n log n), uses O(1) extra array space, and is not stable.

~~~cpp
#include <iostream>
#include <vector>
using namespace std;

void siftDown(vector<int>& a, int size, int root) {
    while (true) {
        int largest = root, left = 2 * root + 1, right = left + 1;
        if (left < size && a[left] > a[largest]) largest = left;
        if (right < size && a[right] > a[largest]) largest = right;
        if (largest == root) return;
        swap(a[root], a[largest]);
        root = largest;
    }
}
void heapSort(vector<int>& a) {
    int n = static_cast<int>(a.size());
    for (int i = n / 2 - 1; i >= 0; --i) siftDown(a, n, i);
    for (int end = n - 1; end > 0; --end) {
        swap(a[0], a[end]);
        siftDown(a, end, 0);
    }
}
int main() {
    vector<int> values{7, 2, 9, 2, -1};
    heapSort(values);
    for (int x : values) cout << x << ' '; // -1 2 2 7 9
}
~~~

## Where heaps are useful

- Pick the next most urgent task from a changing set.
- Keep only the largest or smallest k values while scanning input.
- Merge several sorted sequences by repeatedly taking the smallest head.
- Support Dijkstra's shortest-path algorithm.
- Track a running median with one max-heap and one min-heap.

## Common mistakes

- Assuming the heap array is sorted.
- Selecting the wrong comparator and reversing priority.
- Reading or removing from an empty heap.
- Forgetting duplicates are allowed.
- Assuming repeated insertion is the same cost as bottom-up heap construction: repeated insertion is O(n log n), while bottom-up construction is O(n).

## Exercises - solved

1. A max-heap array is [20, 12, 18, 4, 7, 9]. What is guaranteed?  
   **Answer:** 20 is at the root and each parent is at least its children. The other elements are not globally sorted.

2. What is the cost of inserting into a heap of n items?  
   **Answer:** O(log n), since the new item can rise no higher than the heap height.

3. When is a min-heap appropriate?  
   **Answer:** When the smallest pending item must be selected quickly, such as the next event by timestamp.

## Coding challenge - solved

**Task:** Return the k largest values in descending order without sorting all input.

Keep a min-heap with at most k items. Its root is the smallest kept value, so a larger new value can replace it.

~~~cpp
#include <algorithm>
#include <queue>
#include <vector>
using namespace std;

vector<int> kLargest(const vector<int>& values, int k) {
    if (k <= 0) return {};
    priority_queue<int, vector<int>, greater<int>> kept;
    for (int value : values) {
        kept.push(value);
        if (static_cast<int>(kept.size()) > k) kept.pop();
    }
    vector<int> answer;
    while (!kept.empty()) {
        answer.push_back(kept.top());
        kept.pop();
    }
    reverse(answer.begin(), answer.end());
    return answer;
}
~~~

For [5, 1, 9, 3, 7] and k = 3, the answer is [9, 7, 5]. Time is O(n log k), extra space is O(k).

## Complexity summary

| Operation | Complexity |
|---|---:|
| Read root | O(1) |
| Insert or remove root | O(log n) |
| Build heap bottom-up | O(n) |
| Heap sort | O(n log n) time, O(1) extra array space |

## References

- [Princeton Algorithms: Priority Queues](https://algs4.cs.princeton.edu/24pq/)
