# 19 · Divide & Conquer

> **Stage:** 04 Sorting & Searching · **Importance:** 🟠 High · **Prerequisites:** Recursion, Merge Sort
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Divide & conquer (D&C)** is a general problem-solving strategy with three steps:

1. **Divide** the problem into smaller **independent** sub-problems of the same kind, usually halves.
2. **Conquer** each sub-problem **recursively**. Tiny ones are solved directly (the base case).
3. **Combine** the sub-answers into the answer for the whole problem.

You've already seen it:
| Algorithm | Divide | Combine |
|---|---|---|
| **Merge sort** (15) | Split into halves | Merge (O(n)) — the hard work happens here |
| **Quicksort** (16) | Partition around a pivot — the hard work happens here | Nothing |
| **Binary search** (18) | Look at the middle | Nothing (only one half is explored) |
| **Fast power** (12) | `xⁿ = (x^(n/2))²` | Square (O(1)) |

D&C is *the* way to design many efficient algorithms, and it comes with a formula for working out their running time: the **Master Theorem**.

## 2. Real-life example (daily things)

### 🗳️ Counting votes in an election

Nobody counts a whole country's votes alone.
- Each **polling booth** counts its own votes (small sub-problems, solved directly).
- **District** offices add up their booths' totals (combine).
- **State** offices add up their districts, and the **national** office adds up the states.

The sub-problems are **independent** (booths don't need each other), and they can be counted **in parallel**. That's divide & conquer, and it's also why D&C algorithms parallelise so well.

### 🏆 A knockout tournament

To find the best of 64 teams, pair them up: 32 matches, then 16, 8, 4, 2, and a final. Each round **halves** the field. The champion emerges after log₂ 64 = 6 rounds, with 63 matches in total.

### 💒 Planning a big wedding

The family splits the work: one group handles food, one decorations, one guests. The food group splits further into sweets, main course and drinks. Each small team finishes its part, and the results are **combined** into the full event.

### 🧩 A big jigsaw puzzle

Split the pieces by region (sky, sea, the house). Friends each solve one region, then you **join the regions** along their edges. Joining (combining) is the tricky part, just like the merge in merge sort.

## 3. How it works (internals)

### The general shape (pseudocode)

```text
def solve(problem):
    if problem is small enough:
        return solve_directly(problem)       # base case
    parts = divide(problem)                  # usually 2 halves
    answers = [solve(p) for p in parts]      # conquer (recursively)
    return combine(answers)                  # combine
```

### Recurrences

The running time of a D&C algorithm is a **recurrence**:

```
T(n) = a · T(n / b) + f(n)
        │       │       └── the work to divide + combine at this level
        │       └────────── each sub-problem has size n / b
        └────────────────── the number of sub-problems
```

| Algorithm | Recurrence | Result |
|---|---|---|
| Binary search | T(n) = T(n/2) + O(1) | O(log n) |
| Merge sort | T(n) = 2T(n/2) + O(n) | O(n log n) |
| Fast power | T(n) = T(n/2) + O(1) | O(log n) |
| Max subarray (D&C) | T(n) = 2T(n/2) + O(n) | O(n log n) |
| Karatsuba multiplication | T(n) = 3T(n/2) + O(n) | O(n^1.585) |
| Strassen matrix multiplication | T(n) = 7T(n/2) + O(n²) | O(n^2.807) |
| Tree traversal (balanced) | T(n) = 2T(n/2) + O(1) | O(n) |
| Quicksort (worst case) | T(n) = T(n−1) + O(n) | O(n²), not of the Master form |

### The Master Theorem (for T(n) = a·T(n/b) + O(nᵈ))

Compare **d** with **log_b(a)**, which describes how fast the number of sub-problems grows:

| Case | Condition | Result | Intuition |
|---|---|---|---|
| 1 | d < log_b a | **O(n^(log_b a))** | The leaves (the many tiny sub-problems) dominate |
| 2 | d = log_b a | **O(nᵈ · log n)** | Every level costs the same, times log n levels |
| 3 | d > log_b a | **O(nᵈ)** | The top level's combine work dominates |

Examples:
- Merge sort: a = 2, b = 2, d = 1 → log₂2 = 1 = d → case 2 → **O(n log n)**.
- Binary search: a = 1, b = 2, d = 0 → log₂1 = 0 = d → case 2 → **O(log n)**.
- Karatsuba: a = 3, b = 2, d = 1 → log₂3 ≈ 1.585 > 1 → case 1 → **O(n^1.585)**.
- T(n) = 2T(n/2) + O(n²): log₂2 = 1 < 2 → case 3 → **O(n²)**.

### The recursion-tree picture

```
level 0:            n                     → work f(n)
level 1:      n/b   n/b   (a nodes)       → work a·f(n/b)
level 2:   a² nodes of size n/b²          → work a²·f(n/b²)
...
depth = log_b n
```

Add up the work level by level. The Master Theorem is just a shortcut for that sum.

### D&C vs dynamic programming vs greedy

| Strategy | Sub-problems | Example |
|---|---|---|
| **Divide & conquer** | **Independent**, with no overlap | Merge sort, closest pair |
| **Dynamic programming** (38) | **Overlap** (the same sub-problem appears many times) → cache them | Fibonacci, knapsack |
| **Greedy** (37) | Make one locally best choice and never revisit it | Interval scheduling |

If your D&C recursion keeps solving the **same** sub-problem again (like naive Fibonacci), add memoization. Then it has become DP.

## 4. Operations & Complexity

| Classic D&C algorithm | Time | Notes |
|---|---|---|
| Merge sort | O(n log n) | Combine = merge |
| Quicksort | O(n log n) average | Divide = partition |
| Binary search | O(log n) | One branch only |
| Fast power `xⁿ` | O(log n) | |
| Maximum subarray (D&C) | O(n log n) | Kadane's algorithm is O(n), but the D&C version teaches the "crossing" idea |
| Count inversions | O(n log n) | Merge-and-count (15) |
| Majority element (D&C) | O(n log n) | Boyer–Moore voting is O(n), O(1) space |
| Closest pair of points | O(n log n) | The "strip" trick |
| Karatsuba (big integer multiplication) | O(n^1.585) | Faster than the O(n²) schoolbook method |
| Merge k sorted lists (pairwise) | O(N log k) | |
| Search a sorted 2D matrix (rows and columns sorted) | O(m + n) staircase | The staircase walk beats D&C here |
| Skyline problem | O(n log n) | Merge two skylines |

**Space:** usually O(log n) recursion depth for balanced splits, plus whatever the combine step allocates (for example O(n) for merge sort).

## 5. When to use / When not to

**Use divide & conquer when:**
- The problem splits naturally into **independent halves**: arrays, ranges, trees, point sets, expressions.
- The **combine** step is cheap or clever (O(n) or less).
- You see a **"crossing the middle"** structure: the answer lies entirely on the left, entirely on the right, or crosses the middle.
- You want **parallelism**: independent sub-problems can run on different cores or machines (MapReduce follows this shape).
- Sorting, searching, counting pairs across halves, multiplying large numbers or matrices.

**Don't use it when:**
- The sub-problems **overlap** heavily → use DP (memoization or tabulation) instead.
- A simple **linear scan** exists (Kadane for max subarray, Boyer–Moore for majority). D&C would be slower and more complex.
- The split is very unbalanced (n − 1 and 1), which degrades to O(n²) like bad quicksort.
- Recursion overhead matters and an iterative solution is easy.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Split in half, combine with a merge** | Merge sort style | Sort List, Count of Smaller Numbers After Self (15) |
| **Left / right / crossing** | The answer is in the left half, the right half, or crosses the middle | Maximum Subarray (D&C), closest pair |
| **Combine summaries** | Each half returns a small summary (a majority candidate, a skyline) | Majority Element, The Skyline Problem |
| **Pairwise reduction** | Merge items in pairs, round after round | Merge k Sorted Lists |
| **Split on a pivot element** | Partition by an operator, a root or an invalid character | Different Ways to Add Parentheses (12), Longest Substring with At Least K Repeating |
| **Build from the middle** | The middle element becomes the root | Convert Sorted Array to Binary Search Tree |
| **Recursive construction** | Build the answer for n from the answers for n/2 | Beautiful Array |
| **Halving exponent** | `xⁿ` from `x^(n/2)` | Pow(x, n) (12), matrix power |

## 7. Code template (Python)

```python
import math


# ---------- Left / right / crossing: maximum subarray in O(n log n) ----------
def max_subarray_dc(nums):
    def solve(lo, hi):
        if lo == hi:
            return nums[lo]
        mid = (lo + hi) // 2
        best_left = solve(lo, mid)
        best_right = solve(mid + 1, hi)
        # best sum that crosses the middle: extend from mid leftwards and from mid+1 rightwards
        s, left_part = 0, float("-inf")
        for i in range(mid, lo - 1, -1):
            s += nums[i]
            left_part = max(left_part, s)
        s, right_part = 0, float("-inf")
        for i in range(mid + 1, hi + 1):
            s += nums[i]
            right_part = max(right_part, s)
        return max(best_left, best_right, left_part + right_part)

    return solve(0, len(nums) - 1)


# ---------- Combine summaries: majority element ----------
def majority_dc(nums):
    def solve(lo, hi):
        if lo == hi:
            return nums[lo]
        mid = (lo + hi) // 2
        a, b = solve(lo, mid), solve(mid + 1, hi)
        if a == b:
            return a
        ca = sum(1 for i in range(lo, hi + 1) if nums[i] == a)
        cb = sum(1 for i in range(lo, hi + 1) if nums[i] == b)
        return a if ca > cb else b

    return solve(0, len(nums) - 1)


def majority_boyer_moore(nums):
    """The O(n) time, O(1) space alternative: often better than D&C."""
    candidate, count = None, 0
    for x in nums:
        if count == 0:
            candidate = x
        count += 1 if x == candidate else -1
    return candidate


# ---------- Pairwise reduction: merge k sorted lists ----------
def merge_two(a, b):
    out, i, j = [], 0, 0
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            out.append(a[i]); i += 1
        else:
            out.append(b[j]); j += 1
    return out + a[i:] + b[j:]


def merge_k(lists):
    if not lists:
        return []
    while len(lists) > 1:                    # log k rounds, each O(N)
        merged = []
        for i in range(0, len(lists), 2):
            merged.append(merge_two(lists[i], lists[i + 1]) if i + 1 < len(lists) else lists[i])
        lists = merged
    return lists[0]


# ---------- Karatsuba multiplication: 3 recursive calls instead of 4 ----------
def karatsuba(x, y):
    if x < 10 or y < 10:
        return x * y
    m = max(len(str(x)), len(str(y))) // 2
    p = 10 ** m
    a, b = divmod(x, p)                      # x = a*p + b
    c, d = divmod(y, p)                      # y = c*p + d
    ac = karatsuba(a, c)
    bd = karatsuba(b, d)
    ad_bc = karatsuba(a + b, c + d) - ac - bd    # (a+b)(c+d) - ac - bd = ad + bc
    return ac * p * p + ad_bc * p + bd


# ---------- Closest pair of points: O(n log^2 n) version ----------
def closest_pair(points):
    pts = sorted(points)                     # by x

    def dist(p, q):
        return math.hypot(p[0] - q[0], p[1] - q[1])

    def solve(lo, hi):
        if hi - lo <= 3:                     # brute force tiny cases
            return min((dist(pts[i], pts[j]) for i in range(lo, hi) for j in range(i + 1, hi)),
                       default=float("inf"))
        mid = (lo + hi) // 2
        mid_x = pts[mid][0]
        d = min(solve(lo, mid), solve(mid, hi))
        strip = sorted((p for p in pts[lo:hi] if abs(p[0] - mid_x) < d), key=lambda p: p[1])
        for i in range(len(strip)):          # each point only needs to check a few neighbours by y
            for j in range(i + 1, len(strip)):
                if strip[j][1] - strip[i][1] >= d:
                    break
                d = min(d, dist(strip[i], strip[j]))
        return d

    return solve(0, len(pts))


# ---------- Recursive construction: beautiful array ----------
def beautiful_array(n):
    """No i < k < j with nums[k] * 2 == nums[i] + nums[j]: odds from a smaller answer, then evens."""
    if n == 1:
        return [1]
    odds = [2 * x - 1 for x in beautiful_array((n + 1) // 2)]
    evens = [2 * x for x in beautiful_array(n // 2)]
    return odds + evens


if __name__ == "__main__":
    import random
    assert max_subarray_dc([-2, 1, -3, 4, -1, 2, 1, -5, 4]) == 6
    assert max_subarray_dc([-3, -1, -2]) == -1

    for _ in range(100):
        n = random.randint(1, 30)
        maj = random.randint(0, 5)
        data = [maj] * (n // 2 + 1) + [random.randint(0, 5) for _ in range(n - n // 2 - 1)]
        random.shuffle(data)
        assert majority_dc(data) == majority_boyer_moore(data) == maj

    assert merge_k([[1, 4, 5], [1, 3, 4], [2, 6]]) == [1, 1, 2, 3, 4, 4, 5, 6] and merge_k([]) == []

    for _ in range(100):
        x, y = random.randint(0, 10**12), random.randint(0, 10**12)
        assert karatsuba(x, y) == x * y

    for _ in range(30):
        P = [(random.uniform(0, 100), random.uniform(0, 100)) for _ in range(random.randint(2, 60))]
        brute = min(math.hypot(a[0] - b[0], a[1] - b[1]) for i, a in enumerate(P) for b in P[i + 1:])
        assert abs(closest_pair(P) - brute) < 1e-9

    for n in range(1, 40):
        arr = beautiful_array(n)
        assert sorted(arr) == list(range(1, n + 1))
        pos = {v: i for i, v in enumerate(arr)}
        assert not any(pos[i] < pos[(i + j) // 2] < pos[j] or pos[j] < pos[(i + j) // 2] < pos[i]
                       for i in range(1, n + 1) for j in range(i + 2, n + 1, 2))
    print("all divide & conquer examples passed")
```

## 8. Pitfalls & edge cases

- **The base case.** Make sure every recursion reaches it: `lo == hi`, size ≤ 1, or a small brute-force threshold.
- **Unbalanced splits** (n − 1 and 1) turn O(n log n) into O(n²). Split by **index** (the middle) when you can.
- **Overlapping sub-problems.** If the same sub-problem gets solved repeatedly, memoize (DP) or rethink the approach.
- **An expensive combine.** If combining is O(n²), the whole algorithm is at least O(n²) (Master case 3).
- **Slicing in recursion** (`nums[:mid]`) adds O(n) copying per level. It's often fine, but passing indices is leaner.
- **The crossing case** in "left / right / crossing" problems is easy to forget, and it's usually where the real logic lives.
- **The Master Theorem doesn't apply** to every recurrence: unequal splits like T(n) = T(n/3) + T(2n/3) + n, subtractive ones like T(n) = T(n−1) + n, or non-polynomial f(n). Draw the recursion tree instead.
- **Simpler linear solutions might exist** (Kadane, Boyer–Moore). Mention both in interviews.
- **Recursion depth** is log n for balanced splits, so Python's limit is fine. Unbalanced splits can hit it.

## 9. Quick revision (cheat sheet)

- **Divide → conquer (recursively) → combine.** The sub-problems must be **independent**.
- Recurrence: `T(n) = a·T(n/b) + O(nᵈ)`.
- **Master Theorem:** compare d with log_b(a): `d < log_b a` → n^(log_b a), `d =` → nᵈ log n, `d >` → nᵈ.
- Merge sort `2T(n/2)+n` → n log n. Binary search `T(n/2)+1` → log n. Karatsuba `3T(n/2)+n` → n^1.585.
- Pattern: **left / right / crossing** (max subarray, closest pair).
- Pattern: **combine summaries** (majority, skyline). **Pairwise reduction** (merge k lists).
- Overlapping sub-problems → DP. One greedy choice is enough → greedy. Independent halves → D&C.
- It parallelises naturally (MapReduce, multithreaded sorts).
