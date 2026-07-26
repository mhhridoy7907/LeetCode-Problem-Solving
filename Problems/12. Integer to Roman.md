# 12. Integer to Roman

**Difficulty:** Medium
**Topics:** Hash Table, Math, String, Greedy
**LeetCode:** #12

## Problem Description

Seven different symbols represent Roman numerals with the following values:

| Symbol | Value |
| ------ | ----: |
| I      |     1 |
| V      |     5 |
| X      |    10 |
| L      |    50 |
| C      |   100 |
| D      |   500 |
| M      |  1000 |

Given an integer `num`, convert it into its corresponding Roman numeral.

Roman numerals are formed by converting decimal place values from highest to lowest.

The following subtractive forms are used:

* `4 = IV`
* `9 = IX`
* `40 = XL`
* `90 = XC`
* `400 = CD`
* `900 = CM`

Symbols `I`, `X`, `C`, and `M` can be repeated at most three times consecutively. Symbols `V`, `L`, and `D` cannot be repeated.

### Example 1

**Input:**

```text
num = 3749
```

**Output:**

```text
"MMMDCCXLIX"
```

**Explanation:**

```text
3000 = MMM
700  = DCC
40   = XL
9    = IX
```

Therefore:

```text
3749 = MMMDCCXLIX
```

### Example 2

**Input:**

```text
num = 58
```

**Output:**

```text
"LVIII"
```

**Explanation:**

```text
50 = L
8  = VIII
```

Therefore:

```text
58 = LVIII
```

### Example 3

**Input:**

```text
num = 1994
```

**Output:**

```text
"MCMXCIV"
```

**Explanation:**

```text
1000 = M
900  = CM
90   = XC
4    = IV
```

Therefore:

```text
1994 = MCMXCIV
```

## Constraints

* `1 <= num <= 3999`

## Approach

Use a **greedy approach** with the Roman numeral values arranged from largest to smallest.

For each value:

1. Check how many times the current value can be subtracted from `num`.
2. Append the corresponding Roman symbol to the answer.
3. Subtract the value from `num`.
4. Continue until `num` becomes `0`.

Include the special subtractive combinations such as `IV`, `IX`, `XL`, `XC`, `CD`, and `CM`.

## Complexity

* **Time Complexity:** `O(1)` — The input is limited to `1` through `3999`.
* **Space Complexity:** `O(1)` — The output contains a limited number of Roman numeral characters.

## Solution

See the implementation in [`Solution.c`](./Solution.c).
