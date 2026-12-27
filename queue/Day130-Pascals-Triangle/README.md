# 118. Pascal's Triangle

- **Difficulty:** Easy
- **Pattern:** Dynamic Programming / Simulation

## Problem Statement
Given an integer `numRows`, return the first `numRows` of Pascal's triangle, where each interior number is the sum of the two numbers directly above it.

## Intuition & Approach
Build row by row. Every row starts and ends with `1` (for `i > 0`), and each interior element at index `j` is simply `prev.get(j - 1) + prev.get(j)`.

## Complexity Analysis
- **Time Complexity:** O(numRows^2) — total elements generated across all rows.
- **Space Complexity:** O(1) auxiliary space (excluding the returned triangle).
