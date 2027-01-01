# Maximum Product Subarray

**Platform:** [takeUforward – Maximum Product Subarray](https://takeuforward.org/practice/dsa/maximum-product-subarray-in-an-array)

## Problem Statement

Given an integer array `nums`, find the contiguous, non-empty subarray with the largest product and return that product.

## Example

**Input**
```python
nums = [2, 3, -2, 4]
```

**Output**
```python
6
```

The subarray `[2, 3]` has the maximum product: `2 * 3 = 6`.

## Approach: Track Maximum and Minimum Products

Tracking only the maximum product is insufficient because multiplying by a negative number can turn a minimum product into a maximum product, or vice versa.

Maintain:

- `current_max`: maximum product of a subarray ending at the current position.
- `current_min`: minimum product of a subarray ending at the current position.
- `max_product`: maximum product found so far.

For each element, consider three possibilities:

1. Start a new subarray with the current element.
2. Multiply it by the previous maximum product.
3. Multiply it by the previous minimum product.

Update both the current maximum and minimum using these possibilities. Store the previous values before updating either one, so both calculations use the same previous state.

Considering the current element by itself also handles zeros and allows a new subarray to start after a zero.

## Python Solution

See [`solution.py`](solution.py).

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | `O(n)` | Each element is processed once. |
| Auxiliary Space | `O(1)` | Only a fixed number of variables are maintained. |

## Key Takeaway

For maximum-product subarray problems, track both the maximum and minimum products because negative numbers can reverse their roles.
