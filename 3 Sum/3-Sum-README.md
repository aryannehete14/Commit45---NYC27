# 3 Sum

**Platform:** [takeUforward – Commit45](https://takeuforward.org/commit-45)

## Problem Statement

Given an integer array `nums`, find all unique triplets `[nums[i], nums[j], nums[k]]` such that:

- The three indices are distinct.
- `nums[i] + nums[j] + nums[k] == 0`.

Return all unique triplets. The answer must not contain duplicate triplets.

## Example

**Input**
```python
nums = [-1, 0, 1, 2, -1, -4]
```

**Output**
```python
[[-1, -1, 2], [-1, 0, 1]]
```

## Approach: Sorting + Two Pointers

1. Sort the array.
2. Iterate through the array, fixing one element at index `i`.
3. Skip `i` if it has the same value as the previous element, to avoid duplicate triplets.
4. Set two pointers: `left = i + 1` and `right = len(nums) - 1`.
5. Calculate the sum of the three values:
   - If the sum is less than zero, increment `left`.
   - If the sum is greater than zero, decrement `right`.
   - If the sum is zero, record the triplet and move both pointers.
6. After finding a triplet, skip repeated values at both pointers to prevent duplicates.

## Python Solution

See [`solution.py`](solution.py).

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | `O(n²)` | Sorting takes `O(n log n)` and the two-pointer search takes `O(n²)`. |
| Auxiliary Space | `O(1)` | The two-pointer search uses constant extra space, excluding sorting implementation details and the output. |

## Key Takeaway

Sorting the array makes it possible to use two pointers efficiently and skip duplicate values while finding unique triplets.
