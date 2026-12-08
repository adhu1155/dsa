# 14 · Basic Sorts (Bubble, Selection, Insertion) — Practice Problems

> **Stage:** 04 Sorting & Searching · **Importance:** 🟢 Low
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

This topic is low priority, so don't spend long on it. Do the tracing exercises to understand the mechanics, write each sort once, then practise **Python's sorting tools** (`key`, tuples, `cmp_to_key`). You'll use those constantly.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | S1 · Trace all three sorts | Easy | Mechanics | [↓](#s1--trace-all-three-sorts) | ⬜ | | |
| 2 | S2 · Stability check | Easy | Stability | [↓](#s2--stability-check) | ⬜ | | |
| 3 | S3 · Count the swaps | Easy | Inversions | [↓](#s3--count-the-swaps) | ⬜ | | |
| 4 | 912 · Sort an Array | Medium | Implement each sort | [LeetCode](https://leetcode.com/problems/sort-an-array/) | ⬜ | | O(n²) sorts will TLE, and that's the lesson |
| 5 | 2418 · Sort the People | Easy | Sort with a key | [LeetCode](https://leetcode.com/problems/sort-the-people/) | ⬜ | | |
| 6 | 2089 · Find Target Indices After Sorting Array | Easy | Sort, then scan | [LeetCode](https://leetcode.com/problems/find-target-indices-after-sorting-array/) | ⬜ | | Then do it without sorting |
| 7 | 976 · Largest Perimeter Triangle | Easy | Sort, then scan | [LeetCode](https://leetcode.com/problems/largest-perimeter-triangle/) | ⬜ | | |
| 8 | 1636 · Sort Array by Increasing Frequency | Easy | Tuple key | [LeetCode](https://leetcode.com/problems/sort-array-by-increasing-frequency/) | ⬜ | | |
| 9 | 147 · Insertion Sort List | Medium | Insertion sort on a linked list | [LeetCode](https://leetcode.com/problems/insertion-sort-list/) | ⬜ | | |
| 10 | 179 · Largest Number | Medium | Custom comparison (`cmp_to_key`) | [LeetCode](https://leetcode.com/problems/largest-number/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### S1 · Trace all three sorts

On paper, sort `[29, 10, 14, 37, 13]` with bubble, selection and insertion sort. Write the array after **each pass**.

<details><summary>Answer</summary>

- **Bubble:** `[10, 14, 29, 13, 37]` → `[10, 14, 13, 29, 37]` → `[10, 13, 14, 29, 37]` → (no swaps, stop)
- **Selection:** `[10, 29, 14, 37, 13]` → `[10, 13, 14, 37, 29]` → `[10, 13, 14, 37, 29]` → `[10, 13, 14, 29, 37]`
- **Insertion:** `[10, 29, 14, 37, 13]` → `[10, 14, 29, 37, 13]` → `[10, 14, 29, 37, 13]` → `[10, 13, 14, 29, 37]`
</details>

### S2 · Stability check

Sort these by number only: `[(3, "a"), (1, "b"), (3, "c"), (1, "d"), (2, "e")]`.
Which of the three basic sorts guarantee the output `[(1,"b"), (1,"d"), (2,"e"), (3,"a"), (3,"c")]`? Find an input where **selection sort** breaks the order of equal items.

<details><summary>Answer</summary>

Bubble and insertion sort are stable, so they always give that output. Selection sort isn't stable. For `[(2,"a"), (2,"b"), (1,"c")]`, its first swap exchanges `(2,"a")` with `(1,"c")`, giving `[(1,"c"), (2,"b"), (2,"a")]`, so `"b"` now comes before `"a"`.
</details>

### S3 · Count the swaps

How many swaps does bubble sort make on `[5, 4, 3, 2, 1]`? On `[1, 2, 3, 5, 4]`? Why is it always equal to the number of **inversions** (pairs i < j with a[i] > a[j])?

<details><summary>Answer</summary>

10 (all 5·4/2 pairs are inverted) and 1. Each adjacent swap fixes **exactly one** inverted pair and creates no new ones, so the total number of swaps equals the number of inversions. Insertion sort's shift count is the same. Merge sort can count inversions in O(n log n) (topic 15).
</details>

---

## Hints (open only when stuck)

<details><summary>6 · Find Target Indices (without sorting)</summary>

Count how many elements are **less than** the target (`less`) and how many **equal** it (`eq`). The answer is `range(less, less + eq)`. That's O(n).
</details>

<details><summary>7 · Largest Perimeter Triangle</summary>

Sort in descending order. The first three consecutive sides `a ≥ b ≥ c` with `b + c > a` give the answer. Checking consecutive triples is enough: if the next two sides can't beat `a`, no smaller pair can.
</details>

<details><summary>8 · Sort Array by Increasing Frequency</summary>

`sorted(nums, key=lambda x: (count[x], -x))`: frequency ascending, then value descending for ties.
</details>

<details><summary>9 · Insertion Sort List</summary>

Use a dummy head for the sorted list. For each node from the input, walk the sorted list from the dummy to find the insertion point, then splice the node in.
</details>

<details><summary>10 · Largest Number</summary>

Compare as strings: `x` goes before `y` if `x + y > y + x`. Sort with `cmp_to_key`, join, and handle all-zero input (return `"0"`, not `"000"`).
</details>
