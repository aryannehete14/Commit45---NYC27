# Kadane's Algorithm

**Platform:** [takeUforward – Kadane's Algorithm](https://takeuforward.org/practice/dsa/kadanes-algorithm)

## Problem Statement

Given an integer array `nums`, find the contiguous, non-empty subarray with the largest sum and return that sum.

## Example

**Input**
```python
nums = [2, 3, 5, -2, 7, -4]
```

**Output**
```python
15
```

The subarray `[2, 3, 5, -2, 7]` has a sum of `15`.

## Approach: Kadane's Algorithm

At each element, decide whether to:

- Extend the previous subarray by adding the current element.
- Start a new subarray from the current element.

Maintain:
- `current_sum`: maximum subarray sum ending at the current index.
- `max_sum`: maximum subarray sum found so far.

For each element, update `current_sum` to the maximum of the element itself and `current_sum + element`. Then update `max_sum`.

Initialize both values using the first element so that arrays containing only negative numbers are handled correctly.

## Python Solution

See [`solution.py`](solution.py).

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | `O(n)` | Each element is processed once. |
| Auxiliary Space | `O(1)` | Only two running values are maintained. |

## Key Takeaway

At every position, choose whether to extend the current subarray or start a new one.
