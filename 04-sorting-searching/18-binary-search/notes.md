# 18 · Binary Search

> **Stage:** 04 Sorting & Searching · **Importance:** 🔴 Critical · **Prerequisites:** Arrays
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Binary search** finds a target in a **sorted** collection by repeatedly **halving the search range**:
1. Look at the **middle** element.
2. If it's the target, you're done.
3. If the target is smaller, throw away the **right half**. If it's larger, throw away the **left half**.
4. Repeat on the half that's left.

Each step halves the range, so it takes **O(log n)** steps. A million elements need about **20** comparisons, and a billion need about **30**.

The deeper, more powerful idea is that binary search works on **any monotonic yes/no question**:

> If a condition is **false, false, …, false, true, true, …, true** across a range, binary search finds the **first true** in O(log n).

That lets you binary search over **answers** (a speed, a capacity, a time) and not just over array indices. This is called **"binary search on the answer"**, and it's one of the most useful interview patterns.

## 2. Real-life example (daily things)

### 🔢 The "guess my number" game

A friend thinks of a number from 1 to 100 and answers "higher" or "lower".
- Guess **50** → "higher". Now it's 51–100.
- Guess **75** → "lower". Now it's 51–74.
- Guess **62** → … and so on.

You'll always find it in **at most 7 guesses** (2⁷ = 128 > 100). Guessing 1, 2, 3, … could take 100.

### 📖 Looking up a word in a paper dictionary

To find "mango", you don't start at page 1. You open somewhere in the middle, see "kite", and know to go **right**. Open again, see "orange", and go **left**. A few flips and you're there. The dictionary is **sorted**, and that's what makes this work.

### 🥛 When did the milk go bad? (first true)

You have a row of milk cartons from the fridge, oldest to newest, and you know that once milk is spoiled, all **older** cartons are spoiled too. To find the **newest spoiled carton**, taste the middle one. Spoiled? Then the answer is that one or newer. Fresh? Then it's older. Halving finds it with very few sips. This is **binary search for a boundary**, the "first true" pattern.

### ⏰ How late can I leave home? (binary search on the answer)

You want to leave home **as late as possible** and still catch the 9:00 train. You can "test" a departure time by checking the traffic estimate. If leaving at 8:20 works, then leaving at 8:10 works too (it's **monotonic**). So try 8:30: late. Try 8:15: fine. Try 8:22: fine. Try 8:26: late… You're binary searching over **possible answers** (departure times), not over a list.

## 3. How it works (internals)

### The basic loop

```
nums = [1, 3, 5, 7, 9, 11, 13],  target = 9

lo=0, hi=6 → mid=3 (7)  < 9 → lo = 4
lo=4, hi=6 → mid=5 (11) > 9 → hi = 4
lo=4, hi=4 → mid=4 (9) == 9 → found at index 4
```

### The invariant (how to never get it wrong)

Every correct binary search keeps an **invariant** about what `lo` and `hi` mean. Pick **one template**, know its invariant, and always use it.

**Template A: exact match (closed interval `[lo, hi]`)**
- Invariant: if the target exists, it's in `nums[lo..hi]`.
- Loop `while lo <= hi`. Move with `lo = mid + 1` or `hi = mid - 1`.
- When the loop ends, the target isn't there.

**Template B: first index where `condition(i)` is true (half-open `[lo, hi)`)**
- Invariant: the answer is in `[lo, hi]`, where `hi` can mean "none found".
- Loop `while lo < hi`. If `condition(mid)`: `hi = mid` (mid might be the answer). Else: `lo = mid + 1`.
- When the loop ends, `lo == hi` is the **first true** (or `n` if there's none).

Template B covers almost everything: lower bound, upper bound, first/last occurrence, insert position, rotated-array minimum, and every "binary search on the answer" problem.

### lower_bound and upper_bound

| Name | Meaning | Python | Condition for template B |
|---|---|---|---|
| **lower_bound** | First index with `nums[i] >= x` | `bisect_left(nums, x)` | `nums[mid] >= x` |
| **upper_bound** | First index with `nums[i] > x` | `bisect_right(nums, x)` | `nums[mid] > x` |

Useful consequences:
- `x` exists ⇔ `lo < n and nums[lo] == x` (with lo = lower_bound).
- The **count** of `x` = `upper_bound - lower_bound`.
- The **last occurrence** of `x` = `upper_bound - 1`.
- **Insert position** = lower_bound.

### Binary search on the answer

Recipe:
1. Identify the **answer range** `[lo, hi]`. Example: eating speed from 1 to max(piles).
2. Write `feasible(x)`: "Can we do it with value x?", usually a greedy O(n) check.
3. Confirm it's **monotonic**: if `x` works, then every bigger (or smaller) `x` works too.
4. Use template B to find the **smallest x that works** (or the largest, by flipping the condition).

Total cost: **O(n · log(range))**.

### Modified sorted arrays

- **Rotated sorted array** (`[4,5,6,7,0,1,2]`): at least one half around `mid` is always sorted. Check whether the target lies in the sorted half, and discard the other half if not.
- **Peak finding:** if `nums[mid] < nums[mid + 1]`, a peak exists to the **right**. Otherwise it's at `mid` or to the left. This works even though the array isn't sorted, because the condition is monotonic enough.
- **2D matrix (rows sorted, each row starting after the previous ends):** treat it as one flat sorted array, with index `i` mapping to `(i // cols, i % cols)`.

## 4. Operations & Complexity

| Operation | Time | Space |
|---|---|---|
| Search in a sorted array | **O(log n)** | O(1) iterative (O(log n) recursive) |
| lower_bound / upper_bound (`bisect`) | O(log n) | O(1) |
| Count occurrences of x | O(log n) | O(1) |
| `bisect.insort` (insert keeping a list sorted) | O(log n) search + **O(n)** shift | — |
| Binary search on the answer | O(log(range) × cost of `feasible`) | depends on `feasible` |
| Search a rotated sorted array | O(log n) | O(1) |
| Search an m × n sorted matrix (flattened) | O(log(m·n)) | O(1) |
| Floating-point binary search (fixed iterations) | O(iterations) | O(1) |

| Linear search vs binary search | n = 1,000 | n = 1,000,000 | n = 10⁹ |
|---|---|---|---|
| Linear (worst case) | 1,000 | 1,000,000 | 10⁹ |
| Binary | ~10 | ~20 | ~30 |

## 5. When to use / When not to

**Strong signals for binary search:**
- The input is **sorted**, or **rotated sorted**, or the problem says "**O(log n)**".
- "Find the **first / last / smallest / largest** index or value such that …".
- "**Minimise the maximum**" or "**maximise the minimum**" → binary search on the answer.
- There's a natural **numeric answer range** and a **monotonic feasibility check** (speeds, capacities, days, distances).
- Many lookups in a static sorted list.
- Integer square roots, or "find the boundary" questions.

**Don't use it when:**
- The data is **unsorted** and you'd search it only once → a linear scan is O(n), and sorting first costs O(n log n).
- You need **frequent inserts and deletes** while staying sorted → a balanced BST (topic 22), or `bisect` for small sizes (the inserts are O(n)).
- You need fast membership checks only → a hash set (topic 05) gives O(1).
- The condition **isn't monotonic**. Binary search will silently return wrong answers.

## 6. Common patterns

| Pattern | Condition / idea | Example problems |
|---|---|---|
| **Exact match** | Template A | Binary Search, Guess Number Higher or Lower |
| **Insert position / lower bound** | First `nums[i] >= target` | Search Insert Position, Find Smallest Letter Greater Than Target |
| **First and last occurrence** | lower_bound and upper_bound − 1 | Find First and Last Position |
| **First bad / first true** | Monotonic predicate over indices | First Bad Version |
| **Integer roots** | Largest `x` with `x*x <= n` | Sqrt(x), Valid Perfect Square |
| **Rotated array** | Find the sorted half, then decide | Search in Rotated Sorted Array, Find Minimum in Rotated Sorted Array |
| **Peak finding** | Compare `mid` with `mid + 1` | Find Peak Element |
| **2D as 1D** | `mid → (mid // cols, mid % cols)` | Search a 2D Matrix |
| **On the answer: minimise** | Smallest x with `feasible(x)` | Koko Eating Bananas, Capacity To Ship Packages, Split Array Largest Sum |
| **On the answer: maximise** | Largest x with `feasible(x)` | Magnetic Force Between Two Balls, Aggressive Cows |
| **Binary search over time or keys** | `bisect` on timestamps | Time Based Key-Value Store |
| **Partition two arrays** | Search for a cut position | Median of Two Sorted Arrays |

## 7. Code template (Python)

```python
from bisect import bisect_left, bisect_right


# ---------- Template A: exact match ----------
def binary_search(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2               # in Java/C++ use lo + (hi - lo) // 2 to avoid overflow
        if nums[mid] == target:
            return mid
        if nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1


# ---------- Template B: first index where condition is true ----------
def first_true(lo, hi, condition):
    """Smallest x in [lo, hi) with condition(x) True. Returns hi if there's none.
    condition must be monotonic: False ... False True ... True."""
    while lo < hi:
        mid = (lo + hi) // 2
        if condition(mid):
            hi = mid                       # mid might be the answer
        else:
            lo = mid + 1                   # mid is definitely not the answer
    return lo


def lower_bound(nums, x):                  # == bisect_left
    return first_true(0, len(nums), lambda i: nums[i] >= x)


def upper_bound(nums, x):                  # == bisect_right
    return first_true(0, len(nums), lambda i: nums[i] > x)


def search_range(nums, target):
    """First and last position of target, or [-1, -1]."""
    lo = bisect_left(nums, target)
    if lo == len(nums) or nums[lo] != target:
        return [-1, -1]
    return [lo, bisect_right(nums, target) - 1]


# ---------- Integer square root ----------
def my_sqrt(n):
    """Largest x with x*x <= n == (first x with x*x > n) - 1."""
    return first_true(0, n + 1, lambda x: x * x > n) - 1


# ---------- Rotated sorted array ----------
def search_rotated(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        if nums[lo] <= nums[mid]:          # the left half is sorted
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:                              # the right half is sorted
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1


def find_min_rotated(nums):
    # first index whose value is <= the last element
    return nums[first_true(0, len(nums), lambda i: nums[i] <= nums[-1])]


# ---------- Peak finding ----------
def find_peak(nums):
    return first_true(0, len(nums) - 1, lambda i: nums[i] > nums[i + 1])


# ---------- 2D matrix as a flat sorted array ----------
def search_matrix(matrix, target):
    if not matrix or not matrix[0]:
        return False
    rows, cols = len(matrix), len(matrix[0])
    i = first_true(0, rows * cols, lambda k: matrix[k // cols][k % cols] >= target)
    return i < rows * cols and matrix[i // cols][i % cols] == target


# ---------- Binary search on the answer ----------
def min_eating_speed(piles, h):
    """Koko: the smallest speed k that finishes all piles within h hours."""
    def can_finish(k):
        return sum((p + k - 1) // k for p in piles) <= h   # ceil(p / k) hours per pile
    return first_true(1, max(piles) + 1, can_finish)


def ship_within_days(weights, days):
    """The smallest ship capacity that ships everything, in order, within `days`."""
    def feasible(cap):
        used, load = 1, 0
        for w in weights:
            if load + w > cap:
                used, load = used + 1, 0
            load += w
        return used <= days
    return first_true(max(weights), sum(weights) + 1, feasible)


def max_min_distance(positions, balls):
    """Maximise the minimum gap: place `balls` in sorted positions."""
    positions = sorted(positions)

    def can_place(gap):
        count, last = 1, positions[0]
        for p in positions[1:]:
            if p - last >= gap:
                count, last = count + 1, p
        return count >= balls

    # the largest gap that works = (the first gap that FAILS) - 1
    return first_true(1, positions[-1] - positions[0] + 2, lambda g: not can_place(g)) - 1


# ---------- Floating-point binary search ----------
def cube_root(x, iterations=100):
    lo, hi = (0.0, max(1.0, x)) if x >= 0 else (min(-1.0, x), 0.0)
    for _ in range(iterations):            # a fixed number of iterations: no epsilon headaches
        mid = (lo + hi) / 2
        if mid ** 3 < x:
            lo = mid
        else:
            hi = mid
    return lo


if __name__ == "__main__":
    import random
    nums = [1, 3, 5, 7, 9, 11, 13]
    assert binary_search(nums, 9) == 4 and binary_search(nums, 4) == -1 and binary_search([], 1) == -1
    for _ in range(300):
        arr = sorted(random.randint(0, 20) for _ in range(random.randint(0, 25)))
        x = random.randint(-1, 21)
        assert lower_bound(arr, x) == bisect_left(arr, x)
        assert upper_bound(arr, x) == bisect_right(arr, x)

    assert search_range([5, 7, 7, 8, 8, 10], 8) == [3, 4] and search_range([5, 7], 6) == [-1, -1]
    assert [my_sqrt(n) for n in (0, 1, 4, 8, 15, 16)] == [0, 1, 2, 2, 3, 4]
    assert search_rotated([4, 5, 6, 7, 0, 1, 2], 0) == 4 and search_rotated([4, 5, 6, 7, 0, 1, 2], 3) == -1
    assert find_min_rotated([3, 4, 5, 1, 2]) == 1 and find_min_rotated([11, 13, 15, 17]) == 11
    assert find_peak([1, 2, 3, 1]) == 2
    m = [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]]
    assert search_matrix(m, 3) and not search_matrix(m, 13)
    assert min_eating_speed([3, 6, 7, 11], 8) == 4 and min_eating_speed([30, 11, 23, 4, 20], 5) == 30
    assert ship_within_days([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 5) == 15
    assert max_min_distance([1, 2, 3, 4, 7], 3) == 3
    assert abs(cube_root(27) - 3) < 1e-9 and abs(cube_root(-8) + 2) < 1e-9
    print("all binary search examples passed")
```

## 8. Pitfalls & edge cases

- **Infinite loops.** With `while lo < hi` and `lo = mid` (not `mid + 1`), `mid = (lo + hi) // 2` can equal `lo` forever. Stick with the template: `hi = mid` / `lo = mid + 1`. If you truly need `lo = mid`, use the upper middle `mid = (lo + hi + 1) // 2`.
- **Mixing templates.** `while lo <= hi` goes with `hi = mid - 1`. `while lo < hi` goes with `hi = mid`. Don't mix them.
- **Off-by-one in the range.** For template B, `hi` should be **one past** the last candidate, so "not found" can be represented.
- **Unsorted input.** Binary search on unsorted data returns garbage without any error.
- **A non-monotonic condition.** Prove that `feasible(x)` ⇒ `feasible(x + 1)` (or the reverse) before searching on the answer.
- **The wrong answer range.** Koko's speed starts at **1** (not 0, which would divide by zero), and ship capacity starts at **max(weights)**.
- **Overflow:** `(lo + hi) // 2` is fine in Python, but in Java and C++ use `lo + (hi - lo) / 2`.
- **Duplicates in rotated arrays** (`[1, 0, 1, 1, 1]`) break the "which half is sorted" check. You may need `lo += 1` when `nums[lo] == nums[mid] == nums[hi]`, which is O(n) in the worst case.
- **Floating point:** loop a fixed number of times (about 100) instead of comparing with a tiny epsilon.
- **Edge cases:** an empty array, one element, a target smaller than all or larger than all, every element equal to the target.

## 9. Quick revision (cheat sheet)

- Halve the range each step → **O(log n)**. Needs **sorted** data or a **monotonic** condition.
- **Template A (exact):** `while lo <= hi`, `lo = mid + 1` / `hi = mid - 1`.
- **Template B (first true):** `while lo < hi`, `if cond(mid): hi = mid else: lo = mid + 1` → returns `lo`.
- `bisect_left` = first `>= x`. `bisect_right` = first `> x`. Count = right − left.
- **On the answer:** range `[lo, hi]` + monotonic `feasible(x)` → find the smallest (or largest) feasible x. Cost O(n log range).
- "**Minimise the max**" / "**maximise the min**" → almost always binary search on the answer.
- Rotated: one half is always sorted. Peak: compare with `mid + 1`. 2D: flatten the index.
- Avoid infinite loops: never `lo = mid` with the lower middle.
