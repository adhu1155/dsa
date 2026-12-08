# 03 · Arrays / Dynamic Arrays

> **Stage:** 01 Foundations · **Importance:** 🔴 Critical · **Prerequisites:** Big-O
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

An **array** is a collection of elements stored in **one contiguous block of memory**. Each element is reached by its **index**, a number starting at 0.

- **Static array:** fixed size, chosen at creation (C arrays, Java `int[]`).
- **Dynamic array:** grows automatically as you add elements, by resizing behind the scenes (Python `list`, Java `ArrayList`, C++ `std::vector`).

Python's `list` is a **dynamic array of references** (pointers) to objects. It is the single most-used data structure in Python.

The two defining properties:
1. **O(1) random access:** jump straight to any index.
2. **Expensive insert/delete in the middle:** elements must shift to keep the block contiguous.

## 2. Real-life example (daily things)

### 🏫 School lockers in a corridor

Picture a row of numbered lockers: 0, 1, 2, 3, …

- **Go straight to locker #57 (O(1) access).** You don't open lockers 0–56 first. You know exactly where #57 is because the lockers are evenly spaced in a row. That's how an array computes an address: `start + index × size`.
- **Find which locker has a red bag (O(n) search).** If you only know the contents and not the number, you open lockers one by one.
- **Insert a new locker between #3 and #4 (O(n) insert).** Impossible without moving every locker from #4 onwards one spot to the right. That's why `list.insert(0, x)` is slow.
- **Add a locker at the end of the corridor (O(1) append).** Easy, as long as there's empty wall space.
- **The corridor is full (resize).** The school builds a bigger corridor and moves every locker across. It's rare but expensive. See [02 Amortized Analysis](../02-amortized-analysis/notes.md).

### 🥚 An egg carton

A 12-slot carton is a **static array**: fixed size, each slot numbered, and you can grab egg #7 instantly. You can't fit a 13th egg; you'd need a bigger carton.

### 🎬 Cinema seats (2D array)

Seats are labelled by **row and column**: "Row F, Seat 12". That's a 2D array, `seats[row][col]`.

## 3. How it works (internals)

### Memory layout

```
index:     0      1      2      3      4
        ┌──────┬──────┬──────┬──────┬──────┐
memory: │  10  │  20  │  30  │  40  │  50  │
        └──────┴──────┴──────┴──────┴──────┘
address: 1000   1008   1016   1024   1032      (8 bytes per element)

address_of(i) = base_address + i × element_size   → O(1)
```

This is why indexing is O(1) and why arrays are **cache-friendly**: neighbouring elements sit next to each other in memory, so the CPU loads them together.

### Python `list` specifics

- A `list` stores **pointers** to objects, not the objects themselves. That's why a list can hold mixed types.
- It keeps a `size` (number of elements) and a `capacity` (allocated slots). When `size == capacity`, it over-allocates by about 12.5% and copies the pointers across, which makes `append` **O(1) amortized**.
- For large homogeneous numeric data, `array.array` or **NumPy arrays** store the raw values contiguously. That's far more memory-efficient and faster for maths.

### Insert and delete shift elements

```
insert(1, 99):   [10, 20, 30, 40]  →  shift 20, 30, 40 right  →  [10, 99, 20, 30, 40]
delete(1):       [10, 99, 20, 30, 40]  →  shift 20, 30, 40 left  →  [10, 20, 30, 40]
```

The cost is proportional to the number of elements **after** the position: O(n − i).

### 2D arrays

In Python, a 2D array is a **list of lists**: `grid[r][c]`. Each row is a separate list object.
Row-major traversal (row by row) is the natural, cache-friendlier order.

## 4. Operations & Complexity

| Operation | Python | Time | Notes |
|---|---|---|---|
| Access by index | `a[i]` | O(1) | Negative indexes count from the end |
| Update by index | `a[i] = x` | O(1) | |
| Append at end | `a.append(x)` | O(1) amortized | |
| Pop from end | `a.pop()` | O(1) | |
| Insert at index | `a.insert(i, x)` | O(n) | O(1) only at the end |
| Delete at index | `a.pop(i)`, `del a[i]` | O(n) | `pop(0)` is O(n). Use `collections.deque` for queues |
| Remove by value | `a.remove(x)` | O(n) | Search plus shift |
| Search by value | `x in a`, `a.index(x)` | O(n) | Use a `set` for O(1) membership |
| Length | `len(a)` | O(1) | |
| Slice | `a[i:j]` | O(j − i) | Creates a **copy** |
| Extend | `a.extend(b)`, `a += b` | O(len(b)) | |
| Concatenate | `a + b` | O(len(a) + len(b)) | New list |
| Reverse | `a.reverse()`, `a[::-1]` | O(n) | In place, or a copy |
| Sort | `a.sort()`, `sorted(a)` | O(n log n) | Stable (Timsort) |
| Min / max / sum | `min(a)` … | O(n) | |
| Copy | `a.copy()`, `a[:]` | O(n) | **Shallow** copy |

**Space:** O(n) for the array itself. Most in-place algorithms use O(1) extra space.

## 5. When to use / When not to

**Use an array when:**
- You need **fast access by position** (index).
- You mostly **add or remove at the end** (a stack works this way).
- You iterate through all elements often. Arrays are cache-friendly and fast in practice.
- The data is naturally ordered or sequential: time series, pixels, grids, game boards.

**Prefer something else when:**
- You **insert or delete at the front or middle** often → `collections.deque` (front/back) or a linked list (topic 06).
- You need **fast lookup by value** → `set` or `dict` (topic 05).
- You need data that **stays sorted** while you insert → a balanced BST (topic 22), or `bisect.insort` for small sizes.
- You only need the **current min or max** while inserting → a heap (topic 23). It does *not* keep everything sorted.
- You have **huge numeric datasets** → NumPy arrays.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Single pass with running state** | Track a min, max or sum as you go | Best Time to Buy and Sell Stock, Running Sum |
| **In-place overwrite with a write index** | One index reads, another writes the elements you keep | Remove Element, Move Zeroes, Remove Duplicates |
| **Reverse a section** | Swap from both ends towards the middle | Rotate Array (reverse three times) |
| **Prefix / suffix arrays** | Precompute cumulative info from the left and right | Product of Array Except Self |
| **Kadane's algorithm** | Extend the current subarray or start fresh | Maximum Subarray |
| **Index as a hash** | Use values 1..n as indexes into the array itself | Find All Numbers Disappeared, First Missing Positive |
| **Matrix traversal** | Row/column loops, layer by layer, transpose + reverse | Spiral Matrix, Rotate Image |
| **Merge from the back** | Fill from the end to avoid overwriting | Merge Sorted Array |

The **two pointers**, **sliding window** and **prefix sums** patterns are built on arrays. They get their own topics (09, 10, 11).

## 7. Code template (Python)

```python
from collections import deque


# ---------- Basics ----------
def array_basics():
    a = [10, 20, 30]
    a.append(40)            # [10, 20, 30, 40]        O(1) amortized
    a.insert(0, 5)          # [5, 10, 20, 30, 40]     O(n)
    last = a.pop()          # 40                      O(1)
    first = a.pop(0)        # 5                       O(n). Prefer deque.popleft()
    a[1] = 25               # [10, 25, 30]            O(1)
    return a, first, last


# ---------- Pattern: single pass with running state ----------
def max_profit(prices):
    """Best Time to Buy and Sell Stock: track the cheapest price so far. O(n) time, O(1) space."""
    min_price, best = float("inf"), 0
    for p in prices:
        min_price = min(min_price, p)
        best = max(best, p - min_price)
    return best


# ---------- Pattern: in-place overwrite with a write index ----------
def move_zeroes(nums):
    """Move all zeros to the end, keeping the order of the others. O(n) time, O(1) space."""
    write = 0
    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write], nums[read] = nums[read], nums[write]
            write += 1
    return nums


# ---------- Pattern: reverse a section ----------
def reverse(nums, lo, hi):
    while lo < hi:
        nums[lo], nums[hi] = nums[hi], nums[lo]
        lo, hi = lo + 1, hi - 1


def rotate_right(nums, k):
    """Rotate right by k in place with three reversals. O(n) time, O(1) space."""
    n = len(nums)
    if n == 0:
        return nums
    k %= n
    reverse(nums, 0, n - 1)
    reverse(nums, 0, k - 1)
    reverse(nums, k, n - 1)
    return nums


# ---------- Pattern: prefix / suffix products ----------
def product_except_self(nums):
    """O(n) time, O(1) extra space (the output list doesn't count)."""
    n = len(nums)
    out = [1] * n
    left = 1
    for i in range(n):
        out[i] = left
        left *= nums[i]
    right = 1
    for i in range(n - 1, -1, -1):
        out[i] *= right
        right *= nums[i]
    return out


# ---------- Pattern: Kadane's algorithm ----------
def max_subarray(nums):
    """Largest sum of a contiguous subarray. O(n) time, O(1) space."""
    best = cur = nums[0]
    for i in range(1, len(nums)):   # index loop: nums[1:] would copy the list (O(n) space)
        x = nums[i]
        cur = max(x, cur + x)       # extend the current subarray, or start fresh at x
        best = max(best, cur)
    return best


# ---------- 2D arrays ----------
def make_grid(rows, cols, fill=0):
    return [[fill] * cols for _ in range(rows)]   # NOT [[fill] * cols] * rows


def rotate_image(matrix):
    """Rotate an n x n matrix 90° clockwise in place: transpose, then reverse each row."""
    n = len(matrix)
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    for row in matrix:
        row.reverse()
    return matrix


if __name__ == "__main__":
    assert array_basics() == ([10, 25, 30], 5, 40)
    assert max_profit([7, 1, 5, 3, 6, 4]) == 5
    assert move_zeroes([0, 1, 0, 3, 12]) == [1, 3, 12, 0, 0]
    assert rotate_right([1, 2, 3, 4, 5, 6, 7], 3) == [5, 6, 7, 1, 2, 3, 4]
    assert product_except_self([1, 2, 3, 4]) == [24, 12, 8, 6]
    assert max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]) == 6
    assert rotate_image([[1, 2], [3, 4]]) == [[3, 1], [4, 2]]

    g = make_grid(2, 3)
    g[0][0] = 1
    assert g == [[1, 0, 0], [0, 0, 0]]          # rows are independent

    q = deque([1, 2, 3])
    assert q.popleft() == 1                     # O(1), unlike list.pop(0)
    print("all array examples passed")
```

## 8. Pitfalls & edge cases

- **Empty array.** Always handle `[]`. `nums[0]` raises `IndexError`, and `max([])` raises `ValueError`.
- **Single element.** Many algorithms need a special case for `len == 1`.
- **Off-by-one errors.** `range(n)` is `0..n-1`. The last index is `n - 1`. `a[i:j]` excludes `j`.
- **The 2D list trap:** `[[0] * cols] * rows` creates `rows` references to the **same** inner list. Changing one row changes all of them. Use a list comprehension.
- **Modifying a list while iterating over it** skips elements. Iterate over a copy, or build a new list.
- **Shallow copy.** `a.copy()` or `a[:]` copies the outer list only. Nested lists are still shared. Use `copy.deepcopy` for nested data.
- **Hidden O(n).** `pop(0)`, `insert(0, x)`, `x in a` and slicing inside loops make your algorithm quadratic.
- **Negative indexes.** `a[-1]` is the last element. That's handy, but in index arithmetic `i - 1` silently wraps around to the end when `i == 0`.
- **Rotating by k > n.** Always do `k %= n`.
- **Integer overflow** doesn't happen in Python (ints are unbounded), but it does in Java and C++. Mention it in interviews if relevant.

## 9. Quick revision (cheat sheet)

- Contiguous memory → **O(1) index**, cache-friendly.
- `append` / `pop()` at the end: **O(1)**. Insert or delete at the front or middle: **O(n)**.
- Search by value: **O(n)**. Need fast lookup? Use a set or dict.
- Python `list` = a dynamic array of references, grown by about 12.5%.
- Use `deque` for queues (`popleft` is O(1)).
- Key patterns: **running state**, **write index**, **reverse trick**, **prefix/suffix**, **Kadane**, **index-as-hash**, **merge from the back**.
- 2D grid: `[[0] * c for _ in range(r)]`.
- Edge cases: empty, single element, all same, negatives, k > n.
