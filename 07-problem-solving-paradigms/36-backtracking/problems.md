# 36 · Backtracking — Practice Problems

> **Stage:** 07 Problem-Solving Paradigms · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | X1 · Draw the decision tree | Easy | Subsets vs permutations | [↓](#x1--draw-the-decision-tree) | ⬜ | | |
| 2 | 401 · Binary Watch | Easy | Choose k LEDs | [LeetCode](https://leetcode.com/problems/binary-watch/) | ⬜ | | |
| 3 | 78 · Subsets | Medium | Subsets | [LeetCode](https://leetcode.com/problems/subsets/) | ⬜ | | ⭐ Classic |
| 4 | 90 · Subsets II | Medium | Subsets + duplicates | [LeetCode](https://leetcode.com/problems/subsets-ii/) | ⬜ | | |
| 5 | 77 · Combinations | Medium | Size-k combinations | [LeetCode](https://leetcode.com/problems/combinations/) | ⬜ | | |
| 6 | 39 · Combination Sum | Medium | Reuse allowed | [LeetCode](https://leetcode.com/problems/combination-sum/) | ⬜ | | ⭐ Classic |
| 7 | 40 · Combination Sum II | Medium | No reuse + duplicates | [LeetCode](https://leetcode.com/problems/combination-sum-ii/) | ⬜ | | |
| 8 | 216 · Combination Sum III | Medium | Size k and sum n | [LeetCode](https://leetcode.com/problems/combination-sum-iii/) | ⬜ | | |
| 9 | 46 · Permutations | Medium | used[] | [LeetCode](https://leetcode.com/problems/permutations/) | ⬜ | | ⭐ Classic |
| 10 | 47 · Permutations II | Medium | Permutations + duplicates | [LeetCode](https://leetcode.com/problems/permutations-ii/) | ⬜ | | |
| 11 | 17 · Letter Combinations of a Phone Number | Medium | One choice per digit | [LeetCode](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | ⬜ | | |
| 12 | 22 · Generate Parentheses | Medium | Counts as constraints | [LeetCode](https://leetcode.com/problems/generate-parentheses/) | ⬜ | | ⭐ Classic |
| 13 | 131 · Palindrome Partitioning | Medium | Partition a string | [LeetCode](https://leetcode.com/problems/palindrome-partitioning/) | ⬜ | | |
| 14 | 93 · Restore IP Addresses | Medium | Partition into 4 valid parts | [LeetCode](https://leetcode.com/problems/restore-ip-addresses/) | ⬜ | | |
| 15 | 79 · Word Search | Medium | Grid backtracking | [LeetCode](https://leetcode.com/problems/word-search/) | ⬜ | | Also in topic 27 |
| 16 | 698 · Partition to K Equal Sum Subsets | Medium | Fill buckets + heavy pruning | [LeetCode](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) | ⬜ | | |
| 17 | 51 · N-Queens | Hard | Constraint placement | [LeetCode](https://leetcode.com/problems/n-queens/) | ⬜ | | ⭐ Classic |
| 18 | 37 · Sudoku Solver | Hard | Constraint placement, return on first solution | [LeetCode](https://leetcode.com/problems/sudoku-solver/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### X1 · Draw the decision tree

1. Draw the backtracking tree for **subsets** of `[1, 2, 3]` using the template from the notes (recurse from `i + 1`). How many nodes does it have? How many are recorded?
2. Draw the first level and one full branch of the tree for **permutations** of `[1, 2, 3]`. How many leaves?
3. For `nums = [1, 2, 2]`, which branch does the duplicate-skip rule cut in the subsets tree, and which duplicate subsets would appear without it?

<details><summary>Answer</summary>

1. ```
   []
   ├── [1]
   │   ├── [1,2]
   │   │   └── [1,2,3]
   │   └── [1,3]
   ├── [2]
   │   └── [2,3]
   └── [3]
   ```
   **8 nodes**, and every one is recorded (2³ = 8 subsets). Each node *is* a subset; this is why the template records at the top of every call.
2. Level 1: [1], [2], [3]. One branch: [1] → [1,2] → [1,2,3] and [1] → [1,3] → [1,3,2]. **3! = 6 leaves**, and only leaves are recorded.
3. At the root level, `i = 2` (the second 2) is skipped because `nums[2] == nums[1]` and `2 > start = 0`. Without the rule, the branch starting with the second 2 would give **[2]** again (duplicate of [2] from index 1). Inside [1]'s level, `i = 2` is skipped too, which would otherwise give a second **[1, 2]**. Result with the rule: [], [1], [1,2], [1,2,2], [2], [2,2] (6 subsets, not 8).
</details>

---

## Hints (open only when stuck)

<details><summary>2 · Binary Watch</summary>

10 LEDs (4 hour bits, 6 minute bits). Choose `turnedOn` of them (combinations), keep hours < 12 and minutes < 60. Alternatively, just loop over all h, m and count bits.
</details>

<details><summary>4 · Subsets II</summary>

Sort first. In the loop, skip `nums[i]` when `i > start and nums[i] == nums[i-1]`.
</details>

<details><summary>5 · Combinations</summary>

Stop when `len(path) == k`. Prune: if the numbers left (`n - i + 1`) are fewer than the slots left (`k - len(path)`), stop the loop.
</details>

<details><summary>6 · Combination Sum</summary>

Sort, recurse with `i` (reuse allowed), and `break` once a candidate exceeds the remaining target.
</details>

<details><summary>7 · Combination Sum II</summary>

Each number once: recurse with `i + 1`. Duplicates in the input: sort and skip equal values at the same level, exactly as in Subsets II.
</details>

<details><summary>8 · Combination Sum III</summary>

Numbers 1–9, each at most once. Stop when the size is k: record only if the sum is n. Prune when the sum overshoots.
</details>

<details><summary>10 · Permutations II</summary>

Sort, then skip `nums[i]` if it equals `nums[i-1]` **and** `used[i-1]` is False. That forces equal values to be used in left-to-right order, so each arrangement appears once.
</details>

<details><summary>11 · Letter Combinations</summary>

Depth = digit index. At each level, try each letter mapped to that digit. Empty input → return `[]`, not `[""]`.
</details>

<details><summary>12 · Generate Parentheses</summary>

Add `(` while `open < n`, and add `)` while `close < open`. Every leaf of length 2n is valid. No checking needed at the end.
</details>

<details><summary>13 · Palindrome Partitioning</summary>

Choose where the next piece ends. Only recurse if the piece is a palindrome. For speed, precompute `is_pal[i][j]` with DP.
</details>

<details><summary>14 · Restore IP Addresses</summary>

Exactly 4 parts, each 1–3 digits, value ≤ 255, and no leading zeros (`"0"` is fine, `"01"` isn't). Prune when the remaining characters can't fill the remaining parts (need between 1× and 3× parts left).
</details>

<details><summary>16 · Partition to K Equal Sum Subsets</summary>

Target = sum / k (must divide evenly, and no number may exceed it). Sort descending, and place each number into some bucket. Big pruning: if a bucket is empty and placing the number there failed, don't try the other empty buckets (they're symmetric). A bitmask + memo version also works for n ≤ 16.
</details>

<details><summary>17 · N-Queens</summary>

One queen per row. Track used columns, `r - c` diagonals and `r + c` anti-diagonals in sets for O(1) checks.
</details>

<details><summary>18 · Sudoku Solver</summary>

Keep sets for each row, column and 3 × 3 box (`box = (r // 3) * 3 + c // 3`). Fill the empty cells in order, and return True as soon as the board is complete so the recursion stops. Picking the empty cell with the fewest options first is a big speed-up.
</details>
