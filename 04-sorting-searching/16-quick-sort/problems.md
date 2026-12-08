# 16 · Quick Sort — Practice Problems

> **Stage:** 04 Sorting & Searching · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

The **partition** step is the real skill here. Once you can partition confidently, quicksort and quickselect follow.
Sort Colors (3-way partition) and Sort Array By Parity are in topic 09. Redo them as partition warm-ups.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | Q1 · Trace a Lomuto partition | Easy | Mechanics | [↓](#q1--trace-a-lomuto-partition) | ⬜ | | |
| 2 | Q2 · Build the worst case | Easy | Pivot choice | [↓](#q2--build-the-worst-case) | ⬜ | | |
| 3 | 2161 · Partition Array According to Given Pivot | Medium | Stable 3-way partition | [LeetCode](https://leetcode.com/problems/partition-array-according-to-given-pivot/) | ⬜ | | |
| 4 | 912 · Sort an Array | Medium | Quicksort with a random pivot | [LeetCode](https://leetcode.com/problems/sort-an-array/) | ⬜ | | Fixed pivots may TLE. Use 3-way for duplicates |
| 5 | 215 · Kth Largest Element in an Array | Medium | Quickselect | [LeetCode](https://leetcode.com/problems/kth-largest-element-in-an-array/) | ⬜ | | Very common in interviews |
| 6 | 973 · K Closest Points to Origin | Medium | Quickselect on a key | [LeetCode](https://leetcode.com/problems/k-closest-points-to-origin/) | ⬜ | | |
| 7 | 1985 · Find the Kth Largest Integer in the Array | Medium | Quickselect with a custom compare | [LeetCode](https://leetcode.com/problems/find-the-kth-largest-integer-in-the-array/) | ⬜ | | Numbers are strings |
| 8 | 347 · Top K Frequent Elements | Medium | Quickselect on frequency | [LeetCode](https://leetcode.com/problems/top-k-frequent-elements/) | ⬜ | | Bucket version in topic 05 |
| 9 | 324 · Wiggle Sort II | Medium | Median (quickselect) + placement | [LeetCode](https://leetcode.com/problems/wiggle-sort-ii/) | ⬜ | | Tricky. O(n log n) sorting first is OK |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### Q1 · Trace a Lomuto partition

Partition `[9, 4, 7, 1, 8, 2, 6]` with **Lomuto, using the last element (6) as the pivot**. Write the array after each swap and give the pivot's final index.

<details><summary>Answer</summary>

`i = 0`. j=0: 9 skip. j=1: 4 < 6 → swap a[0], a[1] → `[4, 9, 7, 1, 8, 2, 6]`, i=1. j=2: 7 skip. j=3: 1 < 6 → swap a[1], a[3] → `[4, 1, 7, 9, 8, 2, 6]`, i=2. j=4: 8 skip. j=5: 2 < 6 → swap a[2], a[5] → `[4, 1, 2, 9, 8, 7, 6]`, i=3.
Finally swap the pivot into place: a[3] ↔ a[6] → `[4, 1, 2, 6, 8, 7, 9]`. The pivot's final index is **3**.
</details>

### Q2 · Build the worst case

If quicksort always picks the **last** element as the pivot, what input of size 6 makes it run in O(n²)? How many comparisons does it make? Why does a random pivot fix this?

<details><summary>Answer</summary>

Any already-sorted (or reverse-sorted) array, for example `[1, 2, 3, 4, 5, 6]`. Each partition puts every other element on one side, so the sizes go 6 → 5 → 4 → … and the comparisons total 5 + 4 + 3 + 2 + 1 = **15** = n(n−1)/2.
With a random pivot, no fixed input is bad: the chance of repeatedly picking extreme pivots is tiny, and the expected time is O(n log n) on every input.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · Partition Array According to Given Pivot</summary>

The relative order must be kept, so in-place Lomuto won't do. Collect three lists (`< pivot`, `== pivot`, `> pivot`) in one pass and concatenate them. That's O(n) time and O(n) space.
</details>

<details><summary>5 · Kth Largest Element</summary>

The k-th largest is the element at index `n - k` in sorted order. Run quickselect with a random pivot, recursing into one side only. (Heap alternative: keep a min-heap of size k, covered in topic 23.)
</details>

<details><summary>6 · K Closest Points to Origin</summary>

Quickselect by squared distance `x² + y²` (no square root needed) until the pivot lands at index `k`. The first k points are then the answer, in any order.
</details>

<details><summary>7 · Find the Kth Largest Integer</summary>

The numbers are strings without leading zeros, so compare by `(len(s), s)`. A longer string is a bigger number, and for equal lengths compare lexicographically.
</details>

<details><summary>9 · Wiggle Sort II</summary>

Easy version: sort a copy, then fill the odd indices with the largest half (from the end) and the even indices with the smallest half (also from the end). Filling from the end separates equal medians. The O(n) version uses quickselect for the median plus a 3-way partition with "virtual indexing".
</details>
