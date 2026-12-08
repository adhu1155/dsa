# 16 · Quick Sort

> **Stage:** 04 Sorting & Searching · **Importance:** 🟠 High · **Prerequisites:** Recursion, Two Pointers
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Quicksort** is a **divide & conquer** sorting algorithm that does its work **before** recursing:

1. **Pick a pivot** element.
2. **Partition:** rearrange the array so that everything **smaller than the pivot** is on its left and everything **larger** is on its right. The pivot is now in its **final sorted position**.
3. **Recurse** on the left part and the right part. There's **no merge step**.

Key facts:
- **O(n log n) on average**, but **O(n²) in the worst case** (when the pivots are consistently terrible).
- **In-place:** only O(log n) stack space on average.
- **Not stable.**
- Very fast in practice thanks to tight loops and cache-friendly access. C's `qsort`, C++'s `std::sort` (introsort) and Java's sort for primitives (dual-pivot quicksort) are built on it.

Its sibling **Quickselect** uses the same partition step to find the **k-th smallest** element in **O(n) average**, without sorting everything.

## 2. Real-life example (daily things)

### 👫 Organising a class by height around one student

A teacher picks one student, say Riya, as the **pivot** and says: *"Everyone shorter than Riya, go to the left wall. Everyone taller, go to the right wall."*
- Riya now stands in **exactly the right spot**. Everyone to her left is shorter and everyone to her right is taller, even though neither group is sorted yet.
- The teacher repeats the same trick **within each group**, picking a new pivot each time, until every group has one person or nobody.

If the teacher keeps choosing the **shortest** kid as the pivot, one wall gets everybody and the other gets nobody. The process crawls along one kid at a time. That's the **O(n²) worst case**, and it's why the pivot choice matters. Picking a **random** kid avoids it almost always.

### 📚 Splitting a bookshelf around one book

Pick one book. Put all thinner books on the left of the shelf and all thicker books on the right. That book is now in place. Repeat for each side.

### 🏅 Finding the median-height student (quickselect)

You want only the **middle** student, not the full ordering. After the first split around Riya, if 12 kids went left and you want the 15th shortest, you **ignore the left group completely** and only search the right one. That's quickselect: you recurse into **one side only**, so it's O(n) on average.

## 3. How it works (internals)

### Lomuto partition (simple, pivot = last element)

```
a = [7, 2, 1, 8, 6, 3, 5, 4],  pivot = 4
i = boundary of the "< pivot" zone

scan j over 0..6:
  7 ≥ 4 → skip
  2 < 4 → swap into zone   [2, 7, 1, 8, 6, 3, 5, 4]
  1 < 4 → swap into zone   [2, 1, 7, 8, 6, 3, 5, 4]
  8, 6 → skip
  3 < 4 → swap into zone   [2, 1, 3, 8, 6, 7, 5, 4]
  5 → skip
finally swap the pivot to the boundary → [2, 1, 3, 4, 6, 7, 5, 8]
                                                  ^ pivot in its final place (index 3)
```

### Hoare partition (two pointers from both ends)

`i` moves right until it finds an element ≥ the pivot, and `j` moves left until it finds one ≤ the pivot. Swap them and repeat until they cross. It does about **3× fewer swaps** than Lomuto and handles duplicates better, but it's trickier to get right: the pivot doesn't necessarily end up at the returned index.

### 3-way partition (Dutch national flag) for many duplicates

Split into `< pivot`, `== pivot` and `> pivot` (the same idea as Sort Colors in topic 09). Then recurse only on the `<` and `>` parts. With lots of equal keys, this avoids the O(n²) slowdown that plain partitioning suffers.

### Why average O(n log n) but worst O(n²)

| Pivot quality | Split | Recurrence | Result |
|---|---|---|---|
| Perfect (the median) | n/2 and n/2 | T(n) = 2T(n/2) + n | **O(n log n)** |
| Decent (any constant fraction, e.g. 10%/90%) | n/10 and 9n/10 | depth stays O(log n) | **O(n log n)** |
| Terrible (min or max every time) | 0 and n − 1 | T(n) = T(n−1) + n | **O(n²)** |

**Classic trap:** choosing the first or last element as the pivot on **already-sorted** input gives the terrible case every time.

### Fixing the worst case

- **Random pivot:** the expected time is O(n log n) on *every* input. This is the standard interview answer.
- **Median-of-three:** use the median of the first, middle and last elements.
- **Introsort:** switch to heapsort when the recursion gets too deep. This guarantees O(n log n) and is what C++ `std::sort` does.
- **Recurse on the smaller side first** (and loop on the larger one) to keep the stack at **O(log n)** even in bad cases.

### Quickselect

Partition once. The pivot lands at index `p`.
- If `p == k`, you've found the k-th smallest.
- If `k < p`, recurse **left only**. Otherwise recurse **right only**.

On average: n + n/2 + n/4 + … ≈ **2n → O(n)**. Worst case O(n²). Use a random pivot.

## 4. Operations & Complexity

| Aspect | Quicksort | Quickselect |
|---|---|---|
| Best / average time | O(n log n) | O(n) |
| Worst time | O(n²) | O(n²) |
| Extra space | O(log n) average stack (O(n) worst unless you recurse on the smaller side) | O(1) iterative |
| Stable | ❌ | — |
| In-place | ✅ | ✅ |

| Sorting algorithm comparison | Quick | Merge (15) | Heap (23) | Timsort |
|---|---|---|---|---|
| Average | n log n | n log n | n log n | n log n |
| Worst | **n²** | n log n | n log n | n log n |
| Extra space | log n | **n** | 1 | n |
| Stable | ❌ | ✅ | ❌ | ✅ |
| Practical speed on arrays | 🚀 Fastest usually | Good | Slower (poor cache use) | Excellent on real-world data |

## 5. When to use / When not to

**Use quicksort / quickselect when:**
- You're sorting **arrays in memory** and want speed with **little extra space**.
- Stability **doesn't matter** (plain numbers, for example).
- You need the **k-th smallest/largest**, the **median** or the **top k** elements → **quickselect** in O(n) average.
- You need to **partition** data by some rule: evens before odds, a pivot value, colours.

**Prefer something else when:**
- You need **stability** → merge sort / Timsort.
- You need a **guaranteed** worst case (real-time systems, adversarial input) → merge sort, heapsort or introsort.
- You're sorting a **linked list** → merge sort.
- **Top-k from a stream**, or when k is tiny compared with n → a heap (topic 23) in O(n log k).
- In Python everyday code, use `sorted()`. For top-k, `heapq.nlargest(k, data)`.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Full quicksort** | Random pivot + partition + recurse | Sort an Array |
| **Quickselect (k-th element)** | Partition and recurse into one side | Kth Largest Element, Find the Kth Largest Integer |
| **Top-k by a key** | Quickselect on distances or frequencies | K Closest Points to Origin, Top K Frequent Elements |
| **Partition only** | One pass, no recursion | Sort Array By Parity, Partition Array According to Given Pivot |
| **3-way partition** | `<`, `==`, `>` regions | Sort Colors (topic 09), arrays with many duplicates |
| **Median then rearrange** | Find the median with quickselect, then place elements | Wiggle Sort II |

## 7. Code template (Python)

```python
import random


# ---------- Lomuto partition ----------
def lomuto_partition(a, lo, hi):
    """Partition a[lo..hi] around a random pivot. Returns the pivot's final index."""
    r = random.randint(lo, hi)
    a[r], a[hi] = a[hi], a[r]               # move the random pivot to the end
    pivot, i = a[hi], lo
    for j in range(lo, hi):
        if a[j] < pivot:
            a[i], a[j] = a[j], a[i]
            i += 1
    a[i], a[hi] = a[hi], a[i]
    return i


def quicksort(a):
    def sort(lo, hi):
        while lo < hi:                      # loop on the larger side, recurse on the smaller
            p = lomuto_partition(a, lo, hi)
            if p - lo < hi - p:
                sort(lo, p - 1)
                lo = p + 1
            else:
                sort(p + 1, hi)
                hi = p - 1

    sort(0, len(a) - 1)
    return a


# ---------- Hoare partition ----------
def quicksort_hoare(a):
    def sort(lo, hi):
        if lo >= hi:
            return
        pivot = a[random.randint(lo, hi)]
        i, j = lo - 1, hi + 1
        while True:
            i += 1
            while a[i] < pivot:
                i += 1
            j -= 1
            while a[j] > pivot:
                j -= 1
            if i >= j:
                break
            a[i], a[j] = a[j], a[i]
        sort(lo, j)                         # note: j, not j - 1, with Hoare
        sort(j + 1, hi)

    sort(0, len(a) - 1)
    return a


# ---------- 3-way partition: great with many duplicates ----------
def quicksort_3way(a):
    def sort(lo, hi):
        if lo >= hi:
            return
        pivot = a[random.randint(lo, hi)]
        lt, i, gt = lo, lo, hi              # a[lo:lt] < p, a[lt:i] == p, a[gt+1:hi+1] > p
        while i <= gt:
            if a[i] < pivot:
                a[lt], a[i] = a[i], a[lt]; lt += 1; i += 1
            elif a[i] > pivot:
                a[i], a[gt] = a[gt], a[i]; gt -= 1
            else:
                i += 1
        sort(lo, lt - 1)
        sort(gt + 1, hi)

    sort(0, len(a) - 1)
    return a


# ---------- Quickselect: k-th smallest (0-based), O(n) average ----------
def quickselect(a, k):
    a = a[:]
    lo, hi = 0, len(a) - 1
    while True:
        p = lomuto_partition(a, lo, hi)
        if p == k:
            return a[p]
        if k < p:
            hi = p - 1
        else:
            lo = p + 1


def kth_largest(nums, k):
    return quickselect(nums, len(nums) - k)


def k_closest(points, k):
    """Quickselect on squared distance. Returns k points in any order."""
    pts = points[:]
    dist = lambda p: p[0] * p[0] + p[1] * p[1]
    lo, hi = 0, len(pts) - 1
    while lo < hi:
        r = random.randint(lo, hi)
        pts[r], pts[hi] = pts[hi], pts[r]
        pivot, i = dist(pts[hi]), lo
        for j in range(lo, hi):
            if dist(pts[j]) < pivot:
                pts[i], pts[j] = pts[j], pts[i]
                i += 1
        pts[i], pts[hi] = pts[hi], pts[i]
        if i == k:
            break
        if i < k:
            lo = i + 1
        else:
            hi = i - 1
    return pts[:k]


if __name__ == "__main__":
    for _ in range(300):
        data = [random.randint(-20, 20) for _ in range(random.randint(0, 40))]
        expected = sorted(data)
        assert quicksort(data[:]) == quicksort_hoare(data[:]) == quicksort_3way(data[:]) == expected
        if data:
            k = random.randrange(len(data))
            assert quickselect(data, k) == expected[k]

    assert quicksort(list(range(2000))) == list(range(2000))   # sorted input is fine with a random pivot
    assert quicksort_3way([5] * 2000) == [5] * 2000           # all duplicates is fine with 3-way
    assert kth_largest([3, 2, 1, 5, 6, 4], 2) == 5
    assert kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4) == 4
    assert sorted(k_closest([[3, 3], [5, -1], [-2, 4]], 2)) == [[-2, 4], [3, 3]]
    print("all quick sort examples passed")
```

## 8. Pitfalls & edge cases

- **Fixed first/last pivot + sorted input → O(n²)** and very deep recursion (`RecursionError` in Python). Always randomise.
- **Many duplicates** with a 2-way Lomuto partition → O(n²) behaviour. Use a 3-way partition, or Hoare.
- **Hoare's recursion bounds** are `(lo, j)` and `(j + 1, hi)`, not `p - 1` and `p + 1`. Mixing up the Lomuto and Hoare conventions causes infinite loops or wrong results.
- **Off-by-one in partition loops.** Lomuto scans `lo..hi-1` (the pivot sits at `hi`).
- **Quickselect's k convention.** Be clear whether k is 0- or 1-based, and whether you want the smallest or largest. The k-th largest is index `n - k` in sorted order.
- **Quicksort is not stable.** Don't use it when equal keys must keep their order.
- **Stack depth.** Recurse on the smaller part and loop on the larger part to bound the stack at O(log n).
- **Quickselect mutates its input.** Copy it if the caller needs the original order.
- **Edge cases:** empty, one element, two elements, all equal, sorted, reverse sorted.

## 9. Quick revision (cheat sheet)

- **Pick a pivot → partition (< left, > right) → recurse on both sides.** No merge step.
- Average **O(n log n)**, worst **O(n²)** (bad pivots). In-place, O(log n) stack, **not stable**.
- **Random pivot** (or median-of-three) avoids the worst case in practice. **Introsort** guarantees n log n.
- **Lomuto:** simple, pivot at the end. **Hoare:** fewer swaps, recurse on `(lo, j)` and `(j+1, hi)`. **3-way:** for duplicates.
- **Quickselect:** recurse into one side → **O(n) average** for the k-th element, median or top-k.
- k-th largest = the `(n − k)`-th smallest (0-based).
- Need stability or a guaranteed worst case → merge sort. Top-k from a stream → heap.
