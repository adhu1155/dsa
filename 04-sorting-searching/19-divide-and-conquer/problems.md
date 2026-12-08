# 19 · Divide & Conquer — Practice Problems

> **Stage:** 04 Sorting & Searching · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

For each problem, write down the three steps: **how you divide**, **what each recursive call returns**, and **how you combine**. Then write the **recurrence** and solve it with the Master Theorem.
Related D&C problems in earlier topics: Pow(x, n) and Different Ways to Add Parentheses (12), Merge k Sorted Lists, Count of Smaller Numbers After Self and Reverse Pairs (15), Kth Largest (16).

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | D1 · Master Theorem drills | Easy | Recurrences | [↓](#d1--master-theorem-drills) | ⬜ | | Do these first |
| 2 | 169 · Majority Element | Easy | Combine summaries | [LeetCode](https://leetcode.com/problems/majority-element/) | ⬜ | | D&C, then Boyer–Moore |
| 3 | 108 · Convert Sorted Array to Binary Search Tree | Easy | Build from the middle | [LeetCode](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) | ⬜ | | A gentle tree preview (topic 20) |
| 4 | 53 · Maximum Subarray | Medium | Left / right / crossing | [LeetCode](https://leetcode.com/problems/maximum-subarray/) | ⬜ | | Solve with D&C (Kadane in topic 03) |
| 5 | 240 · Search a 2D Matrix II | Medium | D&C, or the staircase walk | [LeetCode](https://leetcode.com/problems/search-a-2d-matrix-ii/) | ⬜ | | Compare both |
| 6 | 395 · Longest Substring with At Least K Repeating Characters | Medium | Split on an invalid character | [LeetCode](https://leetcode.com/problems/longest-substring-with-at-least-k-repeating-characters/) | ⬜ | | |
| 7 | 932 · Beautiful Array | Medium | Recursive construction | [LeetCode](https://leetcode.com/problems/beautiful-array/) | ⬜ | | |
| 8 | D2 · Karatsuba multiplication | Medium | 3 sub-problems instead of 4 | [↓](#d2--karatsuba-multiplication) | ⬜ | | |
| 9 | D3 · Closest pair of points | Hard | Left / right / crossing (strip) | [↓](#d3--closest-pair-of-points) | ⬜ | | |
| 10 | 218 · The Skyline Problem | Hard | Merge two skylines | [LeetCode](https://leetcode.com/problems/the-skyline-problem/) | ⬜ | | Heap version in topic 23 |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### D1 · Master Theorem drills

Solve each recurrence with `T(n) = a·T(n/b) + O(nᵈ)`:

1. `T(n) = 2T(n/2) + O(1)`
2. `T(n) = 2T(n/2) + O(n)`
3. `T(n) = 4T(n/2) + O(n)`
4. `T(n) = T(n/2) + O(n)`
5. `T(n) = 3T(n/3) + O(n)`
6. `T(n) = 8T(n/2) + O(n²)`
7. `T(n) = 2T(n/2) + O(n²)`
8. `T(n) = T(n − 1) + O(1)` (careful!)

<details><summary>Answers</summary>

1. log₂2 = 1 > d = 0 → case 1 → **O(n)** (e.g. traversing a balanced tree)
2. 1 = 1 → case 2 → **O(n log n)** (merge sort)
3. log₂4 = 2 > 1 → case 1 → **O(n²)**
4. log₂1 = 0 < 1 → case 3 → **O(n)** (e.g. quickselect's *average* recurrence)
5. log₃3 = 1 = 1 → case 2 → **O(n log n)**
6. log₂8 = 3 > 2 → case 1 → **O(n³)** (naive D&C matrix multiplication)
7. 1 < 2 → case 3 → **O(n²)**
8. **Not the Master form** (it subtracts instead of dividing). Unrolling gives **O(n)**. Similarly, `T(n) = T(n−1) + O(n)` is O(n²).
</details>

### D2 · Karatsuba multiplication

Implement `karatsuba(x, y)` for non-negative integers using **3** recursive multiplications instead of 4:
`x·y = ac·10²ᵐ + ((a+b)(c+d) − ac − bd)·10ᵐ + bd`.
Check it against `x * y` on random 20-digit numbers. Write its recurrence and solve it.

<details><summary>Answer</summary>

`T(n) = 3T(n/2) + O(n)` → log₂3 ≈ 1.585 > 1 → **O(n^1.585)**, versus O(n²) for the schoolbook method. (Python's own big-int multiplication uses Karatsuba for large numbers.)
</details>

### D3 · Closest pair of points

Given n points in a plane, find the smallest distance between any two of them, faster than the O(n²) brute force.
Steps: sort by x → split at the middle x → recurse on both halves to get `d` → check only the points within `d` of the dividing line, sorted by y, where each point needs to look at only a few neighbours.
Check your answer against the brute force on random point sets.

---

## Hints (open only when stuck)

<details><summary>2 · Majority Element</summary>

D&C: get the majority of each half. If they agree, that's the answer. Otherwise count both candidates over the whole range and return the bigger one, which is O(n log n). Then learn Boyer–Moore voting: O(n) time, O(1) space.
</details>

<details><summary>3 · Convert Sorted Array to BST</summary>

The middle element becomes the root. Recursively build the left subtree from the left half and the right subtree from the right half. The tree is balanced automatically.
</details>

<details><summary>4 · Maximum Subarray (D&C)</summary>

The answer is the best of: the best in the left half, the best in the right half, or the best sum **crossing the middle** (the best suffix of the left half plus the best prefix of the right half).
</details>

<details><summary>5 · Search a 2D Matrix II</summary>

**Staircase:** start at the top-right corner. If it's bigger than the target, move left. If it's smaller, move down. That's O(m + n). D&C version: compare the target with the centre and discard one quadrant, which is slower in practice.
</details>

<details><summary>6 · Longest Substring with At Least K Repeating</summary>

Any character that appears fewer than k times in the whole string can't be part of a valid substring. Split the string on such characters and recurse on each piece. If no character is invalid, the whole string is the answer.
</details>

<details><summary>7 · Beautiful Array</summary>

If `A` is beautiful, so are `2·A − 1` (all odd) and `2·A` (all even), and **odds followed by evens** is beautiful, because an odd plus an even is never equal to twice something. Build n from `(n+1)//2` odds and `n//2` evens.
</details>

<details><summary>10 · The Skyline Problem</summary>

D&C: split the buildings in half, compute each half's skyline recursively, then **merge** the two skylines like merge sort. Walk both lists of key points, track the current height of each side, and output a point whenever `max(h1, h2)` changes.
</details>
