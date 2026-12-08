# 42 · Segment Tree / Fenwick Tree — Practice Problems

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟢 Low
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Start with 303 → 307 to feel *why* these structures exist. Most of the rest are Hard; treat them as stretch goals.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | R1 · Fenwick and segment tree by hand | Easy | Internals | [↓](#r1--fenwick-and-segment-tree-by-hand) | ⬜ | | |
| 2 | 303 · Range Sum Query - Immutable | Easy | Prefix sums (no tree needed) | [LeetCode](https://leetcode.com/problems/range-sum-query-immutable/) | ⬜ | | Baseline |
| 3 | 307 · Range Sum Query - Mutable | Medium | Fenwick / segment tree | [LeetCode](https://leetcode.com/problems/range-sum-query-mutable/) | ⬜ | | ⭐ Classic. Solve it both ways |
| 4 | 729 · My Calendar I | Medium | Sorted list (tree optional) | [LeetCode](https://leetcode.com/problems/my-calendar-i/) | ⬜ | | |
| 5 | 731 · My Calendar II | Medium | Overlap counting / lazy segment tree | [LeetCode](https://leetcode.com/problems/my-calendar-ii/) | ⬜ | | |
| 6 | 732 · My Calendar III | Hard | Range add + global max | [LeetCode](https://leetcode.com/problems/my-calendar-iii/) | ⬜ | | |
| 7 | 315 · Count of Smaller Numbers After Self | Hard | Fenwick over compressed values | [LeetCode](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | ⬜ | | ⭐ Classic |
| 8 | 493 · Reverse Pairs | Hard | Fenwick over values / merge sort | [LeetCode](https://leetcode.com/problems/reverse-pairs/) | ⬜ | | |
| 9 | 1649 · Create Sorted Array through Instructions | Hard | Fenwick, count less / greater | [LeetCode](https://leetcode.com/problems/create-sorted-array-through-instructions/) | ⬜ | | |
| 10 | 327 · Count of Range Sum | Hard | Prefix sums + Fenwick | [LeetCode](https://leetcode.com/problems/count-of-range-sum/) | ⬜ | | |
| 11 | 2407 · Longest Increasing Subsequence II | Hard | Segment tree for range max + DP | [LeetCode](https://leetcode.com/problems/longest-increasing-subsequence-ii/) | ⬜ | | Stretch |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### R1 · Fenwick and segment tree by hand

Array (1-indexed for the Fenwick part): `a = [3, 2, -1, 6, 5, 4, -3, 3]` (a[1] = 3 … a[8] = 3).

1. Which elements does each of `tree[1..8]` cover? Compute the values.
2. Which `tree` entries are added to compute `prefix(7)`? And which are updated by `add(3, +4)`?
3. Draw the sum segment tree for the first 4 elements `[3, 2, -1, 6]`. Which nodes are visited for `query(1, 2)` (0-indexed, inclusive)?

<details><summary>Answer</summary>

1. | i | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
   |---|---|---|---|---|---|---|---|---|
   | covers | a1 | a1..a2 | a3 | a1..a4 | a5 | a5..a6 | a7 | a1..a8 |
   | tree[i] | 3 | 5 | −1 | 10 | 5 | 9 | −3 | 19 |
2. `prefix(7)`: 7 (0111) → 6 (0110) → 4 (0100) → 0. That's tree[7] + tree[6] + tree[4] = −3 + 9 + 10 = **16** (= 3 + 2 − 1 + 6 + 5 + 4 − 3 ✓).
   `add(3, +4)`: 3 (0011) → 4 (0100) → 8 (1000) → 16 > 8, stop. So **tree[3], tree[4] and tree[8]** change: these are exactly the blocks that contain a3.
3. ```
               [0..3] = 10
              /           \
        [0..1] = 5     [2..3] = 5
         /    \          /    \
       [0]=3 [1]=2    [2]=-1  [3]=6
   ```
   `query(1, 2)`: the root partially overlaps → go to both children. [0..1] partially overlaps → [0] is outside (return 0), and [1] is inside (2). [2..3] partially overlaps → [2] is inside (−1), and [3] is outside (0). Result: 2 + (−1) = **1**.
</details>

---

## Hints (open only when stuck)

<details><summary>2 · Range Sum Query - Immutable</summary>

No updates, so prefix sums give O(1) queries. Notice how this breaks down as soon as updates appear (307).
</details>

<details><summary>3 · Range Sum Query - Mutable</summary>

Fenwick: `update` adds `val - nums[i]` and records the new value. `sumRange(l, r) = prefix(r+1) - prefix(l)`. Then try the iterative segment tree.
</details>

<details><summary>4 · My Calendar I</summary>

Keep the bookings sorted (bisect). A new [s, e) is fine if it ends before the next booking starts and starts after the previous one ends. A segment tree is overkill here, and that's the point.
</details>

<details><summary>5 · My Calendar II</summary>

Keep two lists: single bookings and double-booked overlaps. A new booking fails if it overlaps any double-booked range. Otherwise, add its overlaps with single bookings to the double list. (A lazy segment tree with range-add + max also works.)
</details>

<details><summary>6 · My Calendar III</summary>

Range add +1 on [start, end), then report the global max. Either a lazy segment tree over compressed/dynamic coordinates, or a sweep line with a sorted map of +1/−1 events.
</details>

<details><summary>7 · Count of Smaller Numbers After Self</summary>

Compress the values to ranks. Scan from the **right**. For each x, the answer is the count of already-inserted ranks < rank(x) (`prefix(rank)`), then insert x (`add(rank, 1)`).
</details>

<details><summary>8 · Reverse Pairs</summary>

Count pairs i < j with `nums[i] > 2 × nums[j]`. Compress all values **and** all doubled values. Scan left to right: query how many seen values are > 2 × nums[j], then insert nums[j]. (Merge sort with a two-pointer count is the other classic solution.)
</details>

<details><summary>9 · Create Sorted Array through Instructions</summary>

For each value, cost = `min(count of smaller seen, count of larger seen)`. A Fenwick tree indexed by value (≤ 10⁵) gives both in O(log n). Take the result mod 10⁹ + 7.
</details>

<details><summary>10 · Count of Range Sum</summary>

With prefix sums P, count pairs i < j with `lower ≤ P[j] - P[i] ≤ upper`, i.e. `P[j] - upper ≤ P[i] ≤ P[j] - lower`. Compress all P values, then for each j query a Fenwick tree over earlier prefixes in that window.
</details>

<details><summary>11 · Longest Increasing Subsequence II</summary>

`dp[v]` = the longest valid subsequence ending with value v. For each x: `dp[x] = 1 + max(dp[x-k .. x-1])`. That's a range-max query plus a point update: a max segment tree indexed by value.
</details>
