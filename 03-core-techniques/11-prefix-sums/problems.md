# 11 · Prefix Sums — Practice Problems

> **Stage:** 03 Core Techniques · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

For each problem, ask: *Am I querying ranges (plain prefix array), counting or finding subarrays (prefix + hash map), or applying range updates (difference array)?*
Product of Array Except Self (prefix/suffix products) is in topic 03.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 1732 · Find the Highest Altitude | Easy | Running prefix | [LeetCode](https://leetcode.com/problems/find-the-highest-altitude/) | ⬜ | | Warm-up |
| 2 | 303 · Range Sum Query - Immutable | Easy | Range sum queries | [LeetCode](https://leetcode.com/problems/range-sum-query-immutable/) | ⬜ | | The core template |
| 3 | 724 · Find Pivot Index | Easy | Left sum vs right sum | [LeetCode](https://leetcode.com/problems/find-pivot-index/) | ⬜ | | |
| 4 | 560 · Subarray Sum Equals K | Medium | Prefix + count map | [LeetCode](https://leetcode.com/problems/subarray-sum-equals-k/) | ⬜ | | Must know |
| 5 | 930 · Binary Subarrays With Sum | Medium | Prefix + count map | [LeetCode](https://leetcode.com/problems/binary-subarrays-with-sum/) | ⬜ | | Also solvable with a sliding window |
| 6 | 525 · Contiguous Array | Medium | Transform 0 → −1 + first-index map | [LeetCode](https://leetcode.com/problems/contiguous-array/) | ⬜ | | |
| 7 | 974 · Subarray Sums Divisible by K | Medium | Prefix modulo + count | [LeetCode](https://leetcode.com/problems/subarray-sums-divisible-by-k/) | ⬜ | | |
| 8 | 523 · Continuous Subarray Sum | Medium | Prefix modulo + first index | [LeetCode](https://leetcode.com/problems/continuous-subarray-sum/) | ⬜ | | Length ≥ 2 |
| 9 | 304 · Range Sum Query 2D - Immutable | Medium | 2D prefix | [LeetCode](https://leetcode.com/problems/range-sum-query-2d-immutable/) | ⬜ | | |
| 10 | 1314 · Matrix Block Sum | Medium | 2D prefix | [LeetCode](https://leetcode.com/problems/matrix-block-sum/) | ⬜ | | |
| 11 | 1094 · Car Pooling | Medium | Difference array | [LeetCode](https://leetcode.com/problems/car-pooling/) | ⬜ | | |
| 12 | 1109 · Corporate Flight Bookings | Medium | Difference array | [LeetCode](https://leetcode.com/problems/corporate-flight-bookings/) | ⬜ | | |
| 13 | 1310 · XOR Queries of a Subarray | Medium | Prefix XOR | [LeetCode](https://leetcode.com/problems/xor-queries-of-a-subarray/) | ⬜ | | |
| 14 | 1248 · Count Number of Nice Subarrays | Medium | Transform odd → 1 + count map | [LeetCode](https://leetcode.com/problems/count-number-of-nice-subarrays/) | ⬜ | | Also in topic 10. Solve it both ways |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>4 · Subarray Sum Equals K</summary>

Keep a running sum `cur` and a dict `seen = {0: 1}`. For each element, add `seen[cur - k]` to the answer, **then** increment `seen[cur]`. A sliding window fails here because the numbers can be negative.
</details>

<details><summary>6 · Contiguous Array</summary>

Treat each 0 as −1. A subarray with equal 0s and 1s has sum 0, which means two equal prefix sums. Store the **first** index of each prefix sum, starting with `{0: -1}`.
</details>

<details><summary>7 · Subarray Sums Divisible by K</summary>

If two prefix sums have the same remainder mod k, the subarray between them is divisible by k. Count the remainders with `seen = {0: 1}`.
</details>

<details><summary>8 · Continuous Subarray Sum</summary>

Same idea as problem 7, but store the **first index** of each remainder (`{0: -1}`), and only accept a match when `i - first[rem] >= 2`.
</details>

<details><summary>10 · Matrix Block Sum</summary>

Build a 2D prefix table once. For each cell, the block is `(r-k, c-k)` to `(r+k, c+k)` **clamped** to the grid. Answer each cell with one O(1) query.
</details>

<details><summary>11 · Car Pooling</summary>

`+passengers` at `from` and `-passengers` at `to` (they're dropped off at `to`). Walk the running total and check it never exceeds the capacity.
</details>

<details><summary>12 · Corporate Flight Bookings</summary>

The flights are 1-indexed. For a booking `[first, last, seats]`, do `diff[first-1] += seats` and `diff[last] -= seats`, then take a prefix sum.
</details>
