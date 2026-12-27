# 103. Binary Tree Zigzag Level Order Traversal

- **Difficulty:** Medium
- **Pattern:** Breadth-First Search (BFS) / Deque

## Problem Statement
Given the `root` of a binary tree, return the zigzag level order traversal of its nodes' values (left to right, then right to left, alternating per level).

### Example
- **Input:** `root = [3, 9, 20, null, null, 15, 7]`
- **Output:** `[[3], [20, 9], [15, 7]]`

## Intuition & Approach
Run standard BFS level by level with a boolean `leftToRight` flag. Use a `LinkedList` for each level: call `addLast` when going left-to-right and `addFirst` when going right-to-left, avoiding an extra reversal pass.

## Complexity Analysis
- **Time Complexity:** O(N) — each node is processed once with O(1) deque insertions.
- **Space Complexity:** O(N) — queue and output lists store all N nodes.
