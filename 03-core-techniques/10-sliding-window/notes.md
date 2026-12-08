# 10 · Sliding Window

> **Stage:** 03 Core Techniques · **Importance:** 🔴 Critical · **Prerequisites:** Two Pointers, Hash Maps
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

The **sliding window** technique processes a **contiguous block** (a "window") of an array or string. You **slide** it forward one step at a time and **update** the result incrementally, instead of recomputing from scratch.

- The window is the range `[left, right]`.
- When `right` moves forward, one element **enters**. When `left` moves forward, one element **leaves**.
- You keep a small **state** (a sum, a count, a hash map of frequencies) that you update in O(1) per step.

It turns problems about **"subarrays / substrings with property X"** from O(n²) or O(n³) into **O(n)**.

There are two kinds:
| Kind | Window size | Example |
|---|---|---|
| **Fixed-size** | Always `k` | "Max sum of any 3 consecutive days" |
| **Variable-size** | Grows and shrinks according to a condition | "Longest substring with no repeating characters" |

It's a specialised form of **same-direction two pointers** (topic 09): both `left` and `right` only ever move forward.

## 2. Real-life example (daily things)

### 👟 Your 7-day step average

Your fitness band shows the **average steps over the last 7 days**. Each morning it doesn't re-add all 7 days. It does two things:
- **adds** today's steps, and
- **subtracts** the steps from 8 days ago, the day that just fell out of the window.

That's a **fixed-size sliding window**: two quick updates per day, however long the history is.

### 🚆 Looking out of a train window

From your seat, the window frame shows **a few trees at a time**. As the train moves, one new tree appears on the right and one disappears on the left. You never "re-look" at the whole forest. You just notice what enters and what leaves.

### 🐛 A caterpillar crawling (variable-size window)

A caterpillar **stretches its head forward** (the window grows on the right), and when it's stretched too far, it **pulls its tail in** (the window shrinks on the left). Head and tail both only move **forward**.

Say you're reading a playlist and want the **longest stretch of songs with no repeated artist**:
- Keep adding songs at the front (head).
- When an artist repeats, drop songs from the back (tail) until the repeat is gone.
- Track the longest stretch you've seen.

### 🛒 A budget for consecutive shop stalls

At a street market you want to buy from **consecutive stalls** while spending **at most ₹500**. Walk forward adding stalls. When the total goes over ₹500, drop stalls from the start of your stretch until you're back under budget.

## 3. How it works (internals)

### Fixed-size window

```
nums = [2, 1, 5, 1, 3, 2],  k = 3

[2  1  5] 1  3  2   sum = 8
 2 [1  5  1] 3  2   sum = 8 - 2 + 1 = 7
 2  1 [5  1  3] 2   sum = 7 - 1 + 3 = 9   ← max
 2  1  5 [1  3  2]  sum = 9 - 5 + 2 = 6
```

Each slide: **add the entering element, remove the leaving element**. O(1) per step, O(n) total.

### Variable-size window: the expand/shrink loop

```
for right in range(n):            # 1. EXPAND: include nums[right]
    add nums[right] to state
    while window is INVALID:      # 2. SHRINK until valid again
        remove nums[left] from state
        left += 1
    update answer with window [left, right]   # 3. RECORD
```

### Why it's O(n) even with a nested `while`

`left` and `right` each move from 0 to n **at most once**. Every element is added once and removed at most once, so the total work is O(2n) = **O(n)**. This is amortized analysis (topic 02).

### When does the window technique work?

The condition must be **monotonic**: if a window is invalid, then **every larger window containing it is also invalid** (or the reverse). That's what lets you shrink from the left safely.
- ✅ "Sum ≤ K" with **non-negative** numbers: adding elements only increases the sum.
- ✅ "At most K distinct characters": adding characters never reduces the distinct count.
- ❌ "Sum == K" with **negative numbers**: adding an element can make the sum smaller, so shrinking might discard a valid answer. Use **prefix sums + hash map** instead (topic 11).

### Two goals, two shapes

| Goal | When to record the answer |
|---|---|
| **Longest** valid window | After shrinking, the window is valid, so record `right - left + 1` |
| **Shortest** valid window | *Inside* the shrink loop, while it's still valid, record it, then shrink |

### "Exactly K" = "At most K" − "At most (K − 1)"

Counting subarrays with **exactly** K of something is hard to do directly because the condition isn't monotonic. Counting subarrays with **at most** K is easy (each `right` adds `right - left + 1` subarrays). Subtract the two counts.

## 4. Operations & Complexity

| Problem | Brute force | Sliding window | Space |
|---|---|---|---|
| Max sum of a size-k subarray | O(n·k) | **O(n)** | O(1) |
| Longest substring without repeats | O(n³) / O(n²) | **O(n)** | O(min(n, alphabet)) |
| Shortest subarray with sum ≥ target (positives) | O(n²) | **O(n)** | O(1) |
| Find all anagrams of p in s | O(n·m) | **O(n)** | O(alphabet) |
| Minimum window substring | O(n²·m) | **O(n + m)** | O(alphabet) |
| Sliding window maximum | O(n·k) | **O(n)** with a monotonic deque (topic 08) | O(k) |
| Count subarrays with exactly K distinct | O(n²) | **O(n)** via the at-most trick | O(K) |

## 5. When to use / When not to

**Strong signals for a sliding window:**
- The problem says **"contiguous subarray"** or **"substring"** (not "subsequence").
- It asks for the **longest / shortest / maximum / minimum / count** of windows meeting a condition.
- A **fixed size k** is given ("every window of size k", "k consecutive days").
- The condition is **monotonic** as the window grows: sums of non-negative numbers, counts of distinct items, "at most K replacements".

**Use something else when:**
- It's about **subsequences** (not contiguous) → DP (topics 38–39) or two pointers.
- The **array has negatives** and you need an exact sum → prefix sums + hash map (topic 11).
- You need **pairs** anywhere in a sorted array → opposite-ends two pointers (topic 09).
- You need many **arbitrary range queries** → prefix sums (topic 11) or a segment tree (topic 42).

## 6. Common patterns

| Pattern | State kept | Example problems |
|---|---|---|
| **Fixed window, running sum** | `window_sum` | Maximum Average Subarray I, Max Vowels in Substring |
| **Fixed window, frequency match** | Counter of the window vs counter of the target | Permutation in String, Find All Anagrams |
| **Fixed window, "seen within k"** | Set of the last k elements | Contains Duplicate II |
| **Variable, longest with a constraint** | Counter / last-seen index | Longest Substring Without Repeating, Fruit Into Baskets, Max Consecutive Ones III |
| **Variable, longest with a budget** | `max_freq` + window length | Longest Repeating Character Replacement |
| **Variable, shortest meeting a target** | Sum or "need" counter | Minimum Size Subarray Sum, Minimum Window Substring |
| **Count subarrays (at most K)** | Add `right - left + 1` for each `right` | Subarray Product Less Than K, Binary Subarrays With Sum |
| **Exactly K = atMost(K) − atMost(K − 1)** | Same as above, run twice | Subarrays with K Different Integers, Count Nice Subarrays |
| **Window max/min** | Monotonic deque | Sliding Window Maximum (topic 08) |

## 7. Code template (Python)

```python
from collections import Counter, defaultdict


# ---------- Fixed-size window ----------
def max_sum_k(nums, k):
    window = sum(nums[:k])
    best = window
    for right in range(k, len(nums)):
        window += nums[right] - nums[right - k]      # add entering, remove leaving
        best = max(best, window)
    return best


# ---------- Fixed-size window with frequency match: find all anagrams ----------
def find_anagrams(s, p):
    k, need = len(p), Counter(p)
    window, out = Counter(), []
    for right, c in enumerate(s):
        window[c] += 1
        if right >= k:                               # remove the char that left
            old = s[right - k]
            window[old] -= 1
            if window[old] == 0:
                del window[old]                      # keep Counter equality accurate
        if window == need:
            out.append(right - k + 1)
    return out


# ---------- Variable window: LONGEST valid ----------
def longest_unique_substring(s):
    last_seen = {}                                   # char → last index
    left = best = 0
    for right, c in enumerate(s):
        if c in last_seen and last_seen[c] >= left:
            left = last_seen[c] + 1                  # jump left past the previous copy
        last_seen[c] = right
        best = max(best, right - left + 1)
    return best


def longest_with_k_replacements(s, k):
    """Longest Repeating Character Replacement."""
    count = defaultdict(int)
    left = max_freq = best = 0
    for right, c in enumerate(s):
        count[c] += 1
        max_freq = max(max_freq, count[c])
        while (right - left + 1) - max_freq > k:     # too many chars to replace
            count[s[left]] -= 1
            left += 1
        best = max(best, right - left + 1)
    return best


# ---------- Variable window: SHORTEST valid ----------
def min_subarray_len(target, nums):
    """Shortest subarray with sum >= target (nums are positive)."""
    left = window = 0
    best = float("inf")
    for right, x in enumerate(nums):
        window += x
        while window >= target:                      # valid: record, then try to shrink
            best = min(best, right - left + 1)
            window -= nums[left]
            left += 1
    return 0 if best == float("inf") else best


def min_window(s, t):
    """Minimum Window Substring: the smallest window of s containing all chars of t."""
    if not t or not s:
        return ""
    need = Counter(t)
    missing = len(t)                                 # chars still needed, counting duplicates
    left = 0
    best = (float("inf"), 0, 0)
    for right, c in enumerate(s):
        if need[c] > 0:
            missing -= 1
        need[c] -= 1                                 # can go negative: a surplus
        while missing == 0:                          # valid window
            if right - left + 1 < best[0]:
                best = (right - left + 1, left, right + 1)
            need[s[left]] += 1
            if need[s[left]] > 0:
                missing += 1                         # we just removed a needed char
            left += 1
    return "" if best[0] == float("inf") else s[best[1]:best[2]]


# ---------- Counting: at most K, and exactly K ----------
def count_at_most_k_distinct(nums, k):
    count = defaultdict(int)
    left = total = 0
    for right, x in enumerate(nums):
        count[x] += 1
        while len(count) > k:
            count[nums[left]] -= 1
            if count[nums[left]] == 0:
                del count[nums[left]]
            left += 1
        total += right - left + 1                    # every subarray ending at `right`
    return total


def count_exactly_k_distinct(nums, k):
    return count_at_most_k_distinct(nums, k) - count_at_most_k_distinct(nums, k - 1)


if __name__ == "__main__":
    assert max_sum_k([2, 1, 5, 1, 3, 2], 3) == 9
    assert find_anagrams("cbaebabacd", "abc") == [0, 6]
    assert longest_unique_substring("abcabcbb") == 3
    assert longest_unique_substring("abba") == 2
    assert longest_unique_substring("") == 0
    assert longest_with_k_replacements("AABABBA", 1) == 4
    assert min_subarray_len(7, [2, 3, 1, 2, 4, 3]) == 2
    assert min_subarray_len(100, [1, 2]) == 0
    assert min_window("ADOBECODEBANC", "ABC") == "BANC"
    assert min_window("a", "aa") == ""
    assert count_exactly_k_distinct([1, 2, 1, 2, 3], 2) == 7
    print("all sliding window examples passed")
```

## 8. Pitfalls & edge cases

- **Negative numbers break "shrink while sum > target".** Check that the condition is monotonic before choosing a sliding window.
- **Subarray vs subsequence.** A sliding window works only for **contiguous** ranges.
- **Window length is `right - left + 1`,** not `right - left`.
- **Recording at the wrong time.** For *longest*, record after shrinking. For *shortest*, record inside the shrink loop.
- **The `left` jump in "longest unique substring".** Only jump if the previous occurrence is **inside the window** (`last_seen[c] >= left`), or `left` can move backwards (try `"abba"`).
- **Stale zero counts.** With `Counter` equality or `len(count)` as "distinct count", delete keys whose count reaches 0.
- **k larger than n** in fixed windows. Decide what to return, and guard `sum(nums[:k])`.
- **Empty input** → return 0 or `""` explicitly.
- **`max_freq` in Character Replacement is never decreased.** That's intentional and still correct, but be ready to explain why: the answer only grows when `max_freq` grows.
- **Off-by-one in fixed windows.** The first full window ends at index `k - 1`.

## 9. Quick revision (cheat sheet)

- A window over a **contiguous** range. Update the state as elements **enter (right)** and **leave (left)**.
- **Fixed size k:** `window += a[r] - a[r - k]`.
- **Variable:** expand `right` → `while invalid: shrink left` → record.
- Both pointers only move forward → **O(n)**.
- Needs a **monotonic** condition (sums of non-negatives, distinct counts, "at most K").
- **Longest** → record after shrinking. **Shortest** → record while shrinking.
- Count subarrays: add `right - left + 1` per step. **Exactly K = atMost(K) − atMost(K − 1)**.
- State tools: running sum, `Counter` / `defaultdict(int)`, last-seen dict, monotonic deque for max/min.
- Negative numbers + exact sum → **prefix sums + hash map** (topic 11).
