# 116. Populating Next Right Pointers in Each Node

- **Difficulty:** Medium
- **Pattern:** Level-by-Level Pointer Traversal (O(1) Space)

## Problem Statement
Given a perfect binary tree, populate each `next` pointer to point to its next right node, or `null` if there is none.

## Intuition & Approach
Use the already-connected `next` pointers on the current level to wire up the next level without a queue: link `curr.left.next = curr.right`, and if `curr.next != null`, bridge across subtrees with `curr.right.next = curr.next.left`.

## Complexity Analysis
- **Time Complexity:** O(N) — every node is visited once.
- **Space Complexity:** O(1) — only pointer variables used.
