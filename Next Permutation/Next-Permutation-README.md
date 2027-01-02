# Next Permutation

**Platform:** [takeUforward – Commit45](https://takeuforward.org/commit-45)

## Problem Statement

Given an array of integers representing a permutation, rearrange it into the next lexicographically greater permutation.

If the current arrangement is already the greatest possible permutation, rearrange it into the lowest possible order (ascending order).

The rearrangement must be done in-place.

## Example

**Input**
```python
nums = [1, 2, 3]
```

**Output**
```python
[1, 3, 2]
```

## Approach: Find the Breakpoint, Swap, and Reverse

The next permutation can be found in three main steps:

1. **Find the breakpoint:** Traverse from right to left and find the first index `i` such that `nums[i] < nums[i + 1]`. This is the position that can be increased.
2. **Find the next larger element:** If a breakpoint exists, traverse from the right and find the first element greater than `nums[i]`. Swap these two elements.
3. **Reverse the suffix:** Reverse the portion of the array after index `i` to make it the smallest possible suffix.

If no breakpoint exists, the entire array is in descending order. Reverse the whole array to obtain the lowest permutation.

## Python Solution

See [`solution.py`](solution.py).

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | `O(n)` | Finding the breakpoint, locating the swap element, and reversing the suffix each take linear time. |
| Auxiliary Space | `O(1)` | The permutation is modified in-place. |

## Key Takeaway

The next permutation is the smallest arrangement that is strictly greater than the current one. Find the rightmost position that can increase, then make the suffix as small as possible.
