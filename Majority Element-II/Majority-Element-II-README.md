# Majority Element-II

**Platform:** [takeUforward – Majority Element-II](https://takeuforward.org/practice/dsa/majority-element-ii)

## Problem Statement

Given an integer array `nums` of size `n`, return all elements that appear more than `n / 3` times.

There can be at most two such elements.

## Example

**Input**
```python
nums = [1, 2, 1, 1, 3, 2, 2]
```

**Output**
```python
[1, 2]
```

Both `1` and `2` appear 3 times, which is more than `7 / 3`.

## Approach: Extended Boyer-Moore Voting Algorithm

Since at most two elements can appear more than `n / 3` times, maintain two candidate values and two counters.

During the first pass:

1. If the current element matches the first candidate, increment its counter.
2. Otherwise, if it matches the second candidate, increment that counter.
3. If the first counter is zero, assign the current element to the first candidate.
4. Otherwise, if the second counter is zero, assign it to the second candidate.
5. If neither candidate matches and both counters are non-zero, decrement both counters.

The candidates are only potential answers. Make a second pass to count their actual occurrences and include only those whose frequency is greater than `n / 3`.

## Python Solution

See [`solution.py`](solution.py).

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | `O(n)` | Two traversals of the array. |
| Auxiliary Space | `O(1)` | A fixed number of variables, excluding the output. |

## Key Takeaway

For elements appearing more than `n / k` times, there can be at most `k - 1` valid candidates.
