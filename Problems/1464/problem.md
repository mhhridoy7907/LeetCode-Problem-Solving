# 1464. Maximum Product of Two Elements in an Array

**Difficulty:** Easy
**Topics:** Array
**LeetCode:** 1464

## Problem Description

Given an integer array `nums`, choose two different indices `i` and `j` from the array.

Return the maximum value of:

```text
(nums[i] - 1) * (nums[j] - 1)
```

You must choose two different elements from the array.

## Examples

### Example 1

**Input:**

```text
nums = [3,4,5,2]
```

**Output:**

```text
12
```

**Explanation:**

The maximum value is obtained by choosing `4` and `5`:

```text
(4 - 1) * (5 - 1)
= 3 * 4
= 12
```

### Example 2

**Input:**

```text
nums = [1,5,4,5]
```

**Output:**

```text
16
```

**Explanation:**

Choose the two elements `5` and `5`:

```text
(5 - 1) * (5 - 1)
= 4 * 4
= 16
```

### Example 3

**Input:**

```text
nums = [3,7]
```

**Output:**

```text
12
```

**Explanation:**

There are only two elements:

```text
(3 - 1) * (7 - 1)
= 2 * 6
= 12
```

## Constraints

* `2 <= nums.length <= 500`
* `1 <= nums[i] <= 10^3`

## Approach

To maximize `(nums[i] - 1) * (nums[j] - 1)`, we need to find the **two largest elements** in the array.

Let the largest element be `max1` and the second largest element be `max2`.

Then the answer will be:

```text
(max1 - 1) * (max2 - 1)
```

We can find the two largest elements in a single loop through the array.

## Complexity

* **Time Complexity:** `O(n)`
* **Space Complexity:** `O(1)`
