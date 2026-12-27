# 106. Construct Binary Tree from Inorder and Postorder Traversal

- **Difficulty:** Medium
- **Pattern:** Divide & Conquer / HashMap + DFS

## Problem Statement
Given two integer arrays `inorder` and `postorder` representing the traversals of the same binary tree, construct and return the binary tree.

### Example
- **Input:** `inorder = [9, 3, 15, 20, 7]`, `postorder = [9, 15, 7, 20, 3]`
- **Output:** `[3, 9, 20, null, null, 15, 7]`

## Intuition & Approach
Walking `postorder` from right to left gives roots in reverse order (Root -> Right -> Left). Map `inorder` indices for O(1) splits and crucially construct `root.right` before `root.left`.

## Complexity Analysis
- **Time Complexity:** O(N) — each node is created once with O(1) map lookup.
- **Space Complexity:** O(N) — HashMap plus recursion stack.
