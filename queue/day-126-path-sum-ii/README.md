# 113. Path Sum II

- **Difficulty:** Medium
- **Pattern:** Depth-First Search (DFS) / Backtracking

## Problem Statement
Given the `root` of a binary tree and an integer `targetSum`, return all root-to-leaf paths where the sum of the node values equals `targetSum`.

### Example
- **Input:** `root = [5, 4, 8, 11, null, 13, 4, 7, 2, null, null, 5, 1]`, `targetSum = 22`
- **Output:** `[[5, 4, 11, 2], [5, 8, 4, 5]]`

## Intuition & Approach
Traverse via DFS while maintaining a single mutable `path` list and `remaining` sum. When reaching a leaf where `remaining == node.val`, snapshot a copy (`new ArrayList<>(path)`). Backtrack by removing the last element before returning.

## Complexity Analysis
- **Time Complexity:** O(N^2) worst case — copying valid paths of length up to N.
- **Space Complexity:** O(H) auxiliary space for recursion stack and current path.
