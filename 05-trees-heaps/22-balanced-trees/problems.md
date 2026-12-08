# 22 · Balanced Trees (AVL, Red-Black) — Practice Problems

> **Stage:** 05 Trees & Heaps · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Interviews rarely ask you to implement a balanced tree. They expect you to **know the guarantees** and to **use a sorted structure** (TreeMap, `SortedList`, or `bisect`) when a problem needs order plus updates.
So: do the conceptual exercises, implement AVL insertion once, then practise the "sorted container" problems.
Balanced Binary Tree is in topic 20 and Balance a BST in topic 21.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | B1 · Trace AVL rotations | Easy | Rotations | [↓](#b1--trace-avl-rotations) | ⬜ | | |
| 2 | B2 · Red-black rules quiz | Easy | Concepts | [↓](#b2--red-black-rules-quiz) | ⬜ | | |
| 3 | B3 · Implement AVL insert | Medium | Implementation | [↓](#b3--implement-avl-insert) | ⬜ | | |
| 4 | 109 · Convert Sorted List to Binary Search Tree | Medium | Build balanced from sorted data | [LeetCode](https://leetcode.com/problems/convert-sorted-list-to-binary-search-tree/) | ⬜ | | |
| 5 | 729 · My Calendar I | Medium | Sorted container: neighbour check | [LeetCode](https://leetcode.com/problems/my-calendar-i/) | ⬜ | | |
| 6 | 1438 · Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit | Medium | Sorted window (or two deques) | [LeetCode](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/) | ⬜ | | |
| 7 | 220 · Contains Duplicate III | Hard | Sorted window + ceiling query | [LeetCode](https://leetcode.com/problems/contains-duplicate-iii/) | ⬜ | | Bucket version in topic 17 |
| 8 | 352 · Data Stream as Disjoint Intervals | Hard | Ordered keys + neighbour merge | [LeetCode](https://leetcode.com/problems/data-stream-as-disjoint-intervals/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### B1 · Trace AVL rotations

Insert these keys one at a time into an empty AVL tree and draw the tree after each rotation: `10, 20, 30, 25, 28, 27`.
Name the case (LL, RR, LR or RL) for each rotation.

<details><summary>Answer</summary>

1. 10, 20, 30 → **RR** at 10 → a left rotation gives root 20 (10, 30).
2. 25 goes under 30's left. Still balanced: 20's balance factor is −1 and 30's is +1.
3. 28 goes under 25's right → 30 has balance factor +2 with a right-heavy left child → **LR** at 30: rotate 25 left, then 30 right → 28 (25, 30). Tree: 20 (10, 28 (25, 30)).
4. 27 goes under 25's right → 20 has balance factor −2, and its right child 28 has balance factor +1 → **RL** at 20: rotate 28 right (25 rises), then rotate 20 left.
   Final tree: **25** at the root, left child **20** (with left child 10), right child **28** (with left child 27 and right child 30).
</details>

### B2 · Red-black rules quiz

1. Can a red-black tree have a red root?
2. Can a red node have a red child?
3. Why is the height at most 2·log₂(n + 1)?
4. Why do libraries like Java's `TreeMap` prefer red-black trees to AVL trees?

<details><summary>Answer</summary>

1. By convention, **no**: the root is always recoloured black (it doesn't change any black heights).
2. **No.** That's the "no two reds in a row" rule.
3. Every path has the same number of black nodes (the black height b), and reds can't be adjacent, so the longest path is at most 2b, while the shortest path, b, already implies n ≥ 2ᵇ − 1. Combined: h ≤ 2b ≤ 2·log₂(n + 1).
4. Fewer rotations per insert or delete (at most 2 or 3) make updates cheaper, while lookups stay O(log n). It's a better all-round trade-off for a general-purpose map.
</details>

### B3 · Implement AVL insert

Without looking at the notes, implement `insert(root, key)` for an AVL tree with stored heights and the four rotation cases.
Test it by:
- inserting `1..1000` in sorted order and checking the height is about 10–11, not 1000,
- checking that the in-order traversal is sorted,
- checking that every node's balance factor is in {−1, 0, 1}.

Then compare with the template in [notes.md](notes.md#7-code-template-python).

---

## Hints (open only when stuck)

<details><summary>4 · Convert Sorted List to BST</summary>

Simple approach: copy the list into an array, then build with the middle element as the root (O(n) time and space). Clever approach: count the length, then do an **in-order simulation**: recursively build the left subtree, consume the current list node as the root, then build the right subtree. That's O(n) time and O(log n) space.
</details>

<details><summary>5 · My Calendar I</summary>

Keep the bookings sorted by start. For a new `[s, e)`, find the insertion index with `bisect`. The booking just before it must end at or before `s`, and the booking at the index must start at or after `e`.
</details>

<details><summary>6 · Longest Subarray With Abs Diff ≤ Limit</summary>

Sliding window. You need the window's current min **and** max: either a `SortedList` (min = `sl[0]`, max = `sl[-1]`) or two monotonic deques (topic 08). Shrink while `max - min > limit`.
</details>

<details><summary>7 · Contains Duplicate III</summary>

Keep the last `indexDiff` values in a sorted structure. For each new `x`, find the smallest value ≥ `x - valueDiff` (a ceiling query) and check that it's ≤ `x + valueDiff`.
</details>

<details><summary>8 · Data Stream as Disjoint Intervals</summary>

Keep the intervals sorted by start. When a value arrives, find the neighbouring intervals (floor and ceiling by start) and merge with the left one, the right one, or both if they touch.
</details>
