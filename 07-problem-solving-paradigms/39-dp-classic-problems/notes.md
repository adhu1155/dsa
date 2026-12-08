# 39 · DP — Classic Problems (Knapsack, LCS, Edit Distance, Coin Change, LIS)

> **Stage:** 07 Problem-Solving Paradigms · **Importance:** 🟠 High · **Prerequisites:** DP Basics
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A handful of **classic DP problems** act as templates for hundreds of others. Learn these five families and most interview DP problems become "which template is this?"

| Family | Question | State | Recurrence (core idea) |
|---|---|---|---|
| **0/1 Knapsack** | Best value with capacity W, each item once | `dp[w]` = best value with capacity w | `max(dp[w], dp[w - wt] + val)`, loop w **downwards** |
| **Unbounded knapsack / Coin Change** | Fewest coins / number of ways, coins reusable | `dp[a]` = answer for amount a | `min(dp[a], dp[a - coin] + 1)`, loop a **upwards** |
| **LCS** (Longest Common Subsequence) | Longest sequence common to two strings | `dp[i][j]` for prefixes `a[:i]`, `b[:j]` | Match → `1 + dp[i-1][j-1]`, else `max(dp[i-1][j], dp[i][j-1])` |
| **Edit Distance** | Fewest insert/delete/replace to turn a into b | `dp[i][j]` for prefixes | Match → `dp[i-1][j-1]`, else `1 + min(three neighbours)` |
| **LIS** (Longest Increasing Subsequence) | Longest strictly increasing subsequence | `dp[i]` = LIS ending at i | `1 + max(dp[j])` for j < i with `a[j] < a[i]`; or O(n log n) with binary search |

A **subsequence** keeps the order but may skip elements ("ace" is a subsequence of "abcde"). A **substring/subarray** must be contiguous.

## 2. Real-life example (daily things)

**Packing a trekking bag (0/1 knapsack).** Your bag holds 10 kg. Each item has a weight and a "usefulness" score: tent 5 kg/9, stove 3 kg/5, camera 2 kg/4, books 4 kg/3. You can take an item or leave it, not half a tent. Greedy by "most useful per kg" can fail. DP asks, for every capacity from 0 to 10 kg: "what's the best I can do with the items considered so far?"

**Paying with coins at a toll booth (coin change).** You need ₹18 using coins of ₹1, ₹5 and ₹7 (strange coins, but it happens with tokens or vouchers). Greedy takes 7 + 7 + 1 + 1 + 1 + 1 = 6 coins. DP finds 7 + 5 + 5 + 1 = 4 coins. DP builds the answer for ₹1, ₹2, …, ₹18 in turn, each from smaller amounts.

**Comparing two versions of an essay (LCS / diff).** Git's `diff` and Word's "track changes" find the **longest common subsequence** of lines: what stayed the same. Everything else is shown as added or removed.

**Phone autocorrect (edit distance).** You type "teh". The phone finds dictionary words with the smallest edit distance: "the" (1 swap = 2 edits, or 1 with transposition), "ten" (1 replace). Spell-checkers, DNA comparison and fuzzy search all use edit distance.

**Stacking boxes or Russian dolls (LIS).** You want the tallest stack of boxes where each box is strictly smaller than the one below it. Sort by one dimension, then find the longest increasing sequence in the other: LIS (LeetCode 354 Russian Doll Envelopes).

**Your daily step count streak (LIS).** "What's the longest run of days, not necessarily consecutive, where my step count kept rising?" That's LIS on your step history.

## 3. How it works (internals)

### 0/1 Knapsack

2D state: `dp[i][w]` = best value using the first i items with capacity w.
```
dp[i][w] = max(dp[i-1][w],                      ← skip item i
               dp[i-1][w - wt[i]] + val[i])     ← take item i (if it fits)
```
**1D compression:** keep one row, and loop **w from W down to wt[i]**. Going downwards means `dp[w - wt]` still holds the previous item's row, so each item is used at most once. Looping upwards would let the same item be added again (that's the unbounded version).

**Trace:** items (wt, val) = (1, 1), (3, 4), (4, 5), W = 7.

| after item | w=0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| none | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| (1, 1) | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| (3, 4) | 0 | 1 | 1 | 4 | 5 | 5 | 5 | 5 |
| (4, 5) | 0 | 1 | 1 | 4 | 5 | 6 | 6 | **9** |

The answer is 9: take the 3 kg and the 4 kg items.

**Subset sum / partition** is knapsack with booleans: `can[s] |= can[s - x]`, looping s downwards.

### Coin Change (unbounded)

- **Fewest coins:** `dp[a] = min(dp[a], dp[a - c] + 1)`, `dp[0] = 0`, everything else ∞.
- **Number of ways (combinations):** `ways[a] += ways[a - c]`, `ways[0] = 1`. Put **coins in the outer loop** and amounts in the inner loop. Swapping the loops counts *orderings* (1 + 2 and 2 + 1 counted separately), which is a different problem (Combination Sum IV).

### LCS

```
         ""  a  c  e
     ""   0  0  0  0
     a    0  1  1  1      a == a → 1 + diag
     b    0  1  1  1      b ≠ c  → max(up, left)
     c    0  1  2  2      c == c → 1 + diag
     d    0  1  2  2
     e    0  1  2  3      e == e → 1 + diag
LCS("abcde", "ace") = 3
```
Pad with an empty row and column (index 0 = empty prefix), so base cases are 0 automatically.

### Edit Distance

`dp[i][j]` = edits to turn `a[:i]` into `b[:j]`.
- Base: `dp[i][0] = i` (delete everything), `dp[0][j] = j` (insert everything).
- If `a[i-1] == b[j-1]`: `dp[i][j] = dp[i-1][j-1]` (free).
- Else: `1 + min(dp[i-1][j]` (delete), `dp[i][j-1]` (insert), `dp[i-1][j-1]` (replace)`)`.

### LIS: O(n²) and O(n log n)

**O(n²):** `dp[i] = 1 + max(dp[j] for j < i if a[j] < a[i])`, answer `max(dp)`.

**O(n log n) "patience sorting":** keep `tails`, where `tails[k]` = the **smallest possible tail** of an increasing subsequence of length k + 1. For each x, binary-search the first tail ≥ x and replace it (or append if x is bigger than all).

```
a = [10, 9, 2, 5, 3, 7, 101, 18]
10 → [10]   9 → [9]   2 → [2]   5 → [2,5]   3 → [2,3]   7 → [2,3,7]
101 → [2,3,7,101]   18 → [2,3,7,18]          length 4
```
`tails` isn't itself an LIS, but its **length** is always correct.

## 4. Operations & Complexity

| Problem | Time | Space (optimised) |
|---|---|---|
| 0/1 Knapsack (n items, capacity W) | O(n · W) | O(W) |
| Subset sum / Partition Equal Subset Sum | O(n · S) | O(S) |
| Coin Change, fewest coins (k coins, amount A) | O(k · A) | O(A) |
| Coin Change II, number of ways | O(k · A) | O(A) |
| LCS (lengths m, n) | O(m · n) | O(min(m, n)) |
| Edit Distance | O(m · n) | O(min(m, n)) |
| LIS, simple | O(n²) | O(n) |
| LIS, binary search | **O(n log n)** | O(n) |
| Word Break (n chars, dictionary) | O(n · L) checks of up to L chars (L = longest word) | O(n) |
| Longest Palindromic Subsequence | O(n²) | O(n) |

Note: O(n · W) is **pseudo-polynomial**: polynomial in the *value* of W, not its number of digits. Knapsack with W = 10⁹ is infeasible this way.

## 5. When to use / When not to

✅ **Recognise the family:**
- "Choose items with a weight limit, each once" / "split into two equal-sum halves" / "assign + or − to reach a target" → **0/1 knapsack**.
- "Unlimited supply", "fewest coins", "number of ways to make an amount" → **unbounded knapsack / coin change**.
- **Two strings**, "common", "matching", "minimum deletions to make equal" → **LCS family**.
- Two strings, "convert", "operations", "similarity" → **edit distance**.
- "Longest increasing/chain/nested", "sort then sequence" → **LIS**.
- "Can the string be split into dictionary words?" → **word break** (prefix DP).

❌ **Watch out:**
- Fractional items → greedy, not DP (topic 37).
- Huge capacity/amount (10⁹) → pseudo-polynomial DP is too slow. Look for maths, greedy, or meet-in-the-middle.
- "List all the combinations" → backtracking (topic 36). DP gives counts or optima.
- Contiguous **substring/subarray** problems often have a different, simpler recurrence (Kadane, sliding window, "longest common substring" resets to 0 on a mismatch).

## 6. Common patterns

| Pattern | Reduces to | Example problems |
|---|---|---|
| **Partition into two equal halves** | Subset sum to total / 2 | 416 |
| **Assign + / − to reach a target** | Subset sum to (total + target) / 2 | 494 Target Sum |
| **Last stone weight II** | Subset sum closest to total / 2 | 1049 |
| **Two-resource knapsack** | `dp[zeros][ones]`, both downwards | 474 Ones and Zeroes |
| **Fewest coins** | Unbounded, min | 322, 279 |
| **Count combinations** | Unbounded, coins outer | 518 |
| **Count orderings** | Amount outer, coins inner | 377 Combination Sum IV |
| **LCS** | 2D prefixes | 1143, 583 (deletions = m + n − 2·LCS), 1035 |
| **Edit distance** | 2D prefixes, 3 operations | 72, 712 |
| **Palindromic subsequence** | LCS of s and reversed s | 516, 1312 |
| **LIS** | O(n log n) tails | 300, 354 (sort + LIS), 1671 |
| **Number of LIS** | LIS + count array | 673 |
| **Word Break** | `dp[i]` = can the prefix of length i be split | 139 |

## 7. Code template (Python)

```python
from bisect import bisect_left


# ---------- 1. 0/1 Knapsack (1D, loop capacity DOWN) ----------
def knapsack_01(weights, values, capacity):
    dp = [0] * (capacity + 1)
    for wt, val in zip(weights, values):
        for w in range(capacity, wt - 1, -1):     # downwards: each item once
            dp[w] = max(dp[w], dp[w - wt] + val)
    return dp[capacity]


# ---------- 2. Partition Equal Subset Sum (LC 416): boolean knapsack ----------
def can_partition(nums):
    total = sum(nums)
    if total % 2:
        return False
    target = total // 2
    can = [True] + [False] * target
    for x in nums:
        for s in range(target, x - 1, -1):
            can[s] = can[s] or can[s - x]
    return can[target]


# ---------- 3. Target Sum (LC 494): count subsets reaching a sum ----------
def find_target_sum_ways(nums, target):
    total = sum(nums)
    if abs(target) > total or (total + target) % 2:
        return 0
    need = (total + target) // 2                   # the "+" group must sum to this
    ways = [1] + [0] * need
    for x in nums:
        for s in range(need, x - 1, -1):
            ways[s] += ways[s - x]
    return ways[need]


# ---------- 4. Coin Change (LC 322): fewest coins, loop amount UP ----------
def coin_change(coins, amount):
    INF = amount + 1                               # more than any possible answer
    dp = [0] + [INF] * amount
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] + 1 < dp[a]:
                dp[a] = dp[a - c] + 1
    return dp[amount] if dp[amount] != INF else -1


# ---------- 5. Coin Change II (LC 518): number of combinations ----------
def change(amount, coins):
    ways = [1] + [0] * amount
    for c in coins:                                # coins OUTER → combinations, not orderings
        for a in range(c, amount + 1):
            ways[a] += ways[a - c]
    return ways[amount]


# ---------- 6. LCS (LC 1143) ----------
def lcs(a, b):
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[m][n]


def lcs_string(a, b):
    """Rebuild one actual LCS by walking the table backwards."""
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            dp[i][j] = dp[i - 1][j - 1] + 1 if a[i - 1] == b[j - 1] else max(dp[i - 1][j], dp[i][j - 1])
    out, i, j = [], m, n
    while i and j:
        if a[i - 1] == b[j - 1]:
            out.append(a[i - 1]); i -= 1; j -= 1
        elif dp[i - 1][j] >= dp[i][j - 1]:
            i -= 1
        else:
            j -= 1
    return "".join(reversed(out))


# ---------- 7. Edit Distance (LC 72), one rolling row ----------
def edit_distance(a, b):
    m, n = len(a), len(b)
    prev = list(range(n + 1))                      # dp[0][j] = j
    for i in range(1, m + 1):
        cur = [i] + [0] * n                        # dp[i][0] = i
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                cur[j] = prev[j - 1]
            else:
                cur[j] = 1 + min(prev[j],          # delete a[i-1]
                                 cur[j - 1],       # insert b[j-1]
                                 prev[j - 1])      # replace
        prev = cur
    return prev[n]


# ---------- 8. LIS: O(n²) and O(n log n) (LC 300) ----------
def lis_quadratic(nums):
    dp = [1] * len(nums)
    for i in range(len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp, default=0)


def lis(nums):
    tails = []
    for x in nums:
        k = bisect_left(tails, x)                 # first tail >= x (strictly increasing)
        if k == len(tails):
            tails.append(x)
        else:
            tails[k] = x                          # a smaller tail for length k+1
    return len(tails)


# ---------- 9. Word Break (LC 139) ----------
def word_break(s, word_dict):
    words = set(word_dict)
    max_len = max(map(len, words), default=0)
    ok = [True] + [False] * len(s)                # ok[i]: s[:i] can be split
    for i in range(1, len(s) + 1):
        for j in range(max(0, i - max_len), i):
            if ok[j] and s[j:i] in words:
                ok[i] = True
                break
    return ok[len(s)]


# ---------- 10. Longest Palindromic Subsequence (LC 516) = LCS(s, reversed s) ----------
def longest_palindrome_subseq(s):
    return lcs(s, s[::-1])


if __name__ == "__main__":
    assert knapsack_01([1, 3, 4], [1, 4, 5], 7) == 9
    assert knapsack_01([5, 3, 2, 4], [9, 5, 4, 3], 10) == 18     # tent + stove + camera
    assert can_partition([1, 5, 11, 5]) and not can_partition([1, 2, 3, 5])
    assert find_target_sum_ways([1, 1, 1, 1, 1], 3) == 5 and find_target_sum_ways([1], 2) == 0
    assert coin_change([1, 2, 5], 11) == 3 and coin_change([2], 3) == -1 and coin_change([1], 0) == 0
    assert coin_change([1, 5, 7], 18) == 4
    assert change(5, [1, 2, 5]) == 4 and change(3, [2]) == 0 and change(0, [7]) == 1
    assert lcs("abcde", "ace") == 3 and lcs("abc", "def") == 0
    assert lcs_string("abcde", "ace") == "ace"
    assert edit_distance("horse", "ros") == 3 and edit_distance("intention", "execution") == 5
    assert edit_distance("", "abc") == 3
    nums = [10, 9, 2, 5, 3, 7, 101, 18]
    assert lis(nums) == lis_quadratic(nums) == 4
    assert lis([7, 7, 7, 7]) == 1 and lis([]) == 0
    assert word_break("leetcode", ["leet", "code"]) and not word_break("catsandog", ["cats", "dog", "sand", "and", "cat"])
    assert longest_palindrome_subseq("bbbab") == 4
    print("all DP classic examples passed")
```

## 8. Pitfalls & edge cases

- **Knapsack loop direction.** 0/1 knapsack in 1D must loop capacity **downwards**. Upwards silently turns it into the unbounded version (items reused).
- **Coin Change II loop order.** Coins outside, amounts inside = **combinations**. Amounts outside = **orderings** (377). Mixing them up is the most common bug here.
- **Unreachable amounts.** Initialise with ∞ (or `amount + 1`), and return -1 if it's still ∞. Using 0 makes "impossible" look like "free".
- **Base cases.** `ways[0] = 1` (one way to make 0: no coins). `dp[0] = 0` for fewest coins. `dp[i][0] = i` and `dp[0][j] = j` for edit distance.
- **Index shift in 2D string DP.** With a padded table, `dp[i][j]` refers to `a[i-1]` and `b[j-1]`. Forgetting the −1 compares the wrong characters.
- **Subsequence vs substring.** LCS allows gaps. *Longest common substring* resets to 0 on a mismatch and takes the max over the table.
- **LIS strict vs non-decreasing.** `bisect_left` gives strictly increasing; `bisect_right` gives non-decreasing.
- **The `tails` array isn't the LIS.** Only its length is meaningful. To reconstruct the sequence, store parent indices.
- **Target Sum parity.** If `(total + target)` is odd or `|target| > total`, the answer is 0. Zeros in `nums` are handled correctly by the counting DP (each zero doubles the ways).
- **Pseudo-polynomial blow-up.** O(n · W) with W = 10⁹ won't run. Check the constraints.

## 9. Quick revision (cheat sheet)

```
0/1 knapsack:  for item: for w in range(W, wt-1, -1): dp[w] = max(dp[w], dp[w-wt] + val)   ← DOWN
Subset sum:    can[s] |= can[s-x] (DOWN) · partition: target = total/2
Target sum:    count subsets summing to (total + target) / 2
Coin change:   dp[a] = min(dp[a], dp[a-c] + 1), dp[0]=0, rest ∞   ← UP (reuse)
Coin ways:     coins OUTER, amount inner: ways[a] += ways[a-c], ways[0]=1
LCS:           match → 1 + diag, else max(up, left)
Edit distance: match → diag, else 1 + min(up=delete, left=insert, diag=replace)
               base dp[i][0]=i, dp[0][j]=j
LIS:           tails + bisect_left → O(n log n); length only
Word break:    ok[i] = any(ok[j] and s[j:i] in words)
Palindromic subsequence = LCS(s, s[::-1])
```
