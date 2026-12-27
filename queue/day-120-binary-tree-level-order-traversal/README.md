# 102. Binary Tree Level Order Traversal

- **Difficulty:** Medium
- **Pattern:** Breadth-First Search (BFS) / Queue

## Problem Statement
Given the `root` of a binary tree, return the level order traversal of its nodes' values (i.e., from left to right, level by level).

### Example
- **Input:** `root = [3, 9, 20, null, null, 15, 7]`
- **Output:** `[[3], [9, 20], [15, 7]]`

## Intuition & Approach
Use BFS with an `ArrayDeque`. At each iteration, capture `size = queue.size()` to process exactly one level at a time, recording values and enqueuing non-null children for the next level.

## Complexity Analysis
- **Time Complexity:** O(N) — every node is visited once.
- **Space Complexity:** O(N) — queue holds at most one full level (up to N/2 nodes).
