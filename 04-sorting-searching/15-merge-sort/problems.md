# 15 · Merge Sort — Practice Problems

> **Stage:** 04 Sorting & Searching · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Make sure you can write `merge` and `merge_sort` **from memory** first, then move on to the merge-and-count problems.
Merge Sorted Array (topic 03) and Merge Two Sorted Lists (topic 06) are the merge step on its own. Redo them quickly if you're rusty.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | M1 · Trace merge sort | Easy | Mechanics | [↓](#m1--trace-merge-sort) | ⬜ | | |
| 2 | 912 · Sort an Array | Medium | Full merge sort | [LeetCode](https://leetcode.com/problems/sort-an-array/) | ⬜ | | Should pass, unlike O(n²) sorts |
| 3 | 148 · Sort List | Medium | Merge sort on a linked list | [LeetCode](https://leetcode.com/problems/sort-list/) | ⬜ | | |
| 4 | 56 · Merge Intervals | Medium | Sort by start, then merge | [LeetCode](https://leetcode.com/problems/merge-intervals/) | ⬜ | | Very common in interviews |
| 5 | 977 · Squares of a Sorted Array | Easy | Merge two sorted halves | [LeetCode](https://leetcode.com/problems/squares-of-a-sorted-array/) | ⬜ | | Also in topic 09, now see it as a merge |
| 6 | M2 · Count inversions | Medium | Merge-and-count | [↓](#m2--count-inversions) | ⬜ | | |
| 7 | 23 · Merge k Sorted Lists | Hard | Pairwise k-way merge | [LeetCode](https://leetcode.com/problems/merge-k-sorted-lists/) | ⬜ | | Divide & conquer version (heap version in topic 23) |
| 8 | 315 · Count of Smaller Numbers After Self | Hard | Merge-and-count with indices | [LeetCode](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | ⬜ | | |
| 9 | 493 · Reverse Pairs | Hard | Merge-and-count (count before merging) | [LeetCode](https://leetcode.com/problems/reverse-pairs/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### M1 · Trace merge sort

Draw the full split/merge tree for `[8, 3, 5, 1, 9, 2]`. How many levels does it have? How many element comparisons happen in the final merge?

<details><summary>Answer</summary>

Splits: `[8,3,5] [1,9,2]` → `[8] [3,5]`, `[1] [9,2]` → single elements.
Merges: `[3,5]`, `[2,9]` → `[3,5,8]`, `[1,2,9]` → `[1,2,3,5,8,9]`.
There are 3 levels of merging (⌈log₂ 6⌉ = 3). The final merge compares 3 vs 1, 3 vs 2, 3 vs 9, 5 vs 9 and 8 vs 9, which is **5 comparisons**, before appending the leftover 9.
</details>

### M2 · Count inversions

Write `count_inversions(nums)` in O(n log n) using merge sort. Check it against the O(n²) double loop on 100 random arrays.
Expected: `[2, 4, 1, 3, 5]` → 3, `[5, 4, 3, 2, 1]` → 10, `[1, 2, 3]` → 0.

---

## Hints (open only when stuck)

<details><summary>3 · Sort List</summary>

Find the middle with `slow = head, fast = head.next`, cut the list there, sort both halves recursively, and merge them with a dummy head. For a true O(1)-space solution, do bottom-up merges of width 1, 2, 4, …
</details>

<details><summary>4 · Merge Intervals</summary>

Sort by start. Walk through the intervals: if the current one starts at or before the end of the last merged interval, extend that end (`max`). Otherwise start a new interval.
</details>

<details><summary>7 · Merge k Sorted Lists</summary>

Merge the lists in pairs (0+1, 2+3, …) and repeat until one remains. That's log k rounds of O(N) each, so O(N log k) in total. Merging one at a time into an accumulator is O(N·k).
</details>

<details><summary>8 · Count of Smaller Numbers After Self</summary>

Merge sort **indices** by value. During the merge, when you take a left element, add the number of right elements already taken (they're smaller and come after it) to `count[left_index]`.
</details>

<details><summary>9 · Reverse Pairs</summary>

Before merging two sorted halves, count the pairs with `left[i] > 2 * right[j]` using a second pointer that only moves forward. Then do a normal merge.
</details>
