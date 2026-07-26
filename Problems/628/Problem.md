# LeetCode 628 — Maximum Product of Three Numbers

**Difficulty:** Easy

**Topics:** Array, Sorting

## Problem

Given an integer array `nums`, find three numbers whose product is maximum and return the maximum product.

## Examples

### Example 1

**Input:**

```text
nums = [1,2,3]
```

**Output:**

```text
6
```

### Example 2

**Input:**

```text
nums = [1,2,3,4]
```

**Output:**

```text
24
```

### Example 3

**Input:**

```text
nums = [-1,-2,-3]
```

**Output:**

```text
-6
```

## Constraints

* `3 <= nums.length <= 10^4`
* `-1000 <= nums[i] <= 1000`

## Approach

The maximum product can be obtained in two possible ways:

1. The product of the three largest numbers.
2. The product of the two smallest numbers and the largest number.

This is because multiplying two negative numbers results in a positive number.

Therefore, we calculate both possibilities and return the larger product.

## Complexity

* **Time Complexity:** `O(n)`
* **Space Complexity:** `O(1)`
