# 38 · Dynamic Programming — Basics (Memoization, Tabulation)

> **Stage:** 07 Problem-Solving Paradigms · **Importance:** 🔴 Critical · **Prerequisites:** Recursion, Hash Maps
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Dynamic Programming (DP)** solves a problem by breaking it into **smaller subproblems**, solving each subproblem **once**, and **storing** the answer so it's never recomputed.

It applies when a problem has two properties:
1. **Overlapping subproblems:** the same smaller problem is needed again and again.
2. **Optimal substructure:** the best answer for the big problem is built from best answers to smaller ones.

```
fib(5) without DP — fib(3) computed 2×, fib(2) 3×, ...  → O(2ⁿ)

                 fib(5)
               /        \
          fib(4)        fib(3)  ← again
          /    \        /    \
     fib(3)  fib(2)  fib(2) fib(1)
     /   \
 fib(2) fib(1)

fib(5) with DP — each fib(k) computed once → O(n)
```

There are two ways to write it:
- **Memoization (top-down):** write the natural recursion, and cache results in a dict (`@cache`).
- **Tabulation (bottom-up):** fill a table from the smallest subproblem upwards with a loop.

DP is "**recursion + remembering**" or, equivalently, "**smart brute force**": it still considers every option, but never solves the same subproblem twice.

## 2. Real-life example (daily things)

**"What's 1 + 1 + 1 + 1 + 1?"** You count: 5. Now someone writes "+ 1" at the end. You instantly say 6. You didn't recount: you **remembered** the previous answer and built on it. That's DP in one sentence.

**Climbing the stairs to your flat.** You can take 1 or 2 steps at a time. "How many ways to reach step 10?" To land on step 10, your last move came from step 9 or step 8. So `ways(10) = ways(9) + ways(8)`. If you note each answer on a sticky note as you go up (step 1: 1 way, step 2: 2 ways, step 3: 3 ways, step 4: 5 ways…), each new step takes one addition. Without notes, you'd recompute the lower steps over and over.

**Robbing houses on a street (without alerting the neighbours).** You can't take from two adjacent houses. At each house, you decide: rob it (and add the best total from two houses back) or skip it (keep the best total from the previous house). `best[i] = max(best[i-1], best[i-2] + money[i])`. A notebook with one number per house solves it in one walk down the street.

**Google Maps caching your route.** If the best route from home to the office goes through the market, then the part from the market to the office is also the best route from the market to the office. Once the app knows it, it reuses it for anyone passing through the market. That's optimal substructure plus caching.

## 3. How it works (internals)

### The 5-step recipe (works for almost every DP problem)

1. **Define the state.** What does `dp[i]` (or `dp[i][j]`) *mean*, in words? E.g. "`dp[i]` = the max money from houses 0..i".
2. **Find the transition (recurrence).** How is `dp[i]` built from smaller states? Think about the **last decision**.
3. **Base cases.** The smallest states you know directly (`dp[0]`, `dp[1]`).
4. **Order of computation.** Make sure every state you read is computed before it's needed (usually increasing i).
5. **Answer.** Which state holds the final answer (`dp[n-1]`, `max(dp)`, `dp[m][n]`)?

### Memoization vs tabulation

```python
from functools import cache

@cache                                   # top-down
def climb(n):
    if n <= 1:
        return 1
    return climb(n - 1) + climb(n - 2)

def climb_table(n):                      # bottom-up
    dp = [1] * (n + 1)
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]
```

| | Memoization (top-down) | Tabulation (bottom-up) |
|---|---|---|
| How | Recursion + cache | Loops filling a table |
| Easy to write? | ✅ Translate the recurrence directly | Need the right loop order |
| Computes | Only the states actually needed | Every state |
| Recursion depth | ❌ Can hit Python's limit (~1000) | ✅ None |
| Space optimisation | Hard | ✅ Easy: keep only the last row(s) |
| Speed in Python | Slower (function calls) | Faster |

A good workflow: write the **memoized** version first (it's closest to how you think), then convert to **tabulation** if needed for speed or space.

### Space optimisation

If `dp[i]` only depends on `dp[i-1]` and `dp[i-2]`, you don't need the whole array: two variables are enough. For 2D grids where row r only needs row r − 1, keep one row: O(n) instead of O(m · n).

### Common state shapes

| Shape | Meaning | Example |
|---|---|---|
| `dp[i]` | Best/count for the prefix ending at (or up to) i | Climbing stairs, house robber, decode ways |
| `dp[i][j]` on a grid | Best/count to reach cell (i, j) | Unique paths, min path sum |
| `dp[i][j]` on two sequences | Answer for prefixes `a[:i]`, `b[:j]` | LCS, edit distance (topic 39) |
| `dp[i][j]` on an interval | Answer for the substring/subarray i..j | Palindromes, burst balloons |
| `dp[i][state]` | Prefix + a small extra state (holding a stock? last colour?) | Stock problems, paint house |
| `dp[mask]` | Subset of items as a bitmask | Small n ≤ 20 assignment |

## 4. Operations & Complexity

**Time = (number of states) × (work per transition).** **Space = number of states** (often reducible).

| Problem | States | Transition | Time | Space (optimised) |
|---|---|---|---|---|
| Fibonacci / climbing stairs | n | O(1) | O(n) | O(1) |
| House Robber | n | O(1) | O(n) | O(1) |
| Decode Ways | n | O(1) | O(n) | O(1) |
| Unique Paths (m × n grid) | m · n | O(1) | O(m · n) | O(n) |
| Min path sum / triangle | m · n | O(1) | O(m · n) | O(n) |
| Perfect squares | n | O(√n) | O(n √n) | O(n) |
| Maximal square | m · n | O(1) | O(m · n) | O(n) |

Compare: plain recursion for Fibonacci is O(2ⁿ) (actually O(φⁿ) ≈ O(1.618ⁿ)), DP is O(n). For n = 50 that's ~10¹⁰ calls versus 50.

## 5. When to use / When not to

✅ **Use DP when:**
- The problem asks for **count the ways**, **minimum / maximum**, **is it possible**, or **longest / shortest** something.
- Brute force would try overlapping choices (draw the recursion tree and look for repeated nodes).
- Each step is a **decision** (take / skip, go right / go down, use this coin or not) and later decisions depend only on a small summary of earlier ones (the state).
- The constraints are moderate: n up to ~10⁴ for O(n²), 10⁵–10⁶ for O(n).

❌ **Don't use DP when:**
- Subproblems **don't overlap** (merge sort, binary search). That's plain divide and conquer.
- You need **all** solutions listed, not a count or optimum: backtracking.
- A **greedy** choice is provably optimal (it's simpler and faster).
- The state would need to remember too much (the full path so far): the state space explodes.

## 6. Common patterns

| Pattern | Recurrence | Example problems |
|---|---|---|
| **Fibonacci-style** | `dp[i] = dp[i-1] + dp[i-2]` | 70, 509, 1137 |
| **Min cost to reach** | `dp[i] = cost[i] + min(dp[i-1], dp[i-2])` | 746 |
| **Take or skip (no adjacent)** | `dp[i] = max(dp[i-1], dp[i-2] + x[i])` | 198, 213, 740 |
| **Grid paths** | `dp[r][c] = dp[r-1][c] + dp[r][c-1]` | 62, 63 |
| **Grid min cost** | `dp[r][c] = grid[r][c] + min(up, left)` | 64, 120, 931 |
| **Decode / split a string** | `dp[i]` += `dp[i-1]` (1 char) + `dp[i-2]` (2 chars) | 91 |
| **Best ending here** | Track max and min ending at i | 53, 152 |
| **Square / shape in a grid** | `1 + min(up, left, diag)` | 221 |
| **Unbounded choices** | `dp[i] = min(dp[i - s] + 1)` over options s | 279 (and coin change, topic 39) |
| **State machine** | `hold[i]`, `free[i]` per day | 122, 309 (stocks) |

## 7. Code template (Python)

```python
from functools import cache


# ---------- 1. Fibonacci three ways ----------
@cache
def fib_memo(n):
    return n if n < 2 else fib_memo(n - 1) + fib_memo(n - 2)


def fib_table(n):
    if n < 2:
        return n
    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]


def fib_O1(n):
    a, b = 0, 1                              # fib(0), fib(1)
    for _ in range(n):
        a, b = b, a + b
    return a


# ---------- 2. Min Cost Climbing Stairs (LC 746) ----------
def min_cost_climbing_stairs(cost):
    prev2, prev1 = 0, 0                      # cost to stand on step i-2, i-1
    for i in range(2, len(cost) + 1):
        prev2, prev1 = prev1, min(prev1 + cost[i - 1], prev2 + cost[i - 2])
    return prev1


# ---------- 3. House Robber I & II (LC 198, 213) ----------
def rob(nums):
    take, skip = 0, 0                        # best if we rob / don't rob the previous house
    for x in nums:
        take, skip = skip + x, max(take, skip)
    return max(take, skip)


def rob_circle(nums):
    if len(nums) == 1:
        return nums[0]
    return max(rob(nums[1:]), rob(nums[:-1]))   # first and last can't both be robbed


# ---------- 4. Unique Paths with obstacles (LC 63): 1D rolling row ----------
def unique_paths_with_obstacles(grid):
    cols = len(grid[0])
    dp = [0] * cols
    dp[0] = 1
    for row in grid:
        for c in range(cols):
            if row[c] == 1:
                dp[c] = 0                    # blocked
            elif c > 0:
                dp[c] += dp[c - 1]           # dp[c] (from above) + dp[c-1] (from the left)
    return dp[-1]


# ---------- 5. Minimum Path Sum (LC 64) ----------
def min_path_sum(grid):
    rows, cols = len(grid), len(grid[0])
    dp = [[0] * cols for _ in range(rows)]
    for r in range(rows):
        for c in range(cols):
            if r == 0 and c == 0:
                dp[r][c] = grid[0][0]
            elif r == 0:
                dp[r][c] = dp[r][c - 1] + grid[r][c]
            elif c == 0:
                dp[r][c] = dp[r - 1][c] + grid[r][c]
            else:
                dp[r][c] = min(dp[r - 1][c], dp[r][c - 1]) + grid[r][c]
    return dp[-1][-1]


# ---------- 6. Decode Ways (LC 91) ----------
def num_decodings(s):
    prev2, prev1 = 1, 1 if s[0] != "0" else 0    # dp[i-2], dp[i-1]; dp[0] = 1 (empty)
    for i in range(1, len(s)):
        cur = 0
        if s[i] != "0":
            cur += prev1                     # decode s[i] alone
        if 10 <= int(s[i - 1:i + 1]) <= 26:
            cur += prev2                     # decode s[i-1:i+1] as a pair
        prev2, prev1 = prev1, cur
    return prev1


# ---------- 7. Maximum Product Subarray (LC 152): track max AND min ----------
def max_product(nums):
    best = cur_max = cur_min = nums[0]
    for x in nums[1:]:
        candidates = (x, x * cur_max, x * cur_min)   # a negative x flips max and min
        cur_max, cur_min = max(candidates), min(candidates)
        best = max(best, cur_max)
    return best


# ---------- 8. Maximal Square (LC 221) ----------
def maximal_square(matrix):
    rows, cols = len(matrix), len(matrix[0])
    dp = [[0] * (cols + 1) for _ in range(rows + 1)]   # padded: no edge cases
    side = 0
    for r in range(1, rows + 1):
        for c in range(1, cols + 1):
            if matrix[r - 1][c - 1] == "1":
                dp[r][c] = 1 + min(dp[r - 1][c], dp[r][c - 1], dp[r - 1][c - 1])
                side = max(side, dp[r][c])
    return side * side


# ---------- 9. Perfect Squares (LC 279): unbounded choices ----------
def num_squares(n):
    squares = [k * k for k in range(1, int(n ** 0.5) + 1)]
    dp = [0] + [float("inf")] * n
    for i in range(1, n + 1):
        for sq in squares:
            if sq > i:
                break
            dp[i] = min(dp[i], dp[i - sq] + 1)
    return dp[n]


if __name__ == "__main__":
    assert fib_memo(30) == fib_table(30) == fib_O1(30) == 832040
    assert fib_O1(0) == 0 and fib_table(1) == 1
    assert min_cost_climbing_stairs([10, 15, 20]) == 15
    assert min_cost_climbing_stairs([1, 100, 1, 1, 1, 100, 1, 1, 100, 1]) == 6
    assert rob([1, 2, 3, 1]) == 4 and rob([2, 7, 9, 3, 1]) == 12
    assert rob_circle([2, 3, 2]) == 3 and rob_circle([1, 2, 3, 1]) == 4 and rob_circle([5]) == 5
    assert unique_paths_with_obstacles([[0, 0, 0], [0, 1, 0], [0, 0, 0]]) == 2
    assert unique_paths_with_obstacles([[0] * 7 for _ in range(3)]) == 28
    assert min_path_sum([[1, 3, 1], [1, 5, 1], [4, 2, 1]]) == 7
    assert num_decodings("12") == 2 and num_decodings("226") == 3
    assert num_decodings("06") == 0 and num_decodings("10") == 1 and num_decodings("2101") == 1
    assert max_product([2, 3, -2, 4]) == 6 and max_product([-2, 0, -1]) == 0
    assert max_product([-2, 3, -4]) == 24
    assert maximal_square([list("10100"), list("10111"), list("11111"), list("10010")]) == 4
    assert num_squares(12) == 3 and num_squares(13) == 2
    print("all DP basics examples passed")
```

## 8. Pitfalls & edge cases

- **Not defining the state in words.** If you can't say what `dp[i]` means in one sentence, the recurrence will be wrong. Write it as a comment first.
- **Wrong base cases.** `dp[0]` for "ways" problems is usually **1** (one way to do nothing), and for "min cost" problems usually **0**. Getting this wrong shifts every answer.
- **Off-by-one between `dp` indices and input indices.** A padded table (size n + 1, `dp[i]` = answer for the first i items) avoids many `i - 1` edge cases.
- **Wrong loop order in tabulation.** Every state you read must already be filled. In 2D, check whether you need the row above, the cell to the left, or both.
- **Recursion limit with `@cache`.** Memoized recursion on n = 10⁴ hits Python's ~1000-frame limit. Use tabulation (or `sys.setrecursionlimit` carefully).
- **`@cache` with mutable arguments.** Lists aren't hashable. Pass indices or tuples, and define the memoized function inside the solving function so the cache resets per input.
- **Rolling arrays overwriting values you still need.** In 1D grid DP, iterating in the wrong direction reads the *new* value instead of the old one. Know which direction your recurrence needs (crucial for knapsack in topic 39).
- **Decode Ways zeros.** "0" can't be decoded alone, and "06" isn't a valid pair. Handle both checks.
- **Max Product negatives.** A negative number turns the smallest product into the largest. Track both max and min.

## 9. Quick revision (cheat sheet)

```
DP = overlapping subproblems + optimal substructure → solve each subproblem ONCE
Top-down: recursion + @cache     Bottom-up: loop fills dp[] from base cases
Time = #states × work per state   Space often → O(1) / one row

Recipe: 1 state (in words) · 2 transition (last decision) · 3 base cases
        4 order (dependencies first) · 5 answer location

Stairs/Fib:  dp[i] = dp[i-1] + dp[i-2]
Robber:      dp[i] = max(dp[i-1], dp[i-2] + x[i])
Grid paths:  dp[r][c] = dp[r-1][c] + dp[r][c-1]
Grid cost:   dp[r][c] = cost + min(up, left)
Decode:      dp[i] = (s[i]≠'0')·dp[i-1] + (10≤pair≤26)·dp[i-2]
Max product: track max AND min ending here
Square:      1 + min(up, left, diag)
"ways" base = 1, "min cost" base = 0
```
