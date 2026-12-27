# 107. Binary Tree Level Order Traversal II

- **Difficulty:** Medium
- **Pattern:** Breadth-First Search (BFS) / LinkedList

## Problem Statement
Given the `root` of a binary tree, return the bottom-up level order traversal of its nodes' values (from left to right, level by level from leaf to root).

### Example
- **Input:** `root = [3, 9, 20, null, null, 15, 7]`
- **Output:** `[[15, 7], [9, 20], [3]]`

## Intuition & Approach
Perform standard top-down BFS using a queue, and prepend each completed level to a `LinkedList` via `res.addFirst(level)` in O(1) time.

## Complexity Analysis
- **Time Complexity:** O(N) — every node is visited once.
- **Space Complexity:** O(N) — queue and result list storage.
