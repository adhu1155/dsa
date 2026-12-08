# 11 · Prefix Sums

> **Stage:** 03 Core Techniques · **Importance:** 🟠 High · **Prerequisites:** Arrays, Hash Maps
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **prefix sum** array stores the **running total** of an array: `prefix[i]` = sum of the first `i` elements.

```
nums   =    [3, 1, 4, 1, 5]
prefix = [0, 3, 4, 8, 9, 14]      # prefix[0] = 0 (empty prefix)
```

Once it's built in **O(n)**, the sum of **any range** `nums[l..r]` takes **O(1)**:

```
sum(nums[l..r]) = prefix[r + 1] - prefix[l]
```

Main uses:
1. **Fast range-sum queries** (many queries on a static array).
2. **Prefix sum + hash map:** count or find subarrays with a target sum, **even with negative numbers**.
3. **Difference arrays:** the reverse idea, for fast **range updates**.
4. The same trick extends to **2D grids**, **XOR**, **products** and **counts**.

## 2. Real-life example (daily things)

### 🚗 The car odometer

Your car's odometer shows the **total kilometres driven since the car was new**. Want to know how far you drove on Tuesday's trip? Don't add up every turn of the wheel. Just subtract:

```
distance of trip = odometer at the end − odometer at the start
```

The odometer *is* a prefix sum, and any trip's distance is one subtraction away.

### 🏦 Your bank passbook

Each line of a passbook shows the **running balance**. To find how much you spent between the 3rd and the 10th of the month:

```
spent = balance on the 2nd − balance on the 10th
```

You don't add up every transaction in between.

### 🛣️ Highway kilometre stones

Highway markers show the distance from the starting city: "KM 120", "KM 245". The distance between two towns is `245 − 120 = 125 km`, one subtraction.

### 📅 Difference array: marking a calendar for trips

You're tracking how many family members are away each day. For each trip, mark **+1 on the start day** and **−1 on the day after it ends**. Then walk through the calendar adding up the marks: the running total tells you how many people are away each day. Each trip took **two marks** no matter how long it was.

## 3. How it works (internals)

### Building it (1D)

```python
nums = [3, 1, 4, 1, 5]
n = len(nums)
prefix = [0] * (n + 1)
for i in range(n):
    prefix[i + 1] = prefix[i] + nums[i]
# prefix == [0, 3, 4, 8, 9, 14]
```

The **leading 0** means "sum of the empty prefix". It removes special cases for ranges that start at index 0.

### Range sum query

```
nums:   index   0  1  2  3  4
                3  1  4  1  5
prefix: index 0  1  2  3  4  5
              0  3  4  8  9  14

sum(nums[1..3]) = 1 + 4 + 1 = 6 = prefix[4] - prefix[1] = 9 - 3 ✅
```

### Prefix sum + hash map: subarray sum equals K

A subarray `nums[j..i]` sums to `K` exactly when:

```
prefix[i + 1] - prefix[j] = K   ⇔   prefix[j] = prefix[i + 1] - K
```

So as you sweep left to right with a running sum `cur`, ask: **"How many earlier prefix sums equal `cur - K`?"** A hash map of `prefix_sum → count` answers that in O(1).
- Start the map with `{0: 1}` (the empty prefix). Otherwise you miss subarrays that start at index 0.
- This works with **negative numbers**, where the sliding window fails.

### Variants of the same idea

| Variant | Key in the map | Problem |
|---|---|---|
| Sum equals K (count) | `prefix_sum → count` | Subarray Sum Equals K |
| Longest subarray with sum K | `prefix_sum → first index` | Maximum Size Subarray Sum Equals k |
| Divisible by K | `prefix_sum % K → count` | Subarray Sums Divisible by K |
| Equal 0s and 1s | Treat 0 as −1, then `prefix_sum → first index` | Contiguous Array |
| XOR equals K | `prefix_xor → count` | Count subarrays with XOR K |

### Difference array (range updates)

To add `v` to every element in `[l, r]` many times, then read the final array once:

```
diff[l]     += v
diff[r + 1] -= v
final = prefix sums of diff
```

Each update is O(1) and the final pass is O(n). It's the inverse of a prefix sum.

### 2D prefix sums

`P[r][c]` = the sum of the rectangle from `(0, 0)` to `(r-1, c-1)`.

```
Build:  P[r+1][c+1] = grid[r][c] + P[r][c+1] + P[r+1][c] - P[r][c]
Query rectangle (r1, c1)..(r2, c2):
        P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]
```

This is **inclusion–exclusion**: the top-left overlap gets subtracted twice, so it's added back once.

## 4. Operations & Complexity

| Operation | Without prefix | With prefix | Notes |
|---|---|---|---|
| Build prefix array | — | **O(n)** time, O(n) space | |
| One range-sum query | O(n) | **O(1)** | |
| q range-sum queries | O(n · q) | **O(n + q)** | |
| Count subarrays with sum K | O(n²) | **O(n)** with a hash map | Works with negatives |
| Range update (+v on [l, r]), u times, then read all | O(n · u) | **O(n + u)** with a difference array | |
| 2D build | — | O(R · C) | |
| 2D rectangle query | O(R · C) | **O(1)** | |
| Update one element, then query | O(1) update | O(n) rebuild | Use a Fenwick or segment tree (topic 42) |

## 5. When to use / When not to

**Use prefix sums when:**
- There are **many range-sum queries** on an array that **doesn't change**.
- You need to **count or find subarrays** whose sum (or XOR or remainder) meets a target, especially with **negative numbers**.
- You need **"sum of everything left of i"** and **"sum of everything right of i"** (pivot index, balance points).
- There are **many range increments** followed by a final read (difference array): bookings, car pooling, calendar overlaps.
- You need **rectangle sums** in a grid (images, heatmaps, game maps).

**Use something else when:**
- The array is **updated** between queries → Fenwick tree or segment tree (topic 42).
- You need the range **min or max** (not invertible by subtraction) → sparse table, segment tree, or a monotonic deque for sliding windows.
- All numbers are **non-negative** and you want the longest or shortest window → a **sliding window** (topic 10) is simpler and uses O(1) space.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Range sum queries** | `prefix[r+1] - prefix[l]` | Range Sum Query - Immutable |
| **Left sum vs right sum** | `right = total - left - nums[i]` | Find Pivot Index, Highest Altitude |
| **Prefix + count map** | Count earlier prefixes equal to `cur - k` | Subarray Sum Equals K, Binary Subarrays With Sum |
| **Prefix + first-index map** | Longest subarray: store the **first** index of each prefix | Contiguous Array |
| **Prefix modulo** | Equal remainders mean the difference is divisible by k | Subarray Sums Divisible by K, Continuous Subarray Sum |
| **Transform, then prefix** | Map values (0 → −1, odd → 1) before summing | Contiguous Array, Nice Subarrays |
| **Difference array** | `+v` at l, `−v` at r + 1, then prefix | Car Pooling, Corporate Flight Bookings |
| **2D prefix** | Inclusion–exclusion | Range Sum Query 2D, Matrix Block Sum |
| **Prefix XOR** | `xor(l..r) = px[r+1] ^ px[l]` | XOR Queries of a Subarray |
| **Prefix & suffix products** | Left product × right product | Product of Array Except Self (topic 03) |

## 7. Code template (Python)

```python
from collections import defaultdict
from itertools import accumulate


# ---------- 1D prefix sums ----------
def build_prefix(nums):
    prefix = [0] * (len(nums) + 1)
    for i, x in enumerate(nums):
        prefix[i + 1] = prefix[i] + x
    return prefix                       # same as [0, *accumulate(nums)]


def range_sum(prefix, l, r):
    """Sum of nums[l..r] inclusive."""
    return prefix[r + 1] - prefix[l]


# ---------- Left vs right sums ----------
def pivot_index(nums):
    total, left = sum(nums), 0
    for i, x in enumerate(nums):
        if left == total - left - x:
            return i
        left += x
    return -1


# ---------- Prefix + count map: subarrays summing to k ----------
def subarray_sum_equals_k(nums, k):
    seen = defaultdict(int)
    seen[0] = 1                         # the empty prefix
    cur = count = 0
    for x in nums:
        cur += x
        count += seen[cur - k]          # earlier prefixes that complete a sum of k
        seen[cur] += 1
    return count


# ---------- Prefix + first-index map: longest with equal 0s and 1s ----------
def longest_equal_01(nums):
    first = {0: -1}                     # prefix sum → first index where it appeared
    cur = best = 0
    for i, x in enumerate(nums):
        cur += 1 if x == 1 else -1
        if cur in first:
            best = max(best, i - first[cur])
        else:
            first[cur] = i              # only store the FIRST occurrence
    return best


# ---------- Prefix modulo ----------
def subarrays_div_by_k(nums, k):
    seen = defaultdict(int)
    seen[0] = 1
    cur = count = 0
    for x in nums:
        cur = (cur + x) % k             # Python's % is always non-negative for k > 0
        count += seen[cur]
        seen[cur] += 1
    return count


# ---------- Difference array: range updates ----------
def apply_range_updates(n, updates):
    """updates: list of (l, r, v), adding v to every index in [l, r]."""
    diff = [0] * (n + 1)
    for l, r, v in updates:
        diff[l] += v
        diff[r + 1] -= v
    return list(accumulate(diff[:n]))


def car_pooling(trips, capacity):
    """trips: [passengers, from, to]. Passengers leave at `to`."""
    diff = [0] * 1001
    for p, a, b in trips:
        diff[a] += p
        diff[b] -= p
    load = 0
    for change in diff:
        load += change
        if load > capacity:
            return False
    return True


# ---------- 2D prefix sums ----------
class Matrix2DSum:
    def __init__(self, grid):
        R, C = len(grid), len(grid[0])
        self.P = [[0] * (C + 1) for _ in range(R + 1)]
        for r in range(R):
            for c in range(C):
                self.P[r + 1][c + 1] = grid[r][c] + self.P[r][c + 1] + self.P[r + 1][c] - self.P[r][c]

    def query(self, r1, c1, r2, c2):
        P = self.P
        return P[r2 + 1][c2 + 1] - P[r1][c2 + 1] - P[r2 + 1][c1] + P[r1][c1]


# ---------- Prefix XOR ----------
def xor_queries(arr, queries):
    px = [0]
    for x in arr:
        px.append(px[-1] ^ x)
    return [px[r + 1] ^ px[l] for l, r in queries]


if __name__ == "__main__":
    p = build_prefix([3, 1, 4, 1, 5])
    assert p == [0, 3, 4, 8, 9, 14] == [0, *accumulate([3, 1, 4, 1, 5])]
    assert range_sum(p, 1, 3) == 6 and range_sum(p, 0, 4) == 14

    assert pivot_index([1, 7, 3, 6, 5, 6]) == 3 and pivot_index([1, 2, 3]) == -1
    assert subarray_sum_equals_k([1, 1, 1], 2) == 2
    assert subarray_sum_equals_k([1, -1, 0], 0) == 3          # negatives work
    assert longest_equal_01([0, 1, 0]) == 2 and longest_equal_01([0, 0, 1, 0, 0, 0, 1, 1]) == 6
    assert subarrays_div_by_k([4, 5, 0, -2, -3, 1], 5) == 7

    assert apply_range_updates(5, [(1, 3, 2), (2, 4, 3), (0, 2, -2)]) == [-2, 0, 3, 5, 3]
    assert not car_pooling([[2, 1, 5], [3, 3, 7]], 4) and car_pooling([[2, 1, 5], [3, 5, 7]], 3)

    m = Matrix2DSum([[3, 0, 1, 4, 2],
                     [5, 6, 3, 2, 1],
                     [1, 2, 0, 1, 5],
                     [4, 1, 0, 1, 7],
                     [1, 0, 3, 0, 5]])
    assert m.query(2, 1, 4, 3) == 8 and m.query(1, 1, 2, 2) == 11

    assert xor_queries([1, 3, 4, 8], [[0, 1], [1, 2], [0, 3], [3, 3]]) == [2, 7, 14, 8]
    print("all prefix sum examples passed")
```

## 8. Pitfalls & edge cases

- **Forgetting the leading 0** (`prefix[0] = 0`). Without it, ranges starting at index 0 need special handling.
- **Off-by-one in queries.** With a leading 0, use `prefix[r + 1] - prefix[l]`. Pick one convention and stick with it.
- **Forgetting `seen[0] = 1`** (or `first[0] = -1`) misses subarrays that start at index 0.
- **Count map vs first-index map.** For *counting*, increment the count every time. For *longest*, store only the **first** index and never overwrite it.
- **Update order in the hash map loop.** Check `seen[cur - k]` **before** adding the current `cur`, or you'll count an empty subarray when k = 0.
- **Negative modulo.** In Python, `-3 % 5 == 2`, which is what you want. In Java and C++, `-3 % 5 == -3`, so you need `((x % k) + k) % k`.
- **Difference array size.** Allocate `n + 1` so that `diff[r + 1]` exists when `r = n - 1`.
- **Overflow** isn't an issue in Python, but prefix sums of large values overflow 32-bit ints in other languages. Use 64-bit.
- **Mutable data.** If the array changes between queries, the prefix array goes stale. Use a Fenwick tree (topic 42).
- **Range min/max can't use subtraction.** Prefix sums only work for **invertible** operations (sum, XOR, and product without zeros).

## 9. Quick revision (cheat sheet)

- `prefix[i + 1] = prefix[i] + nums[i]`, starting from `prefix[0] = 0`.
- **Range sum** `[l, r]` = `prefix[r + 1] - prefix[l]` → O(1) after an O(n) build.
- **Subarray sum = k (works with negatives):** running `cur`, add `seen[cur - k]`, start with `seen = {0: 1}`.
- **Longest such subarray:** store the **first** index of each prefix, starting with `{0: -1}`.
- **Divisible by k:** use `cur % k` as the key.
- **0/1 balance:** map 0 → −1, then look for equal prefix sums.
- **Difference array:** `diff[l] += v`, `diff[r+1] -= v`, then a prefix pass → batch range updates.
- **2D:** inclusion–exclusion with an (R+1) × (C+1) table.
- Works for sum, XOR and count. Not for min or max. Mutable data → Fenwick or segment tree.
