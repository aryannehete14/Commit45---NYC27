# Majority Element-I

**Platform:** [takeUforward – Majority Element-I](https://takeuforward.org/practice/dsa/majority-element-i)

## Problem Statement

Given an integer array `nums` of size `n`, find the element that appears more than `n / 2` times. A majority element appears strictly more than half the time.

## Example

**Input**
```python
nums = [7, 0, 0, 1, 7, 7, 2, 7, 7]
```

**Output**
```python
7
```

## Approach: Boyer-Moore Voting Algorithm

Maintain a `candidate` and a `count`.

1. If `count` is zero, choose the current element as the candidate.
2. If the current element equals the candidate, increment the count.
3. Otherwise, decrement the count.

The majority element occurs more than all other elements combined, so it remains the candidate after the cancellation process.

## Python Solution

See [`solution.py`](solution.py).

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | `O(n)` | One traversal of the array. |
| Auxiliary Space | `O(1)` | Only a candidate and counter are maintained. |

## Key Takeaway

Boyer-Moore Voting finds a majority element in linear time without using a frequency dictionary.
