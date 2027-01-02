# 4 Sum

**Platform:** [takeUforward – Commit45](https://takeuforward.org/commit-45)

## Problem Statement

Given an integer array `nums` and an integer `target`, find all unique quadruplets `[nums[a], nums[b], nums[c], nums[d]]` such that:

- The four indices are distinct.
- `nums[a] + nums[b] + nums[c] + nums[d] == target`.

Return all unique quadruplets without duplicates.

## Example

**Input**
```python
nums = [1, 0, -1, 0, -2, 2]
target = 0
```

**Output**
```python
[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]
```

## Approach: Sorting + Two Nested Loops + Two Pointers

1. Sort the array.
2. Use the first loop to select the first element.
3. Use the second loop to select the second element.
4. Set two pointers after the second selected element: `left` and `right`.
5. Calculate the sum of the four selected values:
   - If the sum is less than the target, increment `left`.
   - If the sum is greater than the target, decrement `right`.
   - If the sum equals the target, record the quadruplet and move both pointers.
6. Skip repeated values at each selection and pointer position to avoid duplicate quadruplets.

Use a sufficiently wide integer type in languages where integer overflow is possible. Python integers handle large values automatically.

## Python Solution

See [`solution.py`](solution.py).

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | `O(n³)` | Two nested loops are combined with a linear two-pointer scan. Sorting takes `O(n log n)`. |
| Auxiliary Space | `O(1)` | The search uses a fixed number of pointers, excluding sorting implementation details and the output. |

## Key Takeaway

The 4 Sum problem extends the 3 Sum two-pointer technique by fixing two elements before searching for the remaining pair.
