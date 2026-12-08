# 09 · Two Pointers — Practice Problems

> **Stage:** 03 Core Techniques · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Before coding, decide **which flavour** fits: opposite ends, reader/writer, one pointer per sequence, or fast & slow.
You've already met some two-pointer problems in earlier topics: Valid Palindrome and Reverse String in topic 04, Move Zeroes and Merge Sorted Array in topic 03, and Linked List Cycle in topic 06. They aren't repeated here.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 977 · Squares of a Sorted Array | Easy | Opposite ends, fill from the back | [LeetCode](https://leetcode.com/problems/squares-of-a-sorted-array/) | ⬜ | | |
| 2 | 392 · Is Subsequence | Easy | One pointer per sequence | [LeetCode](https://leetcode.com/problems/is-subsequence/) | ⬜ | | |
| 3 | 905 · Sort Array By Parity | Easy | Partition | [LeetCode](https://leetcode.com/problems/sort-array-by-parity/) | ⬜ | | |
| 4 | 350 · Intersection of Two Arrays II | Easy | Sort + one pointer per array | [LeetCode](https://leetcode.com/problems/intersection-of-two-arrays-ii/) | ⬜ | | |
| 5 | 680 · Valid Palindrome II | Easy | Opposite ends + one skip | [LeetCode](https://leetcode.com/problems/valid-palindrome-ii/) | ⬜ | | |
| 6 | 167 · Two Sum II - Input Array Is Sorted | Medium | Opposite ends, pair sum | [LeetCode](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | ⬜ | | The core template |
| 7 | 80 · Remove Duplicates from Sorted Array II | Medium | Reader / writer | [LeetCode](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) | ⬜ | | |
| 8 | 75 · Sort Colors | Medium | Dutch national flag | [LeetCode](https://leetcode.com/problems/sort-colors/) | ⬜ | | One pass |
| 9 | 11 · Container With Most Water | Medium | Greedy: move the shorter side | [LeetCode](https://leetcode.com/problems/container-with-most-water/) | ⬜ | | |
| 10 | 881 · Boats to Save People | Medium | Sort + opposite ends | [LeetCode](https://leetcode.com/problems/boats-to-save-people/) | ⬜ | | |
| 11 | 15 · 3Sum | Medium | Sort + fix one + pair sum | [LeetCode](https://leetcode.com/problems/3sum/) | ⬜ | | Very common in interviews |
| 12 | 16 · 3Sum Closest | Medium | Sort + fix one + pair sum | [LeetCode](https://leetcode.com/problems/3sum-closest/) | ⬜ | | |
| 13 | 18 · 4Sum | Medium | Fix two + pair sum | [LeetCode](https://leetcode.com/problems/4sum/) | ⬜ | | |
| 14 | 287 · Find the Duplicate Number | Medium | Fast & slow on an array | [LeetCode](https://leetcode.com/problems/find-the-duplicate-number/) | ⬜ | | O(1) space, no modifying |
| 15 | 42 · Trapping Rain Water | Hard | Opposite ends with running max | [LeetCode](https://leetcode.com/problems/trapping-rain-water/) | ⬜ | | Famous hard problem |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>1 · Squares of a Sorted Array</summary>

The largest square is at one of the two **ends**, because negatives can have big magnitudes. Compare `abs(nums[l])` with `abs(nums[r])` and fill the output from the back.
</details>

<details><summary>5 · Valid Palindrome II</summary>

Walk inward. At the first mismatch, try skipping either the left character or the right character, and check whether the rest is a palindrome. You only get one skip.
</details>

<details><summary>8 · Sort Colors</summary>

Use three pointers: `low` is the boundary for 0s, `mid` is the current element, and `high` is the boundary for 2s. A 0 swaps with `low` (advance both), a 1 just advances `mid`, and a 2 swaps with `high` (decrement `high` only).
</details>

<details><summary>9 · Container With Most Water</summary>

The area is limited by the **shorter** wall. Moving the taller wall inward can only shrink the width without raising the limit, so always move the shorter one.
</details>

<details><summary>10 · Boats to Save People</summary>

Sort the people by weight. Try to pair the heaviest remaining person with the lightest. If they fit together, move both pointers. Either way, the heaviest person takes a boat.
</details>

<details><summary>11 · 3Sum</summary>

Sort the array. For each index `i` (skipping duplicate values), run a pair sum on `i+1..n-1` for `-nums[i]`. After finding a triplet, skip duplicate values for `l`.
</details>

<details><summary>14 · Find the Duplicate Number</summary>

Treat `i → nums[i]` as a linked list. The duplicate value is where the cycle starts. Use Floyd's algorithm: find the meeting point, then reset one pointer and move both one step at a time.
</details>

<details><summary>15 · Trapping Rain Water</summary>

The water above a bar is `min(max on its left, max on its right) - height`. With two pointers, always process the side with the **smaller** max. That side's water level is already decided.
</details>
