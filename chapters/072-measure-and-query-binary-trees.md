# Chapter 072 - Measure and Query Binary Trees

## Level-order traversal

Depth-first traversals visit down a branch before returning. Level-order traversal visits nodes by distance from the root and uses a queue. It is breadth-first search applied to a tree.

~~~cpp
#include <queue>
#include <vector>
using namespace std;

struct Node {
    int value;
    Node* left = nullptr;
    Node* right = nullptr;
};
vector<vector<int>> levels(Node* root) {
    vector<vector<int>> result;
    if (!root) return result;
    queue<Node*> q;
    q.push(root);
    while (!q.empty()) {
        int count = static_cast<int>(q.size());
        vector<int> row;
        while (count--) {
            Node* node = q.front(); q.pop();
            row.push_back(node->value);
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        result.push_back(row);
    }
    return result;
}
~~~

For a root 8 with children 3 and 10, levels are [8], then [3, 10]. Time is O(n), and the queue can hold O(w) nodes where w is the maximum tree width.

## Height and diameter

This chapter measures height in nodes: an empty tree has height 0 and a leaf has height 1. The diameter is the number of edges on the longest path between any two nodes. The longest path may pass through a node that is not the root.

A naive diameter algorithm recomputes subtree heights repeatedly and can take O(n^2). Return height and update the best diameter in the same postorder traversal for O(n).

~~~cpp
#include <algorithm>
using namespace std;

int diameterEdges(Node* root, int& best) {
    if (!root) return 0;
    int leftHeight = diameterEdges(root->left, best);
    int rightHeight = diameterEdges(root->right, best);
    best = max(best, leftHeight + rightHeight);
    return 1 + max(leftHeight, rightHeight);
}
int diameter(Node* root) {
    int best = 0;
    diameterEdges(root, best);
    return best;
}
~~~

At each node, the path through that node uses leftHeight + rightHeight edges. The function returns the height needed by its parent.

## Lowest common ancestor

The lowest common ancestor (LCA) of two nodes is their deepest shared ancestor. In a general binary tree, a recursive search returns a target when found, otherwise combines results from both sides.

~~~cpp
Node* lca(Node* root, Node* a, Node* b) {
    if (!root || root == a || root == b) return root;
    Node* left = lca(root->left, a, b);
    Node* right = lca(root->right, a, b);
    if (left && right) return root;
    return left ? left : right;
}
~~~

This assumes both target pointers exist in the tree. If that is not guaranteed, track whether both were found before reporting an answer. The traversal takes O(n) time and O(h) call-stack space, where h is tree height.

For a binary search tree, LCA can be found by comparing key values: move left if both keys are smaller, right if both are larger; otherwise the current node is the split point.

## Worked example

Consider a tree with root 1, left child 2, right child 3, and node 2 having children 4 and 5. Its level order is [[1], [2, 3], [4, 5]]. Height is 3 nodes. The diameter is 3 edges, along 4 -> 2 -> 1 -> 3. The LCA of 4 and 5 is 2; the LCA of 4 and 3 is 1.

## Exercises - solved

1. How is the height convention in this chapter defined?  
   **Answer:** By number of nodes on the longest root-to-leaf path; an empty tree has height 0.

2. Why can the diameter pass through a node other than the root?  
   **Answer:** The longest path may connect two leaves located inside one subtree. Checking every node as the path's turning point finds it.

3. What data structure naturally supports level-order traversal?  
   **Answer:** A FIFO queue, which processes earlier levels before later ones.

## Coding challenge - solved

**Task:** Return the number of nodes at each level for a binary tree.

~~~cpp
#include <queue>
#include <vector>
using namespace std;
struct Node { int value; Node* left = nullptr; Node* right = nullptr; };

vector<int> countPerLevel(Node* root) {
    vector<int> counts;
    if (!root) return counts;
    queue<Node*> q;
    q.push(root);
    while (!q.empty()) {
        int width = static_cast<int>(q.size());
        counts.push_back(width);
        while (width--) {
            Node* node = q.front(); q.pop();
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    return counts;
}
~~~

For the worked tree, the result is [1, 2, 2]. Time is O(n); auxiliary queue space is O(w).

## Complexity summary

| Operation | Time | Extra space |
|---|---:|---:|
| Level-order traversal | O(n) | O(w) |
| Height and diameter together | O(n) | O(h) recursion |
| General binary-tree LCA | O(n) | O(h) recursion |

## References

- [Princeton Algorithms: Binary Search Trees](https://algs4.cs.princeton.edu/32bst/)
