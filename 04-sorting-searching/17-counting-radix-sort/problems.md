# 17 · Counting / Radix Sort — Practice Problems

> **Stage:** 04 Sorting & Searching · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

For each problem, check the **constraints**. If the values fit in a small range (0–100, 26 letters, ≤ n), counting can make it O(n).
Top K Frequent Elements (bucket by frequency) is in topic 05, and Sort Colors (counting version) in topic 09.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 1051 · Height Checker | Easy | Count array | [LeetCode](https://leetcode.com/problems/height-checker/) | ⬜ | | |
| 2 | 1365 · How Many Numbers Are Smaller Than the Current Number | Easy | Count + prefix sum | [LeetCode](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/) | ⬜ | | |
| 3 | 561 · Array Partition | Easy | Count array (or sort) | [LeetCode](https://leetcode.com/problems/array-partition/) | ⬜ | | |
| 4 | 1122 · Relative Sort Array | Easy | Custom order via counts | [LeetCode](https://leetcode.com/problems/relative-sort-array/) | ⬜ | | |
| 5 | 451 · Sort Characters By Frequency | Medium | Bucket by frequency | [LeetCode](https://leetcode.com/problems/sort-characters-by-frequency/) | ⬜ | | |
| 6 | 2785 · Sort Vowels in a String | Medium | Count, then emit in order | [LeetCode](https://leetcode.com/problems/sort-vowels-in-a-string/) | ⬜ | | |
| 7 | 274 · H-Index | Medium | Bucket by count, capped at n | [LeetCode](https://leetcode.com/problems/h-index/) | ⬜ | | |
| 8 | 912 · Sort an Array | Medium | Counting sort with an offset | [LeetCode](https://leetcode.com/problems/sort-an-array/) | ⬜ | | Values are bounded, so counting sort works |
| 9 | 164 · Maximum Gap | Medium | Pigeonhole buckets or radix | [LeetCode](https://leetcode.com/problems/maximum-gap/) | ⬜ | | Must be linear time |
| 10 | 220 · Contains Duplicate III | Hard | Buckets of width t + 1 | [LeetCode](https://leetcode.com/problems/contains-duplicate-iii/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>1 · Height Checker</summary>

The heights are 1..100. Count them, then rebuild the expected (sorted) order on the fly while walking through the original array, counting mismatches. That's O(n + 100).
</details>

<details><summary>2 · Smaller Than the Current Number</summary>

Count the values (0..100). A prefix sum then gives "how many values are less than x" for every x at once.
</details>

<details><summary>4 · Relative Sort Array</summary>

Count `arr1` (values 0..1000). First emit `arr2`'s values in `arr2`'s order (repeated by their counts), then the remaining values in increasing order.
</details>

<details><summary>7 · H-Index</summary>

Make buckets `0..n`. A paper with more than n citations goes in bucket n. Walk from n down to 0, accumulating paper counts. The first `h` where the accumulated count is ≥ h is the answer.
</details>

<details><summary>9 · Maximum Gap</summary>

With n numbers between min and max, the maximum gap is at least `(max - min) / (n - 1)`. Use buckets of about that width. The max gap can't be inside a bucket, so compare each bucket's min with the previous non-empty bucket's max.
</details>

<details><summary>10 · Contains Duplicate III</summary>

Bucket each value by `x // (t + 1)`. Two values within distance t fall in the same bucket or adjacent ones. Keep only the last `k` indices in the dict (a sliding window) and check the same and neighbouring buckets.
</details>
