# 03 · Arrays / Dynamic Arrays — Practice Problems

> **Stage:** 01 Foundations · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Work through these roughly in order: the Easy ones build the basic moves, and the Medium ones combine them.
For each problem, say the **time and space complexity** of your solution before checking any hints.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 1929 · Concatenation of Array | Easy | Basics / building a list | [LeetCode](https://leetcode.com/problems/concatenation-of-array/) | ⬜ | | |
| 2 | 1480 · Running Sum of 1d Array | Easy | Running state | [LeetCode](https://leetcode.com/problems/running-sum-of-1d-array/) | ⬜ | | |
| 3 | 1672 · Richest Customer Wealth | Easy | 2D traversal | [LeetCode](https://leetcode.com/problems/richest-customer-wealth/) | ⬜ | | |
| 4 | 27 · Remove Element | Easy | Write index (in place) | [LeetCode](https://leetcode.com/problems/remove-element/) | ⬜ | | |
| 5 | 26 · Remove Duplicates from Sorted Array | Easy | Write index (in place) | [LeetCode](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | ⬜ | | |
| 6 | 283 · Move Zeroes | Easy | Write index + swap | [LeetCode](https://leetcode.com/problems/move-zeroes/) | ⬜ | | |
| 7 | 88 · Merge Sorted Array | Easy | Merge from the back | [LeetCode](https://leetcode.com/problems/merge-sorted-array/) | ⬜ | | |
| 8 | 121 · Best Time to Buy and Sell Stock | Easy | Running min | [LeetCode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | ⬜ | | |
| 9 | 448 · Find All Numbers Disappeared in an Array | Easy | Index as hash | [LeetCode](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) | ⬜ | | Try O(1) extra space |
| 10 | 189 · Rotate Array | Medium | Reverse trick | [LeetCode](https://leetcode.com/problems/rotate-array/) | ⬜ | | |
| 11 | 53 · Maximum Subarray | Medium | Kadane's algorithm | [LeetCode](https://leetcode.com/problems/maximum-subarray/) | ⬜ | | |
| 12 | 238 · Product of Array Except Self | Medium | Prefix / suffix | [LeetCode](https://leetcode.com/problems/product-of-array-except-self/) | ⬜ | | No division allowed |
| 13 | 48 · Rotate Image | Medium | Transpose + reverse | [LeetCode](https://leetcode.com/problems/rotate-image/) | ⬜ | | |
| 14 | 54 · Spiral Matrix | Medium | Layer-by-layer boundaries | [LeetCode](https://leetcode.com/problems/spiral-matrix/) | ⬜ | | |
| 15 | 73 · Set Matrix Zeroes | Medium | Use first row/col as markers | [LeetCode](https://leetcode.com/problems/set-matrix-zeroes/) | ⬜ | | Try O(1) extra space |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>7 · Merge Sorted Array</summary>

Filling from the front overwrites values in `nums1`. Fill from the **back**: compare the largest remaining elements of both arrays and place the bigger one at the end.
</details>

<details><summary>9 · Find All Numbers Disappeared</summary>

Values are in `1..n`. For each value `v`, mark index `abs(v) - 1` by making that element negative. Use `abs(v)`, because the value may already have been negated. Afterwards, if index `i` is still positive, the number `i + 1` is missing.
</details>

<details><summary>10 · Rotate Array</summary>

Reverse the whole array, then reverse the first `k`, then reverse the rest. Remember `k %= n`.
</details>

<details><summary>12 · Product of Array Except Self</summary>

`answer[i]` = (product of everything to the left) × (product of everything to the right). Do one left-to-right pass and one right-to-left pass.
</details>

<details><summary>14 · Spiral Matrix</summary>

Keep four boundaries: `top`, `bottom`, `left`, `right`. Walk right, down, left, up, shrinking a boundary after each side. Check the boundaries before the left and up walks.
</details>

<details><summary>15 · Set Matrix Zeroes</summary>

Use row 0 and column 0 as marker arrays. Remember separately whether row 0 or column 0 originally contained a zero.
</details>
