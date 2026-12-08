# 10 · Sliding Window — Practice Problems

> **Stage:** 03 Core Techniques · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

For each problem, first decide: **fixed or variable** window? If variable, are you looking for the **longest** or the **shortest** window? What **state** do you need: a sum, a counter, or last-seen indexes?
Sliding Window Maximum (monotonic deque) is in topic 08 and isn't repeated here.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 643 · Maximum Average Subarray I | Easy | Fixed, running sum | [LeetCode](https://leetcode.com/problems/maximum-average-subarray-i/) | ⬜ | | Start here |
| 2 | 219 · Contains Duplicate II | Easy | Fixed, set of the last k | [LeetCode](https://leetcode.com/problems/contains-duplicate-ii/) | ⬜ | | |
| 3 | 1456 · Maximum Number of Vowels in a Substring of Given Length | Medium | Fixed, running count | [LeetCode](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/) | ⬜ | | |
| 4 | 567 · Permutation in String | Medium | Fixed, frequency match | [LeetCode](https://leetcode.com/problems/permutation-in-string/) | ⬜ | | |
| 5 | 438 · Find All Anagrams in a String | Medium | Fixed, frequency match | [LeetCode](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | ⬜ | | |
| 6 | 3 · Longest Substring Without Repeating Characters | Medium | Variable, longest | [LeetCode](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | ⬜ | | The classic |
| 7 | 1004 · Max Consecutive Ones III | Medium | Variable, longest (≤ k zeros) | [LeetCode](https://leetcode.com/problems/max-consecutive-ones-iii/) | ⬜ | | |
| 8 | 1493 · Longest Subarray of 1's After Deleting One Element | Medium | Variable, longest (≤ 1 zero) | [LeetCode](https://leetcode.com/problems/longest-subarray-of-1s-after-deleting-one-element/) | ⬜ | | |
| 9 | 904 · Fruit Into Baskets | Medium | Variable, longest (≤ 2 distinct) | [LeetCode](https://leetcode.com/problems/fruit-into-baskets/) | ⬜ | | |
| 10 | 424 · Longest Repeating Character Replacement | Medium | Variable, longest with a budget | [LeetCode](https://leetcode.com/problems/longest-repeating-character-replacement/) | ⬜ | | |
| 11 | 209 · Minimum Size Subarray Sum | Medium | Variable, shortest | [LeetCode](https://leetcode.com/problems/minimum-size-subarray-sum/) | ⬜ | | |
| 12 | 713 · Subarray Product Less Than K | Medium | Counting (at most) | [LeetCode](https://leetcode.com/problems/subarray-product-less-than-k/) | ⬜ | | |
| 13 | 1248 · Count Number of Nice Subarrays | Medium | Exactly K = atMost(K) − atMost(K−1) | [LeetCode](https://leetcode.com/problems/count-number-of-nice-subarrays/) | ⬜ | | |
| 14 | 76 · Minimum Window Substring | Hard | Variable, shortest + need counter | [LeetCode](https://leetcode.com/problems/minimum-window-substring/) | ⬜ | | Very common in interviews |
| 15 | 992 · Subarrays with K Different Integers | Hard | Exactly K = atMost(K) − atMost(K−1) | [LeetCode](https://leetcode.com/problems/subarrays-with-k-different-integers/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>2 · Contains Duplicate II</summary>

Keep a set of the last `k` elements. Before adding `nums[i]`, check whether it's already in the set. Once the set holds more than `k` elements, remove `nums[i - k]`.
</details>

<details><summary>4 · Permutation in String</summary>

A window of size `len(s1)` slides over `s2`. Compare the window's character counts with `s1`'s. With 26-slot arrays, each comparison is O(26).
</details>

<details><summary>7 · Max Consecutive Ones III</summary>

Find the longest window containing **at most k zeros**. Count the zeros in the window and shrink while `zeros > k`.
</details>

<details><summary>8 · Longest Subarray After Deleting One</summary>

This is problem 7 with k = 1, but the answer is `window length - 1`, because you must delete one element.
</details>

<details><summary>10 · Longest Repeating Character Replacement</summary>

A window is valid if `length - count of its most frequent char ≤ k`. Track `max_freq`. It never needs to decrease.
</details>

<details><summary>12 · Subarray Product Less Than K</summary>

Shrink while `product >= k`. Each `right` adds `right - left + 1` valid subarrays. If `k <= 1`, return 0, because no product of positive integers is less than 1.
</details>

<details><summary>13 · Count Number of Nice Subarrays</summary>

Replace each number with `n % 2` (1 if odd). You now need subarrays with **exactly k ones**: compute `atMost(k) - atMost(k - 1)`.
</details>

<details><summary>14 · Minimum Window Substring</summary>

Keep a `need` counter for `t` and a `missing` count. Expand until `missing == 0`, then shrink from the left while it's still valid, recording the smallest window.
</details>

<details><summary>15 · Subarrays with K Different Integers</summary>

"Exactly K distinct" isn't monotonic, but "at most K distinct" is. The answer is `atMost(K) - atMost(K - 1)`.
</details>
