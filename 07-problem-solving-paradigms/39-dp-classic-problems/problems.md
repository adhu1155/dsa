# 39 · DP — Classic Problems (Knapsack, LCS, Edit Distance, Coin Change, LIS) — Practice Problems

> **Stage:** 07 Problem-Solving Paradigms · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Grouped by family. Do the ⭐ problem of each family first, then its variants.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | C1 · Fill the tables by hand | Easy | LCS + edit distance + coin change | [↓](#c1--fill-the-tables-by-hand) | ⬜ | | |
| 2 | 392 · Is Subsequence | Easy | Two pointers (or LCS idea) | [LeetCode](https://leetcode.com/problems/is-subsequence/) | ⬜ | | Warm-up |
| 3 | 416 · Partition Equal Subset Sum | Medium | 0/1 knapsack (boolean) | [LeetCode](https://leetcode.com/problems/partition-equal-subset-sum/) | ⬜ | | ⭐ Knapsack |
| 4 | 494 · Target Sum | Medium | Count subsets to a sum | [LeetCode](https://leetcode.com/problems/target-sum/) | ⬜ | | |
| 5 | 1049 · Last Stone Weight II | Medium | Subset sum closest to half | [LeetCode](https://leetcode.com/problems/last-stone-weight-ii/) | ⬜ | | |
| 6 | 474 · Ones and Zeroes | Medium | Two-resource knapsack | [LeetCode](https://leetcode.com/problems/ones-and-zeroes/) | ⬜ | | |
| 7 | 322 · Coin Change | Medium | Unbounded, fewest | [LeetCode](https://leetcode.com/problems/coin-change/) | ⬜ | | ⭐ Coin change |
| 8 | 518 · Coin Change II | Medium | Unbounded, count combinations | [LeetCode](https://leetcode.com/problems/coin-change-ii/) | ⬜ | | |
| 9 | 377 · Combination Sum IV | Medium | Count orderings (loops swapped) | [LeetCode](https://leetcode.com/problems/combination-sum-iv/) | ⬜ | | Compare with 518 |
| 10 | 1143 · Longest Common Subsequence | Medium | LCS | [LeetCode](https://leetcode.com/problems/longest-common-subsequence/) | ⬜ | | ⭐ LCS |
| 11 | 583 · Delete Operation for Two Strings | Medium | m + n − 2·LCS | [LeetCode](https://leetcode.com/problems/delete-operation-for-two-strings/) | ⬜ | | |
| 12 | 516 · Longest Palindromic Subsequence | Medium | LCS with the reverse | [LeetCode](https://leetcode.com/problems/longest-palindromic-subsequence/) | ⬜ | | |
| 13 | 72 · Edit Distance | Medium | Edit distance | [LeetCode](https://leetcode.com/problems/edit-distance/) | ⬜ | | ⭐ Edit distance |
| 14 | 1312 · Minimum Insertion Steps to Make a String Palindrome | Hard | n − LPS | [LeetCode](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) | ⬜ | | |
| 15 | 300 · Longest Increasing Subsequence | Medium | LIS, O(n²) then O(n log n) | [LeetCode](https://leetcode.com/problems/longest-increasing-subsequence/) | ⬜ | | ⭐ LIS |
| 16 | 673 · Number of Longest Increasing Subsequence | Medium | LIS + counts | [LeetCode](https://leetcode.com/problems/number-of-longest-increasing-subsequence/) | ⬜ | | |
| 17 | 354 · Russian Doll Envelopes | Hard | Sort + LIS | [LeetCode](https://leetcode.com/problems/russian-doll-envelopes/) | ⬜ | | |
| 18 | 139 · Word Break | Medium | Prefix DP | [LeetCode](https://leetcode.com/problems/word-break/) | ⬜ | | ⭐ Classic |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### C1 · Fill the tables by hand

1. Fill the LCS table for `a = "ABCB"`, `b = "BDCAB"`. What's the LCS length, and one LCS?
2. Fill the edit-distance table for `"cat"` → `"cut"` and for `"sun"` → `"sat"`. Give the operations.
3. Coin change with coins `{1, 3, 4}`, amount 6: fill `dp[0..6]` for the fewest coins. Then fill `ways[0..6]` for the number of combinations.

<details><summary>Answer</summary>

1. ```
        ""  B  D  C  A  B
    ""   0  0  0  0  0  0
    A    0  0  0  0  1  1
    B    0  1  1  1  1  2
    C    0  1  1  2  2  2
    B    0  1  1  2  2  3
   ```
   LCS length **3**, for example **"BCB"** (B, C, B appear in that order in both).
2. `"cat"` → `"cut"`: **1** (replace a with u). `"sun"` → `"sat"`: **2** (replace u with a, replace n with t).
   Table for sun → sat (rows s, u, n; columns s, a, t):
   ```
        ""  s  a  t
    ""   0  1  2  3
    s    1  0  1  2
    u    2  1  1  2
    n    3  2  2  2
   ```
3. Fewest coins: `dp = [0, 1, 2, 1, 1, 2, 2]`. dp[6] = **2** (3 + 3). (Greedy would give 4 + 1 + 1 = 3.)
   Combinations (coins outer): start `[1, 0, 0, 0, 0, 0, 0]`.
   After coin 1: `[1, 1, 1, 1, 1, 1, 1]`. After coin 3: `[1, 1, 1, 2, 2, 2, 3]`. After coin 4: `[1, 1, 1, 2, 3, 3, 4]`.
   ways[6] = **4**: {1×6}, {3, 1, 1, 1}, {3, 3}, {4, 1, 1}.
</details>

---

## Hints (open only when stuck)

<details><summary>2 · Is Subsequence</summary>

Two pointers: walk through t, and advance the pointer in s whenever the characters match. s is a subsequence if the pointer reaches the end.
</details>

<details><summary>3 · Partition Equal Subset Sum</summary>

If the total is odd, it's impossible. Otherwise, can some subset sum to total / 2? Boolean knapsack with `can[s] |= can[s - x]`, looping s **downwards**.
</details>

<details><summary>4 · Target Sum</summary>

Let P be the "+" group and N the "−" group. P − N = target and P + N = total, so P = (total + target) / 2. Count the subsets summing to P (counting knapsack, downwards). Check parity and `|target| ≤ total` first.
</details>

<details><summary>5 · Last Stone Weight II</summary>

Smashing stones amounts to splitting them into two groups and taking the difference. Find the subset sum s ≤ total / 2 that's as large as possible. The answer is `total - 2s`.
</details>

<details><summary>6 · Ones and Zeroes</summary>

Each string costs (zeros, ones). `dp[i][j]` = the max strings with at most i zeros and j ones. For each string, loop i **and** j downwards: `dp[i][j] = max(dp[i][j], dp[i - z][j - o] + 1)`.
</details>

<details><summary>7 · Coin Change</summary>

`dp[a] = min(dp[a - c] + 1)` over coins c ≤ a, with `dp[0] = 0` and everything else ∞. Return -1 if `dp[amount]` is still ∞.
</details>

<details><summary>8 · Coin Change II</summary>

Coins in the **outer** loop, amounts inner: `ways[a] += ways[a - c]`, with `ways[0] = 1`. This counts each combination once, regardless of order.
</details>

<details><summary>9 · Combination Sum IV</summary>

Here different orders count as different, so put the **amount** in the outer loop and the numbers in the inner loop: `dp[a] += dp[a - x]`.
</details>

<details><summary>10 · Longest Common Subsequence</summary>

Padded table. Match → `1 + dp[i-1][j-1]`. Otherwise → `max(dp[i-1][j], dp[i][j-1])`. Two rolling rows are enough.
</details>

<details><summary>11 · Delete Operation for Two Strings</summary>

Keep the LCS and delete everything else from both strings: `m + n - 2 × LCS`.
</details>

<details><summary>12 · Longest Palindromic Subsequence</summary>

It's the LCS of s and `s[::-1]`. Alternatively, use the interval DP: `dp[i][j] = dp[i+1][j-1] + 2` if `s[i] == s[j]`, else `max(dp[i+1][j], dp[i][j-1])`.
</details>

<details><summary>13 · Edit Distance</summary>

`dp[i][0] = i`, `dp[0][j] = j`. Match → `dp[i-1][j-1]`. Otherwise `1 + min(delete = dp[i-1][j], insert = dp[i][j-1], replace = dp[i-1][j-1])`.
</details>

<details><summary>14 · Minimum Insertion Steps</summary>

Characters already in the longest palindromic subsequence can stay. Every other character needs a mirror inserted. The answer is `n - LPS(s)`.
</details>

<details><summary>15 · Longest Increasing Subsequence</summary>

O(n²): `dp[i] = 1 + max(dp[j])` for `j < i` with `nums[j] < nums[i]`. O(n log n): keep `tails`, and for each x replace the first tail ≥ x (`bisect_left`), or append.
</details>

<details><summary>16 · Number of LIS</summary>

Alongside `length[i]`, keep `count[i]` = the number of LIS ending at i. When `length[j] + 1 > length[i]`, take j's count. When it's equal, add j's count. Sum the counts of all i with the max length.
</details>

<details><summary>17 · Russian Doll Envelopes</summary>

Sort by width **ascending**, and for equal widths by height **descending** (so two envelopes with the same width can't both be chosen). Then run the O(n log n) LIS on the heights.
</details>

<details><summary>18 · Word Break</summary>

`ok[0] = True`. `ok[i] = True` if some `j < i` has `ok[j]` and `s[j:i]` in the dictionary (a set). Only check j within the longest word's length of i.
</details>
