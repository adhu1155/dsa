# 15 · Merge Sort

> **Stage:** 04 Sorting & Searching · **Importance:** 🟠 High · **Prerequisites:** Recursion, Arrays
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Merge sort** is a **divide & conquer** sorting algorithm:

1. **Divide:** split the array into two halves.
2. **Conquer:** recursively sort each half.
3. **Combine:** **merge** the two sorted halves into one sorted array.

The magic is in the **merge** step. Two already-sorted lists can be combined in **linear time** by repeatedly taking the smaller front element.

Key facts:
- **O(n log n)** in the best, average **and worst** case. There are no bad inputs.
- **Stable:** equal elements keep their order.
- Needs **O(n) extra memory** for arrays (it's not in-place).
- The basis of **Timsort** (Python's `sorted`), of **external sorting** (data bigger than RAM), and of the **"merge-and-count"** trick for inversions.

## 2. Real-life example (daily things)

### 📝 Sorting a huge pile of exam papers with friends

A teacher has 1,000 exam papers to sort by roll number.
1. They **split** the pile in half and give each half to a helper.
2. Each helper splits their pile again and passes the halves on… until each person holds **one paper**. One paper is already sorted, which is the **base case**.
3. Now the piles come back **merged**: two people each hold a sorted pile, compare the **top papers**, and move the **smaller roll number** onto a new pile. They repeat until both piles are empty.
4. The merged piles keep combining in pairs until the teacher holds one fully sorted stack.

Each "round" of merging touches every paper once (n work), and there are about log₂(1000) ≈ 10 rounds. That's **n log n**.

### 🚶 Merging two sorted queues into one

Two queues of people, each already sorted by height, need to merge into one sorted queue at a single gate. The gatekeeper looks at the **two front people** and lets the **shorter** one through first, again and again. When one queue empties, everyone left in the other queue just walks through. That's the **merge** step, and it takes **linear time**.

### 📚 Combining two sorted bookshelves

Two shelves are each alphabetised. To combine them onto a new shelf, repeatedly take whichever **leftmost book** comes first alphabetically. You never have to go back.

## 3. How it works (internals)

### The recursion

```
                 [38, 27, 43, 3, 9, 82, 10]
                 /                       \
        [38, 27, 43, 3]            [9, 82, 10]
         /         \                /       \
     [38, 27]    [43, 3]        [9, 82]    [10]
      /   \       /   \          /   \
    [38] [27]   [43]  [3]      [9]  [82]          ← base cases (size 1)
      \   /       \   /          \   /
     [27, 38]    [3, 43]        [9, 82]    [10]   ← merge
         \         /                \       /
        [3, 27, 38, 43]            [9, 10, 82]
                 \                       /
                 [3, 9, 10, 27, 38, 43, 82]
```

### The merge step (two pointers)

```
left  = [3, 27, 38, 43]    right = [9, 10, 82]
          ^                          ^
take 3 → out = [3]                  (i moves)
take 9 → out = [3, 9]               (j moves)
take 10 → out = [3, 9, 10]
take 27, 38, 43 → ...
right has 82 left → append the remaining items
```

Use `<=` when comparing (`left[i] <= right[j]`), so equal elements from the **left** go first. That keeps the sort **stable**.

### Why O(n log n)

- The array halves at each level → **log₂ n levels**.
- Each level merges a total of **n elements** → O(n) per level.
- Total: **O(n log n)**. As a recurrence: `T(n) = 2T(n/2) + O(n)` → O(n log n) (Master Theorem, topic 19).

### Space

- Arrays: the merge needs a temporary buffer → **O(n)** extra, plus **O(log n)** recursion stack.
- **Linked lists:** merging just relinks nodes, so it needs **no extra buffer**. That's why merge sort is *the* way to sort a linked list (O(log n) stack, or O(1) with bottom-up).

### Bottom-up (iterative) merge sort

Skip recursion. Merge runs of size 1 into runs of size 2, then 4, then 8, and so on. Same O(n log n), no recursion stack.

### Counting inversions during the merge

An **inversion** is a pair i < j with a[i] > a[j]. During a merge, when you take `right[j]` before the remaining `left[i:]`, **every remaining left element** forms an inversion with `right[j]`. Add `len(left) - i`. That counts all inversions in **O(n log n)** instead of O(n²). The same "merge-and-count" idea solves *Count of Smaller Numbers After Self* and *Reverse Pairs*.

### Real-world variants

- **Timsort** (Python, Java objects): finds existing sorted "runs" in the data, extends short runs with insertion sort, and merges runs cleverly. It's O(n) on already-sorted data.
- **External merge sort:** sort chunks that fit in RAM, write them to disk, then **k-way merge** the sorted chunks with a heap (topic 23). Databases use this for big `ORDER BY` queries.

## 4. Operations & Complexity

| Aspect | Merge sort |
|---|---|
| Time (best / average / worst) | **O(n log n)** / O(n log n) / O(n log n) |
| Extra space (arrays) | O(n) buffer + O(log n) stack |
| Extra space (linked list) | O(log n) recursive, O(1) bottom-up |
| Stable | ✅ Yes |
| In-place | ❌ No (for arrays) |
| Adaptive | ❌ Plain merge sort isn't. Timsort is |
| Merge two sorted lists of sizes n, m | O(n + m) |
| k-way merge of N total items | O(N log k) with a heap |
| Count inversions | O(n log n) |

**Compared with quicksort (topic 16):** merge sort has a guaranteed O(n log n) and is stable. Quicksort is in-place and usually faster in practice on arrays, but its worst case is O(n²).

## 5. When to use / When not to

**Use merge sort when:**
- You need a **guaranteed O(n log n)** worst case.
- You need a **stable** sort (sorting records by several keys).
- You're sorting a **linked list**. No random access is needed, and no extra buffer either.
- The data is **too big for memory** (external sorting), or arrives as **sorted streams** to combine.
- You need to **count inversions** or answer "how many elements to the right are smaller".
- It's easy to parallelise: the two halves are independent.

**Prefer something else when:**
- Memory is tight and you're sorting arrays → in-place quicksort or heapsort.
- Keys are small bounded integers → counting or radix sort (topic 17).
- In Python, just call `sorted()`. Write merge sort yourself only for learning, interviews, linked lists or the merge-and-count trick.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Merge two sorted sequences** | Two pointers, take the smaller | Merge Sorted Array (topic 03), Merge Two Sorted Lists (topic 06) |
| **Full merge sort** | Split, recurse, merge | Sort an Array |
| **Merge sort on a linked list** | Find the middle (fast/slow), split, merge | Sort List |
| **Merge-and-count** | Count cross pairs during the merge | Count inversions, Count of Smaller Numbers After Self, Reverse Pairs |
| **k-way merge** | Merge pairwise (divide & conquer) or with a heap | Merge k Sorted Lists |
| **Merge of intervals / events** | Sort by start, then sweep and merge | Merge Intervals (comes up often) |
| **Bottom-up merging** | Runs of width 1, 2, 4, … | O(1)-space linked list sort |

## 7. Code template (Python)

```python
# ---------- Merge two sorted lists: the core building block ----------
def merge(left, right):
    out, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:          # <= keeps it stable
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    out.extend(left[i:])                 # at most one of these has items left
    out.extend(right[j:])
    return out


# ---------- Top-down merge sort ----------
def merge_sort(a):
    if len(a) <= 1:
        return a[:]
    mid = len(a) // 2
    return merge(merge_sort(a[:mid]), merge_sort(a[mid:]))


# ---------- Index-based version (avoids slicing at every level) ----------
def merge_sort_inplace(a):
    buf = a[:]                               # one shared buffer

    def sort(lo, hi):                        # sorts a[lo:hi]
        if hi - lo <= 1:
            return
        mid = (lo + hi) // 2
        sort(lo, mid)
        sort(mid, hi)
        if a[mid - 1] <= a[mid]:             # already in order: skip the merge
            return
        buf[lo:hi] = a[lo:hi]
        i, j = lo, mid
        for k in range(lo, hi):
            if j >= hi or (i < mid and buf[i] <= buf[j]):
                a[k] = buf[i]; i += 1
            else:
                a[k] = buf[j]; j += 1

    sort(0, len(a))
    return a


# ---------- Bottom-up (no recursion) ----------
def merge_sort_bottom_up(a):
    a = a[:]
    width = 1
    while width < len(a):
        for lo in range(0, len(a), 2 * width):
            mid, hi = min(lo + width, len(a)), min(lo + 2 * width, len(a))
            a[lo:hi] = merge(a[lo:mid], a[mid:hi])
        width *= 2
    return a


# ---------- Merge-and-count: inversions in O(n log n) ----------
def count_inversions(a):
    def go(arr):
        if len(arr) <= 1:
            return arr, 0
        mid = len(arr) // 2
        left, x = go(arr[:mid])
        right, y = go(arr[mid:])
        merged, i, j, cross = [], 0, 0, 0
        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                merged.append(left[i]); i += 1
            else:
                merged.append(right[j]); j += 1
                cross += len(left) - i       # every remaining left item is > right[j]
        merged += left[i:] + right[j:]
        return merged, x + y + cross

    return go(list(a))[1]


# ---------- Merge sort on a linked list ----------
class ListNode:
    def __init__(self, val=0, next=None):
        self.val, self.next = val, next


def sort_list(head):
    if not head or not head.next:
        return head
    slow, fast = head, head.next             # find the middle (the first middle for even length)
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    second, slow.next = slow.next, None      # split into two lists
    a, b = sort_list(head), sort_list(second)
    dummy = tail = ListNode()
    while a and b:
        if a.val <= b.val:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a or b
    return dummy.next


if __name__ == "__main__":
    import random
    for _ in range(300):
        data = [random.randint(-100, 100) for _ in range(random.randint(0, 40))]
        expected = sorted(data)
        assert merge_sort(data) == merge_sort_bottom_up(data) == expected
        assert merge_sort_inplace(data[:]) == expected

    assert merge([1, 4, 9], [2, 3, 10, 11]) == [1, 2, 3, 4, 9, 10, 11]
    assert count_inversions([2, 4, 1, 3, 5]) == 3
    assert count_inversions([5, 4, 3, 2, 1]) == 10 and count_inversions([]) == 0

    # stability: sort (key, tag) pairs by key only, using a wrapper object
    class Item:
        def __init__(self, k, tag): self.k, self.tag = k, tag
        def __le__(self, other): return self.k <= other.k
    items = [Item(1, "a"), Item(0, "b"), Item(1, "c"), Item(0, "d")]
    assert [it.tag for it in merge_sort(items)] == ["b", "d", "a", "c"]

    head = None
    for v in reversed([4, 2, 1, 3, 2]):
        head = ListNode(v, head)
    out, node = [], sort_list(head)
    while node:
        out.append(node.val); node = node.next
    assert out == [1, 2, 2, 3, 4]
    print("all merge sort examples passed")
```

## 8. Pitfalls & edge cases

- **Forgetting the leftovers** after the merge loop. One side usually still has items.
- **Using `<` instead of `<=`** in the merge breaks **stability**.
- **Infinite recursion** if the base case is `len(a) == 0` only. Arrays of size 1 must stop too.
- **Slicing costs.** `a[:mid]` copies at every level. That's fine (it's still O(n log n) in total), but the index-based version with one buffer is leaner.
- **Linked list split:** start `fast = head.next` (not `head`), so a 2-node list splits into 1 + 1 instead of looping forever.
- **Counting inversions:** add `len(left) - i` only when taking from the **right**, and use `<=` so equal values aren't counted.
- **Memory:** O(n) extra for arrays can matter with huge data.
- **Recursion depth** is only log₂ n (about 20 for a million items), so Python's limit isn't a problem here.
- **Edge cases:** empty, single element, all equal, already sorted, reverse sorted, negatives, duplicates.

## 9. Quick revision (cheat sheet)

- **Split → sort halves → merge.** Base case: size ≤ 1.
- **Merge** = two pointers, take the smaller (`<=` for stability), then append the leftovers. O(n + m).
- `T(n) = 2T(n/2) + O(n)` → **O(n log n) always**.
- Arrays: **O(n) extra space**. Linked lists: no buffer needed, so it's the best way to sort a list.
- **Stable**, **predictable**, **parallelisable**, works for **external** sorting.
- **Merge-and-count:** when taking from the right, add `len(left) - i` → inversions in O(n log n).
- **k-way merge:** pairwise divide & conquer, or a heap → O(N log k).
- Python's `sorted` = **Timsort**, a merge sort + insertion sort hybrid.
