# Sort an Array of 0s, 1s and 2s

**Platform:** [takeUforward – Commit45](https://takeuforward.org/commit-45)

## Problem Statement

Given an array containing only `0`, `1`, and `2`, sort the array in non-decreasing order.

The goal is to perform the sorting without using a built-in sorting function.

## Example

**Input**
```python
nums = [2, 0, 2, 1, 1, 0]
```

**Output**
```python
[0, 0, 1, 1, 2, 2]
```

## Approach: Dutch National Flag Algorithm

Use three pointers to divide the array into three regions:

- `low`: boundary of the region containing `0`s.
- `mid`: current element being examined.
- `high`: boundary of the region containing `2`s.

Initially, `low` and `mid` are set to `0`, while `high` is set to the last index.

For each element at `mid`:

1. If it is `0`, swap it with `nums[low]`, then increment both `low` and `mid`.
2. If it is `1`, it is already in the correct region, so increment `mid`.
3. If it is `2`, swap it with `nums[high]` and decrement `high`. Do not increment `mid`, because the swapped-in element has not yet been checked.

Continue until `mid` passes `high`.

## Python Solution

See [`solution.py`](solution.py).

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | `O(n)` | Each element is examined at most once. |
| Auxiliary Space | `O(1)` | Sorting is performed in-place using three pointers. |

## Key Takeaway

The Dutch National Flag Algorithm sorts an array of three distinct values in one pass without using extra storage.
