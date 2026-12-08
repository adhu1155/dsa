# 14 · Basic Sorts (Bubble, Selection, Insertion)

> **Stage:** 04 Sorting & Searching · **Importance:** 🟢 Low · **Prerequisites:** Arrays
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Sorting** means arranging items in order (ascending, descending, or by some key).
The three **basic** (or "elementary") sorts are simple **O(n²)** algorithms:

| Algorithm | One-line idea |
|---|---|
| **Bubble sort** | Repeatedly swap **adjacent** items that are out of order. Big items "bubble up" to the end |
| **Selection sort** | Repeatedly **select the smallest** remaining item and put it next in line |
| **Insertion sort** | Take items one by one and **insert** each into its correct place among the already-sorted ones |

You'll rarely write these in real code. In Python you call `sorted()` or `list.sort()`, which use **Timsort**, an O(n log n) algorithm. They're still worth learning because:
- They teach the core vocabulary: **comparisons, swaps, stability, in-place, adaptive**.
- **Insertion sort** is genuinely useful for **small or nearly-sorted** data. Timsort uses it internally on small runs.
- They're a common warm-up in interviews, and they explain why faster sorts (topics 15–17) matter.

This topic also covers **how to sort well in Python** (`key`, `reverse`, stability, custom comparisons).

## 2. Real-life example (daily things)

### 🃏 Sorting a hand of playing cards (insertion sort)

You pick up cards one at a time. Each new card is **slid into the right spot** among the cards already in your hand, which are always kept in order.
- If the cards arrive **almost sorted**, each one barely moves, so it's very fast.
- If they arrive in **reverse order**, every card travels all the way to the front, which is slow.

That's insertion sort: **adaptive** and great for nearly-sorted input.

### 👟 Lining up kids by height (selection sort)

A PE teacher looks over all the kids, **picks the shortest**, and sends them to the front. Then the teacher picks the shortest of the rest, sends them second, and so on.
- The teacher always scans everyone who's left, even if the kids were already in order. That's why selection sort is **not adaptive**.
- Each kid moves **once**, so there are few swaps (n − 1 at most).

### 🫧 Neighbours swapping places (bubble sort)

Kids stand in a line. Walking from left to right, any kid who is **taller than the kid to their right** swaps with them. After one walk, the tallest kid has "bubbled" to the end. Repeat until a full walk happens with **no swaps**.

### 📋 Stability: sorting a class list

A list is already sorted **by name**. Now you sort it **by grade**. A **stable** sort keeps students with the same grade **still in name order**. An unstable sort might shuffle them. Spreadsheet users rely on this when they sort by one column and then another.

## 3. How it works (internals)

### Bubble sort

```
[5, 1, 4, 2]   compare 5,1 → swap → [1, 5, 4, 2]
               compare 5,4 → swap → [1, 4, 5, 2]
               compare 5,2 → swap → [1, 4, 2, 5]    ← 5 is now in its final place
pass 2:        ...                   [1, 2, 4, 5]
pass 3:        no swaps → stop early
```

After pass `i`, the last `i` elements are in their final places. **Early exit:** if a pass makes no swaps, the array is sorted. That makes the best case O(n).

### Selection sort

```
[5, 1, 4, 2]   min of all = 1 → swap with index 0 → [1, 5, 4, 2]
               min of [5,4,2] = 2 → swap with index 1 → [1, 2, 4, 5]
               ...
```

It always does about n²/2 comparisons, but at most n − 1 swaps. It's **not stable**: the long-distance swap can jump an equal element over another.

### Insertion sort

```
[5, 1, 4, 2]   sorted part: [5]
insert 1 →     [1, 5, 4, 2]      (5 shifts right)
insert 4 →     [1, 4, 5, 2]      (5 shifts right)
insert 2 →     [1, 2, 4, 5]      (5 and 4 shift right)
```

**Invariant:** `a[:i]` is always sorted. The number of shifts equals the number of **inversions** (out-of-order pairs), so the cost is **O(n + inversions)**: O(n) for sorted input and O(n²) for reversed input.

### Key properties (vocabulary)

| Property | Meaning |
|---|---|
| **In-place** | Uses O(1) extra memory |
| **Stable** | Equal elements keep their original relative order |
| **Adaptive** | Runs faster when the input is partly sorted |
| **Online** | Can sort items as they arrive (insertion sort can) |
| **Comparison sort** | Only compares pairs. Any comparison sort needs Ω(n log n) comparisons in the worst case |

### Sorting in Python (what you'll actually use)

- `sorted(iterable)` returns a **new** list. `lst.sort()` sorts **in place** and returns `None`.
- Both use **Timsort**: O(n log n) worst case, O(n) on already-sorted data, and **stable**.
- `key=` transforms each item before comparing: `sorted(words, key=len)`.
- `reverse=True` sorts descending (still stable).
- Sort by several keys with a tuple: `key=lambda s: (-s.grade, s.name)`.
- Custom pairwise logic: `functools.cmp_to_key`.

## 4. Operations & Complexity

| Algorithm | Best | Average | Worst | Extra space | Stable | Adaptive |
|---|---|---|---|---|---|---|
| Bubble (with early exit) | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ❌ | ❌ |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ |
| *Python `sorted` (Timsort)* | O(n) | O(n log n) | O(n log n) | O(n) | ✅ | ✅ |

| Count | Bubble | Selection | Insertion |
|---|---|---|---|
| Comparisons | ~n²/2 | ~n²/2 (always) | ~n²/4 on average |
| Swaps/moves | = inversions | ≤ n − 1 | = inversions |

## 5. When to use / When not to

**Use a basic sort when:**
- **n is tiny** (fewer than about 20–50 items). Low overhead beats an asymptotically faster algorithm.
- The data is **nearly sorted** → **insertion sort** runs in close to O(n).
- **Writes are expensive** (for example flash memory) → **selection sort** does the fewest swaps.
- You need to learn or explain sorting, or an interviewer asks for one.

**Don't use them when:**
- n is large and the order is random → use `sorted()` (Timsort), or merge, quick or heap sort (O(n log n)).
- Keys are small integers in a bounded range → counting or radix sort (topic 17) can be O(n).

**In real Python code, always use `sorted()` / `.sort()`.** Hand-written sorts are slower and more error-prone.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Sort with a key** | `key=` function, tuple keys for ties | Sort the People, Sort Array by Increasing Frequency |
| **Custom comparison** | `cmp_to_key` when the order depends on a pair | Largest Number |
| **Sort first, then scan** | Sorting makes neighbours meaningful | Largest Perimeter Triangle, Find Target Indices |
| **Insertion into a sorted structure** | Keep a sorted list as items arrive | Insertion Sort List, `bisect.insort` |
| **Counting inversions** | Swaps in bubble/insertion sort = inversions | Merge sort counts them in O(n log n) (topic 15) |
| **Stability exploitation** | Sort by the secondary key first, then the primary key | Multi-key sorting without tuple keys |

## 7. Code template (Python)

```python
from functools import cmp_to_key


def bubble_sort(a):
    a = a[:]                                    # don't modify the caller's list
    n = len(a)
    for i in range(n - 1):
        swapped = False
        for j in range(n - 1 - i):              # the last i items are already in place
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
                swapped = True
        if not swapped:                         # early exit → O(n) on sorted input
            break
    return a


def selection_sort(a):
    a = a[:]
    n = len(a)
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            if a[j] < a[m]:
                m = j
        a[i], a[m] = a[m], a[i]                 # at most one swap per pass
    return a


def insertion_sort(a):
    a = a[:]
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1
        while j >= 0 and a[j] > key:            # strict > keeps the sort stable
            a[j + 1] = a[j]                     # shift right
            j -= 1
        a[j + 1] = key
    return a


def count_inversions_naive(a):
    """Pairs i < j with a[i] > a[j]. Equals the number of bubble/insertion swaps. O(n^2)."""
    return sum(1 for i in range(len(a)) for j in range(i + 1, len(a)) if a[i] > a[j])


# ---------- Sorting in Python: the tools you'll actually use ----------
def python_sorting_demo():
    people = [("asha", 90), ("ben", 85), ("chen", 90), ("dev", 70)]

    by_score_desc_then_name = sorted(people, key=lambda p: (-p[1], p[0]))

    # Stability trick: sort by the secondary key first, then by the primary key
    stable = sorted(people, key=lambda p: p[0])          # by name
    stable = sorted(stable, key=lambda p: p[1], reverse=True)  # by score; ties keep name order

    # Custom comparison: arrange numbers to form the largest number
    def cmp(x, y):
        return -1 if x + y > y + x else (1 if x + y < y + x else 0)
    largest = "".join(sorted(map(str, [3, 30, 34, 5, 9]), key=cmp_to_key(cmp)))

    return by_score_desc_then_name, stable, largest


if __name__ == "__main__":
    import random
    for _ in range(200):
        data = [random.randint(-50, 50) for _ in range(random.randint(0, 30))]
        expected = sorted(data)
        assert bubble_sort(data) == selection_sort(data) == insertion_sort(data) == expected

    assert count_inversions_naive([2, 4, 1, 3, 5]) == 3

    ranked, stable, largest = python_sorting_demo()
    assert ranked == [("asha", 90), ("chen", 90), ("ben", 85), ("dev", 70)]
    assert stable == ranked
    assert largest == "9534330"

    # Stability check for insertion sort: sort by the first item only
    pairs = [(1, "a"), (0, "b"), (1, "c"), (0, "d")]
    keyed = sorted(pairs, key=lambda p: p[0])
    assert keyed == [(0, "b"), (0, "d"), (1, "a"), (1, "c")]   # original order kept within ties
    print("all basic sort examples passed")
```

## 8. Pitfalls & edge cases

- **`lst.sort()` returns `None`.** `x = lst.sort()` sets `x` to `None`. Use `sorted(lst)` when you want a new list.
- **Off-by-one in the inner loops.** Bubble's inner loop runs to `n - 1 - i`. Insertion's `while` must check `j >= 0` **first**.
- **Breaking stability.** In insertion sort, using `>=` instead of `>` moves equal elements past each other.
- **Selection sort is not stable** because of its long-distance swap.
- **Mixed types.** Python 3 can't compare `int` with `str` (`TypeError`). Normalise the keys first.
- **Sorting strings that hold numbers.** `"10" < "9"` is True. Use `key=int`.
- **Descending order with ties:** `reverse=True` keeps stability. Negating numeric keys (`-x`) works too, but not for strings.
- **Edge cases:** empty list, one element, all equal, already sorted, reverse sorted, negatives.
- **Using O(n²) sorts on big inputs.** Sorting 10⁵ items with insertion sort means about 10¹⁰ steps, so it won't finish (TLE on LeetCode).

## 9. Quick revision (cheat sheet)

- **Bubble:** swap adjacent out-of-order items. Exit early if a pass has no swaps. Stable. O(n²), best case O(n).
- **Selection:** pick the min and swap it into place. Always O(n²), ≤ n − 1 swaps, **not stable**.
- **Insertion:** insert into the sorted prefix. **O(n + inversions)**. Stable, adaptive, online. The best basic sort.
- All three are **in-place**, with O(1) extra space.
- Vocabulary: **stable, in-place, adaptive, online, comparison sort** (lower bound Ω(n log n)).
- Python: `sorted()` / `.sort()` use **Timsort**: stable, O(n log n), O(n) on sorted data.
- `key=lambda x: (primary, secondary)`, `reverse=True`, `cmp_to_key` for pairwise rules.
- Use basic sorts only for **tiny or nearly-sorted** data, or for learning.
