# 109. Convert Sorted List to Binary Search Tree

- **Difficulty:** Medium
- **Pattern:** Fast & Slow Pointers / Divide & Conquer

## Problem Statement
Given the `head` of a singly linked list sorted in ascending order, convert it into a height-balanced binary search tree.

### Example
- **Input:** `head = [-10, -3, 0, 5, 9]`
- **Output:** `[0, -3, 9, -10, null, 5]`

## Intuition & Approach
Use fast and slow pointers within `[head, tail)` to locate the middle node without mutating the linked list. Make the middle node the root, then recursively build the left half `[head, slow)` and right half `[slow.next, tail)`.

## Complexity Analysis
- **Time Complexity:** O(N log N) — finding the midpoint takes O(N) per level across O(log N) levels.
- **Space Complexity:** O(log N) — recursion stack depth for a balanced tree.
