# 117. Populating Next Right Pointers in Each Node II

- **Difficulty:** Medium
- **Pattern:** Dummy Head Level Traversal (O(1) Space)

## Problem Statement
Given any binary tree (not necessarily perfect), populate each `next` pointer to point to its next right node, or `null` if there is none.

### Example
- **Input:** `root = [1, 2, 3, 4, 5, null, 7]`
- **Output:** `[1, #, 2, 3, #, 4, 5, 7, #]`

## Intuition & Approach
Maintain a `dummy` node to build the next level as a linked list via a `tail` pointer while walking the current level using `curr.next`. Once the level finishes, jump to `curr = dummy.next`.

## Complexity Analysis
- **Time Complexity:** O(N) — every node is visited once.
- **Space Complexity:** O(1) — constant extra pointers, no queue required.
