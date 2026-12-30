# 1. Two Sum

[LeetCode problem](https://leetcode.com/problems/two-sum/) · Easy · Array, Hash Table

## Problem

Given an array of integers `nums` and an integer `target`, return the indices of the two numbers that add up to `target`. Each input has exactly one solution, and the same element can't be used twice.

## Idea

For each number, the partner it needs is:

```
complement = target - nums[i]
```

A hash table stores every number seen so far, mapped to its index (`number → index`). That makes "have I already seen the complement?" an O(1) lookup on average, instead of a second loop.

## Algorithm

1. Create an empty hash table.
2. For each index `i`:
   - Compute `complement = target - nums[i]`.
   - If `complement` is in the table, return `{table[complement], i}`.
   - Otherwise, store `table[nums[i]] = i`.
3. If the loop ends without a match, return an empty array.

The lookup happens **before** the insert, so an element is never paired with itself.

## Dry run

`nums = [2, 7, 11, 15]`, `target = 9`

| i | nums[i] | complement | In table? | Action |
|---|---------|------------|-----------|--------|
| 0 | 2 | 7 | No | store `2 → 0` |
| 1 | 7 | 2 | Yes | return `[0, 1]` |

## Complexity

**Time: O(n)** on average. The loop visits each of the `n` elements at most once, and each visit does one lookup and at most one insert, each O(1) on average. So `n × O(1) = O(n)`.

The worst case is O(n²): if many keys collide in `unordered_map`, a single lookup or insert can take O(n).

**Space: O(n).** If the matching pair is found only at the last element, the table holds `n - 1` entries.

## Alternative: brute force

Check every pair with two nested loops. There are `n(n - 1) / 2` pairs, so it takes O(n²) time and O(1) extra space. The hash table spends memory to save time.
