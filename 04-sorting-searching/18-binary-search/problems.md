# 18 · Binary Search — Practice Problems

> **Stage:** 04 Sorting & Searching · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Pick **one template** (Template B, "first true", covers almost everything) and use it for every problem until it's automatic.
For "binary search on the answer" problems (14–17), first write down: **the answer range**, **`feasible(x)`**, and **why it's monotonic**.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 704 · Binary Search | Easy | Exact match | [LeetCode](https://leetcode.com/problems/binary-search/) | ⬜ | | Write it from memory |
| 2 | 374 · Guess Number Higher or Lower | Easy | Exact match | [LeetCode](https://leetcode.com/problems/guess-number-higher-or-lower/) | ⬜ | | |
| 3 | 35 · Search Insert Position | Easy | Lower bound | [LeetCode](https://leetcode.com/problems/search-insert-position/) | ⬜ | | |
| 4 | 278 · First Bad Version | Easy | First true | [LeetCode](https://leetcode.com/problems/first-bad-version/) | ⬜ | | |
| 5 | 69 · Sqrt(x) | Easy | Integer roots | [LeetCode](https://leetcode.com/problems/sqrtx/) | ⬜ | | |
| 6 | 367 · Valid Perfect Square | Easy | Integer roots | [LeetCode](https://leetcode.com/problems/valid-perfect-square/) | ⬜ | | |
| 7 | 744 · Find Smallest Letter Greater Than Target | Easy | Upper bound + wrap-around | [LeetCode](https://leetcode.com/problems/find-smallest-letter-greater-than-target/) | ⬜ | | |
| 8 | 34 · Find First and Last Position of Element in Sorted Array | Medium | Lower and upper bound | [LeetCode](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | ⬜ | | Very common in interviews |
| 9 | 74 · Search a 2D Matrix | Medium | 2D as 1D | [LeetCode](https://leetcode.com/problems/search-a-2d-matrix/) | ⬜ | | |
| 10 | 162 · Find Peak Element | Medium | Peak finding | [LeetCode](https://leetcode.com/problems/find-peak-element/) | ⬜ | | |
| 11 | 153 · Find Minimum in Rotated Sorted Array | Medium | Rotated: first ≤ last | [LeetCode](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | ⬜ | | |
| 12 | 33 · Search in Rotated Sorted Array | Medium | Rotated: find the sorted half | [LeetCode](https://leetcode.com/problems/search-in-rotated-sorted-array/) | ⬜ | | |
| 13 | 981 · Time Based Key-Value Store | Medium | `bisect` over timestamps | [LeetCode](https://leetcode.com/problems/time-based-key-value-store/) | ⬜ | | |
| 14 | 875 · Koko Eating Bananas | Medium | On the answer: minimise | [LeetCode](https://leetcode.com/problems/koko-eating-bananas/) | ⬜ | | Start the answer-space problems here |
| 15 | 1011 · Capacity To Ship Packages Within D Days | Medium | On the answer: minimise | [LeetCode](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | ⬜ | | |
| 16 | 1552 · Magnetic Force Between Two Balls | Medium | On the answer: maximise the min | [LeetCode](https://leetcode.com/problems/magnetic-force-between-two-balls/) | ⬜ | | |
| 17 | 410 · Split Array Largest Sum | Hard | On the answer: minimise the max | [LeetCode](https://leetcode.com/problems/split-array-largest-sum/) | ⬜ | | Same idea as 15 |
| 18 | 4 · Median of Two Sorted Arrays | Hard | Binary search on a partition | [LeetCode](https://leetcode.com/problems/median-of-two-sorted-arrays/) | ⬜ | | Famous. Do it last |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>5 · Sqrt(x)</summary>

Find the first `m` with `m * m > x` (template B over `[0, x + 1)`), then subtract 1.
</details>

<details><summary>7 · Find Smallest Letter Greater Than Target</summary>

Use `i = bisect_right(letters, target)`. If `i == len(letters)`, wrap around to `letters[0]`.
</details>

<details><summary>10 · Find Peak Element</summary>

If `nums[mid] < nums[mid + 1]`, you're on an uphill slope, so a peak exists to the right (`lo = mid + 1`). Otherwise a peak is at `mid` or to the left (`hi = mid`).
</details>

<details><summary>11 · Find Minimum in Rotated Sorted Array</summary>

The minimum is the first element that's `<= nums[-1]`. Everything before the rotation point is bigger than the last element.
</details>

<details><summary>12 · Search in Rotated Sorted Array</summary>

Compare `nums[lo]` with `nums[mid]` to see which half is sorted. If the target lies within the sorted half's range, search there. Otherwise search the other half.
</details>

<details><summary>13 · Time Based Key-Value Store</summary>

Store a list of `(timestamp, value)` pairs per key. The timestamps arrive in increasing order, so the list stays sorted. For `get`, find the last timestamp ≤ t with `bisect_right(times, t) - 1`.
</details>

<details><summary>14 · Koko Eating Bananas</summary>

Speeds range over `[1, max(piles)]`. `feasible(k)`: `sum(ceil(p / k)) <= h`. A faster speed is always feasible if a slower one is, so find the smallest feasible k.
</details>

<details><summary>15 · Capacity To Ship Packages</summary>

Capacities range over `[max(weights), sum(weights)]`. `feasible(cap)`: greedily load packages in order, starting a new day when the next one won't fit, and check `days_used <= days`.
</details>

<details><summary>16 · Magnetic Force Between Two Balls</summary>

Sort the positions. `feasible(gap)`: greedily place a ball at the first position, then at every position at least `gap` from the last ball. You want the **largest** feasible gap, which is (the first infeasible gap) − 1.
</details>

<details><summary>17 · Split Array Largest Sum</summary>

This is exactly problem 15: the "largest subarray sum" is the ship capacity, and k is the number of days.
</details>

<details><summary>18 · Median of Two Sorted Arrays</summary>

Binary search the **cut position** `i` in the shorter array. Then `j = (m + n + 1) // 2 - i` is the cut in the other one. A cut is valid when `A[i-1] <= B[j]` and `B[j-1] <= A[i]`. Use ±infinity for out-of-range positions. This is O(log(min(m, n))).
</details>
