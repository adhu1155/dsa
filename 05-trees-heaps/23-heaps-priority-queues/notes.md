# 23 · Heaps / Priority Queues

> **Stage:** 05 Trees & Heaps · **Importance:** 🔴 Critical · **Prerequisites:** Arrays, Binary Trees
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **priority queue** is an abstract data type where you can:
- **push** an item with a priority, and
- **pop** the item with the **highest priority** (the smallest or the largest), **not** the oldest one.

A **binary heap** is the standard way to implement it: a **complete binary tree** stored in an **array**, which satisfies the **heap property**:

| Type | Heap property | Top of the heap |
|---|---|---|
| **Min-heap** | Every parent ≤ its children | The **smallest** element |
| **Max-heap** | Every parent ≥ its children | The **largest** element |

```
Min-heap as a tree:            Stored as an array:
          1                    index: 0  1  2  3  4  5
        /   \                  value: 1  3  2  7  4  5
       3     2
      / \   /
     7   4 5
```

The heap is **not sorted**. Siblings can be in any order. It only guarantees that the **top** is the min (or max). That weaker promise is what makes it fast: **O(1) peek, O(log n) push and pop**.

Python's `heapq` module turns a plain `list` into a **min-heap**.

## 2. Real-life example (daily things)

### 🏥 The hospital emergency room

Patients don't get seen in arrival order. A heart attack goes before a sprained ankle, even if the ankle arrived first. Every time a doctor is free, they take **the most urgent patient**. When new patients arrive, they're slotted in by urgency. That's a **priority queue**.

### ✈️ Airport boarding by group

Business class, then priority members, then group 1, group 2… Passengers with the highest priority board first, whatever time they reached the gate.

### 🏢 Company seniority (the heap property)

In a company, **every manager is more senior than the people who report to them**. But two colleagues at the same level could be in either order, and nobody keeps them sorted. To find the most senior person, look at the **top**. That's the heap property: parent ≥ children, with no ordering between siblings.

When the CEO retires (pop), the people below compete: the most senior of the direct reports moves up, and the gap travels downward. That's **sift-down**, and it touches only one path from top to bottom (log n people), not the whole company.

### 🏆 Keeping a top-3 leaderboard (a heap of size k)

You want the **3 highest scores** from thousands of players. Keep just 3 scores, and always know the **lowest of your top 3**. When a new score comes in, compare it **only** with that lowest one: if it's bigger, it replaces it. That's a **min-heap of size k**: O(n log k) instead of sorting everything.

### 📏 Finding the median height in a class (two heaps)

Split the class into a **shorter half** and a **taller half**. Keep track of the **tallest of the short half** (a max-heap) and the **shortest of the tall half** (a min-heap). The median is right at the boundary between them. When a new student arrives, they join one half, and you rebalance if one half gets too big.

## 3. How it works (internals)

### The array layout (no pointers needed)

For a node at index `i` (0-based):

```
left child  = 2*i + 1
right child = 2*i + 2
parent      = (i - 1) // 2
```

Because the tree is **complete** (filled level by level from the left), the array has no gaps, and the height is always **⌊log₂ n⌋**.

### Push: sift up (bubble up)

1. Append the new item at the **end** (the next free leaf).
2. While it's smaller than its parent (in a min-heap), **swap it with the parent**.

At most one swap per level → **O(log n)**.

```
push 0 into [1, 3, 2, 7, 4, 5]:
[1, 3, 2, 7, 4, 5, 0]     0 at index 6, parent index 2 (value 2) → swap
[1, 3, 0, 7, 4, 5, 2]     0 at index 2, parent index 0 (value 1) → swap
[0, 3, 1, 7, 4, 5, 2]     0 is the root ✅
```

### Pop: sift down

1. Save the root (the min).
2. Move the **last** element to the root, and shrink the array.
3. While it's bigger than its **smaller child**, swap with that child.

→ **O(log n)**.

### Heapify: building a heap in O(n), not O(n log n)

Run sift-down on every non-leaf node, **from the last parent back to the root**. Most nodes are near the bottom and sift down only a short distance, so the total work sums to **O(n)**. `heapq.heapify(lst)` does this in place.

### Heap sort

Heapify (O(n)), then pop n times (O(n log n)). In-place, O(n log n) guaranteed, **not stable**, and slower in practice than quicksort or Timsort because it jumps around memory.

### Python `heapq` essentials

| Call | What it does | Time |
|---|---|---|
| `heapq.heapify(lst)` | Turn a list into a min-heap, in place | O(n) |
| `heapq.heappush(h, x)` | Push | O(log n) |
| `heapq.heappop(h)` | Pop the smallest | O(log n) |
| `h[0]` | Peek at the smallest | O(1) |
| `heapq.heappushpop(h, x)` | Push x, then pop the smallest (faster than doing them separately) | O(log n) |
| `heapq.heapreplace(h, x)` | Pop the smallest, then push x | O(log n) |
| `heapq.nlargest(k, it, key=)` / `nsmallest` | Top k | O(n log k) |
| `heapq.merge(*sorted_iters)` | Lazy k-way merge | O(N log k) |

**A max-heap in Python:**
- The classic trick: push `-x` and negate when you pop.
- **Python 3.14+** also has `heapq.heappush_max`, `heappop_max`, `heapify_max`, `heappushpop_max` and `heapreplace_max`.

**Priorities with payloads:** push tuples `(priority, tiebreaker, item)`. The **tiebreaker** (a counter) stops Python from comparing the items themselves when priorities tie, which would fail for dicts or custom objects.

**Changing or deleting arbitrary items:** `heapq` has no decrease-key or delete. Use **lazy deletion**: mark entries as invalid, push the updated entry, and skip invalid entries when they surface at the top.

## 4. Operations & Complexity

| Operation | Binary heap | Sorted array | Unsorted array | Balanced BST |
|---|---|---|---|---|
| Peek min | **O(1)** | O(1) | O(n) | O(log n) |
| Push | **O(log n)** | O(n) | O(1) | O(log n) |
| Pop min | **O(log n)** | O(1)* / O(n) | O(n) | O(log n) |
| Build from n items | **O(n)** | O(n log n) | O(1) | O(n log n) |
| Search for an arbitrary item | O(n) | O(log n) | O(n) | O(log n) |
| Delete an arbitrary item | O(n) (O(log n) with an index map) | O(n) | O(n) | O(log n) |

\* Popping from the end of a descending sorted array is O(1). Keeping it sorted is what costs O(n).

| Common heap algorithm | Time | Space |
|---|---|---|
| Top k of n items (min-heap of size k) | O(n log k) | O(k) |
| k-way merge of N total items | O(N log k) | O(k) |
| Running median (two heaps) | O(log n) per insert, O(1) median | O(n) |
| Heap sort | O(n log n) | O(1) |
| Dijkstra's shortest paths (topic 31) | O((V + E) log V) | O(V) |

## 5. When to use / When not to

**Strong signals for a heap:**
- "**k-th largest / smallest**", "**top k**", "**k closest**", "**k most frequent**".
- You **repeatedly** need the current **min or max** while items keep arriving or leaving.
- **Merging** k sorted lists, files or streams.
- **Scheduling:** always process the earliest deadline, the shortest job, the next event in time, or a free meeting room.
- A **running median** or "balance two halves" problem.
- **Greedy** algorithms that repeatedly take the best available option (Huffman coding, IPO, Dijkstra, Prim).

**Use something else when:**
- You need **sorted iteration** of everything → sort once, or use a balanced BST.
- You need to **search for or delete arbitrary items** often → a balanced BST, or a heap with an index map.
- You need **both** the min and the max with deletions → two heaps with lazy deletion, or a sorted container.
- k ≈ n and you need everything sorted anyway → just sort.
- A one-off k-th element in a static array → **quickselect** (topic 16) is O(n) on average.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Top-k with a min-heap of size k** | Push each item; if size > k, pop the smallest. What remains are the k largest | Kth Largest in a Stream, Top K Frequent, K Closest Points |
| **Repeatedly take the best** | Pop the max or min, process it, maybe push the result back | Last Stone Weight, Take Gifts From the Richest Pile |
| **k-way merge** | Heap of `(value, list_id, index)`. Pop, then push the next item from the same list | Merge k Sorted Lists, Kth Smallest in a Sorted Matrix |
| **Two heaps (median)** | Max-heap for the low half, min-heap for the high half, sizes differ by ≤ 1 | Find Median from Data Stream, Sliding Window Median |
| **Scheduling by time** | Sort the events, use a heap of end times or available resources | Single-Threaded CPU, Meeting Rooms (rooms = heap of end times) |
| **Greedy with regret** | Use a cheap resource now; if a better use appears later, swap via the heap | Furthest Building You Can Reach, IPO |
| **Frequency + heap** | Count, then heap by count | Top K Frequent, Reorganize String, Task Scheduler |
| **Lazy deletion** | Keep a "to delete" counter and clean up when the top is stale | Sliding Window Median |
| **Heap of iterators** | A newsfeed: the latest posts from many users | Design Twitter |

## 7. Code template (Python)

```python
import heapq
from collections import Counter
from itertools import count


# ---------- A min-heap from scratch ----------
class MinHeap:
    def __init__(self, items=None):
        self.a = list(items or [])
        for i in range(len(self.a) // 2 - 1, -1, -1):   # heapify: O(n)
            self._sift_down(i)

    def push(self, x):
        self.a.append(x)
        self._sift_up(len(self.a) - 1)

    def pop(self):
        a = self.a
        a[0], a[-1] = a[-1], a[0]                       # move the min to the end
        smallest = a.pop()
        if a:
            self._sift_down(0)
        return smallest

    def peek(self):
        return self.a[0]

    def __len__(self):
        return len(self.a)

    def _sift_up(self, i):
        a = self.a
        while i > 0:
            parent = (i - 1) // 2
            if a[i] >= a[parent]:
                break
            a[i], a[parent] = a[parent], a[i]
            i = parent

    def _sift_down(self, i):
        a, n = self.a, len(self.a)
        while True:
            smallest, l, r = i, 2 * i + 1, 2 * i + 2
            if l < n and a[l] < a[smallest]:
                smallest = l
            if r < n and a[r] < a[smallest]:
                smallest = r
            if smallest == i:
                return
            a[i], a[smallest] = a[smallest], a[i]
            i = smallest


def heap_sort(nums):
    h = MinHeap(nums)
    return [h.pop() for _ in range(len(h))]


# ---------- Top-k with a min-heap of size k ----------
class KthLargest:
    def __init__(self, k, nums):
        self.k, self.h = k, []
        for x in nums:
            self.add(x)

    def add(self, x):
        if len(self.h) < self.k:
            heapq.heappush(self.h, x)
        elif x > self.h[0]:
            heapq.heapreplace(self.h, x)          # pop the smallest, push x
        return self.h[0]                          # the k-th largest so far


def top_k_frequent(nums, k):
    return [x for x, _ in heapq.nlargest(k, Counter(nums).items(), key=lambda p: p[1])]


# ---------- Max-heap via negation: repeatedly take the best ----------
def last_stone_weight(stones):
    h = [-s for s in stones]
    heapq.heapify(h)
    while len(h) > 1:
        a, b = -heapq.heappop(h), -heapq.heappop(h)
        if a != b:
            heapq.heappush(h, -(a - b))
    return -h[0] if h else 0


# ---------- k-way merge ----------
def merge_k_sorted(lists):
    h = [(lst[0], i, 0) for i, lst in enumerate(lists) if lst]
    heapq.heapify(h)
    out = []
    while h:
        val, i, j = heapq.heappop(h)
        out.append(val)
        if j + 1 < len(lists[i]):
            heapq.heappush(h, (lists[i][j + 1], i, j + 1))
    return out


# ---------- Two heaps: running median ----------
class MedianFinder:
    def __init__(self):
        self.low = []    # max-heap (stored negated): the smaller half
        self.high = []   # min-heap: the larger half

    def add(self, x):
        heapq.heappush(self.low, -x)
        heapq.heappush(self.high, -heapq.heappop(self.low))   # move the largest of low up
        if len(self.high) > len(self.low):                    # keep len(low) >= len(high)
            heapq.heappush(self.low, -heapq.heappop(self.high))

    def median(self):
        if len(self.low) > len(self.high):
            return -self.low[0]
        return (-self.low[0] + self.high[0]) / 2


# ---------- Scheduling: minimum meeting rooms ----------
def min_meeting_rooms(intervals):
    ends = []                                     # min-heap of end times of rooms in use
    for start, end in sorted(intervals):
        if ends and ends[0] <= start:
            heapq.heapreplace(ends, end)          # reuse the room that frees up earliest
        else:
            heapq.heappush(ends, end)             # need a new room
    return len(ends)


# ---------- Tuples with a tiebreaker: a task queue with uncomparable payloads ----------
class TaskQueue:
    def __init__(self):
        self.h, self.counter = [], count()

    def push(self, priority, task):
        heapq.heappush(self.h, (priority, next(self.counter), task))

    def pop(self):
        return heapq.heappop(self.h)[2]


if __name__ == "__main__":
    import random
    for _ in range(200):
        data = [random.randint(-50, 50) for _ in range(random.randint(0, 40))]
        assert heap_sort(data) == sorted(data)

    h = MinHeap([5, 3, 8, 1])
    h.push(0)
    assert h.peek() == 0 and h.pop() == 0 and h.pop() == 1 and len(h) == 3

    kth = KthLargest(3, [4, 5, 8, 2])
    assert [kth.add(v) for v in (3, 5, 10, 9, 4)] == [4, 5, 5, 8, 8]
    assert sorted(top_k_frequent([1, 1, 1, 2, 2, 3], 2)) == [1, 2]
    assert last_stone_weight([2, 7, 4, 1, 8, 1]) == 1
    assert merge_k_sorted([[1, 4, 5], [1, 3, 4], [2, 6], []]) == [1, 1, 2, 3, 4, 4, 5, 6]

    mf = MedianFinder()
    medians = []
    for v in [5, 15, 1, 3]:
        mf.add(v)
        medians.append(mf.median())
    assert medians == [5, 10.0, 5, 4.0]

    assert min_meeting_rooms([(0, 30), (5, 10), (15, 20)]) == 2
    assert min_meeting_rooms([(7, 10), (2, 4)]) == 1

    tq = TaskQueue()
    tq.push(2, {"name": "email"}); tq.push(1, {"name": "deploy"}); tq.push(1, {"name": "review"})
    assert [tq.pop()["name"] for _ in range(3)] == ["deploy", "review", "email"]  # ties keep FIFO order

    if hasattr(heapq, "heappush_max"):            # Python 3.14+
        mh = []
        for v in (3, 9, 4):
            heapq.heappush_max(mh, v)
        assert heapq.heappop_max(mh) == 9
    print("all heap examples passed")
```

## 8. Pitfalls & edge cases

- **`heapq` is a min-heap only.** For a max-heap, negate (`-x`) or use the `_max` functions on Python 3.14+. Don't forget to negate back.
- **Comparing payloads on ties.** `(priority, dict)` crashes with `TypeError` when priorities tie. Add a counter: `(priority, next(counter), item)`.
- **`h[0]` is the min, but `h[1]` is NOT the second smallest.** The second smallest is `h[1]` or `h[2]`. Only the root is guaranteed.
- **Iterating over a heap isn't sorted order.** `for x in h` gives the array order. Pop repeatedly, or sort, if you need order.
- **Top-k direction:** for the k **largest**, keep a **min**-heap of size k (the root is the smallest of the top k). For the k smallest, keep a max-heap of size k.
- **Peeking or popping an empty heap** raises `IndexError`. Check `if h` first.
- **Modifying an element in place** breaks the heap property. Re-push it (with lazy deletion) or call `heapify` again.
- **`heapreplace` vs `heappushpop`:** `heapreplace` pops **first**, then pushes (it always returns the old min). `heappushpop` pushes first (it can return x itself if x is smaller than everything).
- **Two-heap balancing:** after each insert, check that the sizes differ by ≤ 1 **and** that `max(low) <= min(high)`.
- **Edge cases:** k = 0, k > n, duplicate values, negative numbers (careful with negation and `0`), empty input.

## 9. Quick revision (cheat sheet)

- A heap is a **complete binary tree in an array**: children at `2i+1` and `2i+2`, parent at `(i-1)//2`.
- **Min-heap:** parent ≤ children. The root is the min. Not sorted.
- Peek **O(1)**, push and pop **O(log n)** (sift up / sift down), **heapify O(n)**.
- Python `heapq`: `heapify`, `heappush`, `heappop`, `h[0]`, `heappushpop`, `heapreplace`, `nlargest`, `merge`.
- Max-heap: **negate** (or the `heappush_max` family on Python 3.14+). Ties: `(priority, counter, item)`.
- **Top k largest → min-heap of size k** → O(n log k).
- **k-way merge** → heap of `(value, list, index)`. **Median** → two heaps.
- Scheduling: a heap of end times. Greedy "take the best": pop, process, push back.
- No arbitrary delete → **lazy deletion**.
