# 114. Flatten Binary Tree to Linked List

- **Difficulty:** Medium
- **Pattern:** Morris Traversal / In-Place Pointer Rewiring

## Problem Statement
Given the `root` of a binary tree, flatten it in-place into a linked list in pre-order traversal order using `right` pointers (with all `left` pointers set to `null`).

### Example
- **Input:** `root = [1, 2, 5, 3, 4, null, 6]`
- **Output:** `[1, null, 2, null, 3, null, 4, null, 5, null, 6]`

## Intuition & Approach
For each node `curr` with a left child, find the rightmost node (`pred`) of its left subtree. Attach `curr.right` to `pred.right`, move `curr.left` to `curr.right`, and null out `curr.left`. Advance `curr = curr.right` until done—no recursion or stack needed.

## Complexity Analysis
- **Time Complexity:** O(N) — each edge is traversed at most twice.
- **Space Complexity:** O(1) — completely in-place pointer rewiring.
