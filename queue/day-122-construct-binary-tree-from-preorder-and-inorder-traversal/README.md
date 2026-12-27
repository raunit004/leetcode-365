# 105. Construct Binary Tree from Preorder and Inorder Traversal

- **Difficulty:** Medium
- **Pattern:** Divide & Conquer / HashMap + DFS

## Problem Statement
Given two integer arrays `preorder` and `inorder` representing the traversals of the same binary tree, construct and return the binary tree.

### Example
- **Input:** `preorder = [3, 9, 20, 15, 7]`, `inorder = [9, 3, 15, 20, 7]`
- **Output:** `[3, 9, 20, null, null, 15, 7]`

## Intuition & Approach
The first unused element in `preorder` is always the current subtree's root. Pre-index `inorder` in a `HashMap` for O(1) root lookups so we can split the left (`inStart..mid-1`) and right (`mid+1..inEnd`) subtrees recursively.

## Complexity Analysis
- **Time Complexity:** O(N) — each node is built once with O(1) map lookup.
- **Space Complexity:** O(N) — HashMap storage plus recursion stack.
