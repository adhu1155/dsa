# 38 · Dynamic Programming — Basics (Memoization, Tabulation) — Practice Problems

> **Stage:** 07 Problem-Solving Paradigms · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

For every problem, write the **state in words** and the **recurrence** in the Notes column before you code. Solve the first few both ways (memoized, then tabulated).

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | P1 · From recursion to table | Easy | Memo → tabulation → O(1) | [↓](#p1--from-recursion-to-table) | ⬜ | | |
| 2 | 509 · Fibonacci Number | Easy | Fibonacci-style | [LeetCode](https://leetcode.com/problems/fibonacci-number/) | ⬜ | | All 3 versions |
| 3 | 70 · Climbing Stairs | Easy | Fibonacci-style | [LeetCode](https://leetcode.com/problems/climbing-stairs/) | ⬜ | | ⭐ Classic |
| 4 | 1137 · N-th Tribonacci Number | Easy | Three previous states | [LeetCode](https://leetcode.com/problems/n-th-tribonacci-number/) | ⬜ | | |
| 5 | 746 · Min Cost Climbing Stairs | Easy | Min cost to reach | [LeetCode](https://leetcode.com/problems/min-cost-climbing-stairs/) | ⬜ | | |
| 6 | 198 · House Robber | Medium | Take or skip | [LeetCode](https://leetcode.com/problems/house-robber/) | ⬜ | | ⭐ Classic |
| 7 | 213 · House Robber II | Medium | Circle → two linear runs | [LeetCode](https://leetcode.com/problems/house-robber-ii/) | ⬜ | | |
| 8 | 740 · Delete and Earn | Medium | Reduce to House Robber | [LeetCode](https://leetcode.com/problems/delete-and-earn/) | ⬜ | | |
| 9 | 62 · Unique Paths | Medium | Grid paths | [LeetCode](https://leetcode.com/problems/unique-paths/) | ⬜ | | |
| 10 | 63 · Unique Paths II | Medium | Grid paths + obstacles | [LeetCode](https://leetcode.com/problems/unique-paths-ii/) | ⬜ | | |
| 11 | 64 · Minimum Path Sum | Medium | Grid min cost | [LeetCode](https://leetcode.com/problems/minimum-path-sum/) | ⬜ | | |
| 12 | 120 · Triangle | Medium | Bottom-up from the last row | [LeetCode](https://leetcode.com/problems/triangle/) | ⬜ | | |
| 13 | 931 · Minimum Falling Path Sum | Medium | Grid min cost, 3 parents | [LeetCode](https://leetcode.com/problems/minimum-falling-path-sum/) | ⬜ | | |
| 14 | 91 · Decode Ways | Medium | Split a string | [LeetCode](https://leetcode.com/problems/decode-ways/) | ⬜ | | ⭐ Classic |
| 15 | 152 · Maximum Product Subarray | Medium | Track max and min | [LeetCode](https://leetcode.com/problems/maximum-product-subarray/) | ⬜ | | |
| 16 | 221 · Maximal Square | Medium | 1 + min of 3 neighbours | [LeetCode](https://leetcode.com/problems/maximal-square/) | ⬜ | | |
| 17 | 279 · Perfect Squares | Medium | Unbounded choices | [LeetCode](https://leetcode.com/problems/perfect-squares/) | ⬜ | | Warm-up for Coin Change |
| 18 | 309 · Best Time to Buy and Sell Stock with Cooldown | Medium | State machine | [LeetCode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### P1 · From recursion to table

You can climb **1, 2 or 3** steps at a time. `ways(n)` = the number of distinct ways to reach step n.

1. Write the recurrence and base cases.
2. Fill a table for n = 0 … 7.
3. How many calls does plain recursion make for `ways(5)`? (Count every call, including base cases.)
4. Write the O(1)-space version in Python.

<details><summary>Answer</summary>

1. `ways(n) = ways(n-1) + ways(n-2) + ways(n-3)`, with `ways(0) = 1` (standing still is one way), and `ways(negative) = 0`. Equivalently: `ways(0) = 1, ways(1) = 1, ways(2) = 2`.
2. | n | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
   |---|---|---|---|---|---|---|---|---|
   | ways | 1 | 1 | 2 | 4 | 7 | 13 | 24 | 44 |
3. With base cases `n ≤ 0` returning 1 or 0 directly: let C(n) be the call count, with C(n) = 1 for n ≤ 0. Then C(1) = 1 + C(0) + C(-1) + C(-2) = 4, C(2) = 1 + 4 + 1 + 1 = 7, C(3) = 1 + 7 + 4 + 1 = 13, C(4) = 1 + 13 + 7 + 4 = 25, C(5) = 1 + 25 + 13 + 7 = **46 calls**, versus 6 table entries. It grows exponentially.
4. ```python
   def ways(n):
       a, b, c = 0, 0, 1          # ways(n-3), ways(n-2), ways(n-1) starting at n = 0
       for _ in range(n):
           a, b, c = b, c, a + b + c
       return c
   ```
   Check: `ways(0) = 1`, `ways(3) = 4`, `ways(7) = 44`.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · Climbing Stairs</summary>

To reach step n, your last move was from n − 1 or n − 2. `dp[n] = dp[n-1] + dp[n-2]`, with `dp[0] = dp[1] = 1`.
</details>

<details><summary>5 · Min Cost Climbing Stairs</summary>

`dp[i]` = the cheapest cost to stand on step i (the top is step n). `dp[i] = min(dp[i-1] + cost[i-1], dp[i-2] + cost[i-2])`, with `dp[0] = dp[1] = 0`.
</details>

<details><summary>6 · House Robber</summary>

`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`: skip house i, or rob it and add the best from two houses back. Two variables suffice.
</details>

<details><summary>7 · House Robber II</summary>

The first and last houses are neighbours. Run House Robber on `nums[1:]` and on `nums[:-1]`, and take the max. Handle a single house separately.
</details>

<details><summary>8 · Delete and Earn</summary>

Taking value v earns `v × count[v]` and forbids v − 1 and v + 1. Build `points[v] = v × count[v]` for v = 0..max, then it's exactly House Robber on `points`.
</details>

<details><summary>9 · Unique Paths</summary>

`dp[r][c] = dp[r-1][c] + dp[r][c-1]`, with the first row and column all 1. One rolling row is enough. (There's also a maths answer: C(m + n − 2, m − 1).)
</details>

<details><summary>12 · Triangle</summary>

Go **bottom-up**: start with the last row, and for each row above, `dp[c] = tri[r][c] + min(dp[c], dp[c+1])`. The answer ends up in `dp[0]`, with no edge cases.
</details>

<details><summary>13 · Minimum Falling Path Sum</summary>

`dp[r][c] = matrix[r][c] + min(dp[r-1][c-1], dp[r-1][c], dp[r-1][c+1])`, skipping out-of-range columns. The answer is `min(dp[-1])`.
</details>

<details><summary>14 · Decode Ways</summary>

`dp[i]` = the number of ways to decode the first i characters. Add `dp[i-1]` if `s[i-1] != '0'`, and add `dp[i-2]` if `s[i-2:i]` is between "10" and "26". `dp[0] = 1`.
</details>

<details><summary>15 · Maximum Product Subarray</summary>

Keep both the max and min product ending at i, because a negative number swaps them. The candidates are `x`, `x × max`, `x × min`.
</details>

<details><summary>16 · Maximal Square</summary>

`dp[r][c]` = the side of the largest all-1 square with its bottom-right corner at (r, c) = `1 + min(top, left, top-left)` if the cell is 1. The answer is the max side squared.
</details>

<details><summary>17 · Perfect Squares</summary>

`dp[i] = 1 + min(dp[i - k²])` over all k² ≤ i, with `dp[0] = 0`. Same shape as Coin Change (topic 39).
</details>

<details><summary>18 · Stock with Cooldown</summary>

Three states per day: `hold` (own a share), `sold` (just sold today), `rest` (no share, free to buy). `hold = max(hold, rest - price)`, `sold = hold + price`, `rest = max(rest, sold_yesterday)`. The answer is `max(sold, rest)`.
</details>
