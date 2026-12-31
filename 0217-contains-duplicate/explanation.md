# 217. Contains Duplicate (Easy)

## Problem
Given an integer array `nums`, return `true` if any value appears at least twice, otherwise `false`.

## Approach: Hash Set
Keep an `unordered_set` of the values seen so far. For each element:

1. If it is already in the set, it is a duplicate: return `true`.
2. Otherwise, insert it.

If the loop finishes, all elements are distinct: return `false`.

## Dry Run: `nums = [1,2,3,1]`

| i | nums[i] | Set before | Action |
|---|---------|------------|--------|
| 0 | 1 | {} | insert |
| 1 | 2 | {1} | insert |
| 2 | 3 | {1,2} | insert |
| 3 | 1 | {1,2,3} | found, return `true` |

## Complexity
- **Time:** O(n) average. `count` and `insert` are O(1) on average. Worst case is O(n²) if many hashes collide.
- **Space:** O(n), since the set can hold every element.

## Alternatives
| Method | Time | Extra space |
|--------|------|-------------|
| Brute force (compare all pairs) | O(n²) | O(1) |
| Sort, then check neighbours | O(n log n) | O(log n), modifies `nums` |
| Hash set (this solution) | O(n) average | O(n) |
