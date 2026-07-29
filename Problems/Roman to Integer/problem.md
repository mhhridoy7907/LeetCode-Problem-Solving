# 13. Roman to Integer

**Difficulty:** Easy
**Topics:** Hash Table, Math, String
**Companies:** —

## Problem

Roman numerals are represented by seven different symbols:

| Symbol | Value |
| ------ | ----: |
| I      |     1 |
| V      |     5 |
| X      |    10 |
| L      |    50 |
| C      |   100 |
| D      |   500 |
| M      |  1000 |

For example:

* `2` is written as `II`, which is simply `1 + 1`.
* `12` is written as `XII`, which is `10 + 1 + 1`.
* `27` is written as `XXVII`, which is `10 + 10 + 5 + 1 + 1`.

Roman numerals are usually written from largest to smallest value from left to right.

However, there are cases where a smaller numeral appears before a larger numeral, indicating subtraction.

For example:

* `IV = 4` because `5 - 1 = 4`
* `IX = 9` because `10 - 1 = 9`

There are six instances where subtraction is used:

* `I` can be placed before `V` and `X` to make `4` and `9`.
* `X` can be placed before `L` and `C` to make `40` and `90`.
* `C` can be placed before `D` and `M` to make `400` and `900`.

Given a Roman numeral, convert it to an integer.

## Examples

### Example 1

**Input:**

```text
s = "III"
```

**Output:**

```text
3
```

**Explanation:**

`III = 1 + 1 + 1 = 3`.

---

### Example 2

**Input:**

```text
s = "LVIII"
```

**Output:**

```text
58
```

**Explanation:**

`L = 50`, `V = 5`, and `III = 3`.

Therefore:

`LVIII = 50 + 5 + 3 = 58`.

---

### Example 3

**Input:**

```text
s = "MCMXCIV"
```

**Output:**

```text
1994
```

**Explanation:**

`M = 1000`, `CM = 900`, `XC = 90`, and `IV = 4`.

Therefore:

`MCMXCIV = 1000 + 900 + 90 + 4 = 1994`.

## Constraints

* `1 <= s.length <= 15`
* `s` contains only the characters `('I', 'V', 'X', 'L', 'C', 'D', 'M')`.
* `s` is guaranteed to be a valid Roman numeral in the range `[1, 3999]`.
