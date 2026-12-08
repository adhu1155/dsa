# 42 · Segment Tree / Fenwick Tree

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟢 Low · **Prerequisites:** Binary Trees, Prefix Sums, Bit Manipulation
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

Both are data structures for **range queries on an array that keeps changing**.

The problem with plain prefix sums (topic 11): a range-sum query is O(1), but **updating one element** forces you to rebuild the prefix array in O(n). With many updates *and* many queries, that's too slow.

| Structure | Range query | Point update | Supports | Code size |
|---|---|---|---|---|
| Plain array | O(n) | O(1) | Anything | – |
| Prefix sums | O(1) | O(n) | Sum (invertible ops) | Tiny |
| **Fenwick tree (BIT)** | **O(log n)** | **O(log n)** | Sum / XOR (invertible), prefix min/max with restrictions | ~10 lines |
| **Segment tree** | **O(log n)** | **O(log n)** | **Any associative op**: sum, min, max, gcd, count… + range updates (lazy) | ~30–50 lines |

- **Fenwick tree (Binary Indexed Tree):** an array where index i stores the sum of a block of elements whose length is the **lowest set bit** of i. Tiny and fast.
- **Segment tree:** a binary tree where each node stores the answer (sum, min, …) for a segment of the array. The root covers everything, and the leaves are single elements.

## 2. Real-life example (daily things)

**A shop's sales register (Fenwick / segment tree).** The owner asks all day: "What were total sales from the 3rd to the 17th?" Meanwhile, returns keep changing old days' figures. Recomputing a running-total sheet after every return is slow. Instead, keep **weekly and monthly subtotals**: a change on the 5th updates the 5th, its week and its month (a few numbers, not all of them). A range question adds up a few subtotals.

**A company's org chart for reporting (segment tree).** Each manager knows the total headcount (or the top sales) of their whole team. The CEO's number covers the whole company. To answer "total for departments 3–7", you combine a few managers' numbers instead of counting every employee. When one employee joins, only the managers on the path from that person to the CEO update their totals: O(log n) people.

**A cricket tournament bracket (segment tree for max).** Each match winner moves up. The final's winner is the best overall, and each semi-final's winner is the best of its half. If one player's rating changes, only the matches on that player's path to the final are replayed. That's a segment tree storing **max**.

**Blocks of 1, 2, 4, 8 (Fenwick).** Like paying with ₹1, ₹2, ₹4, ₹8 notes, any prefix of the array is covered by at most log₂ n blocks, chosen from the binary digits of the index.

## 3. How it works (internals)

### Fenwick tree (1-indexed)

`lowbit(i) = i & (-i)`: the value of the lowest set bit (12 = 1100₂ → 4).

`tree[i]` stores the sum of the `lowbit(i)` elements **ending at i**: `a[i - lowbit(i) + 1 .. i]`.

```
i:        1    2    3    4    5    6    7    8
binary: 0001 0010 0011 0100 0101 0110 0111 1000
covers: [1]  [1,2] [3] [1..4] [5] [5,6] [7] [1..8]
```

- **Prefix sum(i):** add `tree[i]`, then `i -= lowbit(i)`, until i = 0. sum(7) = tree[7] + tree[6] + tree[4] = a[7] + a[5..6] + a[1..4].
- **Update(i, delta):** add delta to `tree[i]`, then `i += lowbit(i)`, until i > n. Update(3) touches 3 → 4 → 8.
- **Range sum(l, r)** = `sum(r) − sum(l − 1)`.

Each loop strips or adds one bit, so it's O(log n).

### Segment tree (recursive)

```
array:  [2, 1, 5, 3]
                 [0..3] sum=11
               /             \
        [0..1] sum=3      [2..3] sum=8
         /      \          /      \
      [0]=2   [1]=1     [2]=5    [3]=3
```

- **Build:** each node = combine(left child, right child). O(n).
- **Query(l, r):** at each node, if its segment is fully inside [l, r], return its value. If it's fully outside, return the identity (0 for sum, +∞ for min). Otherwise, recurse into both children and combine. At most ~4 nodes per level are visited → O(log n).
- **Update(i, v):** change the leaf, then recompute every ancestor. O(log n).

Storage: an array of size **4n** is always enough for the recursive version (node k has children 2k and 2k + 1).

**Iterative (bottom-up) segment tree:** leaves at positions `n..2n−1`, parent of i is `i // 2`. Shorter code and faster in Python. That's the version in the template.

### Lazy propagation (range updates)

To "add 5 to every element in [l, r]" in O(log n), mark nodes whose segment is fully covered with a **pending** update (the lazy tag) instead of updating every leaf. Push the tag down to the children only when you later need to go below that node.

### Fenwick vs segment tree: which one?

- Only **sums with point updates** (or range updates with point queries)? **Fenwick**: shortest code.
- **min / max / gcd**, or "find the first index where…", or **range updates + range queries**? **Segment tree**.

## 4. Operations & Complexity

| Operation | Fenwick | Segment tree |
|---|---|---|
| Build | O(n) or O(n log n) | O(n) |
| Point update | O(log n) | O(log n) |
| Prefix / range query | O(log n) | O(log n) |
| Range update (lazy) | Range-add + point query with a difference BIT | O(log n) with lazy tags |
| Space | n + 1 | 2n (iterative) to 4n (recursive) |
| Supported operations | Invertible (sum, XOR) | Any associative (sum, min, max, gcd, …) |

| Situation | Best choice |
|---|---|
| Static array, many range sums | Prefix sums (topic 11) |
| Static array, many range min/max | Sparse table (O(1) query) or segment tree |
| Updates + range sums | Fenwick |
| Updates + range min/max/gcd | Segment tree |
| Count smaller elements to the right / inversions | Fenwick over values (coordinate compression) |

## 5. When to use / When not to

✅ **Use them when:**
- The array has **many updates and many range queries interleaved** (10⁴–10⁵ of each).
- You need **range min / max / gcd** with updates: segment tree.
- Counting problems over **values**: "how many earlier elements are smaller than me?" (Fenwick indexed by value, after coordinate compression).
- **Range updates** like "add x to [l, r]" combined with queries.

❌ **Don't use them when:**
- The array **never changes**: prefix sums (sum) or a sparse table (min/max) are simpler.
- Only a few operations: a plain loop is fine.
- The problem can be solved with a sorted container, a heap, or merge sort (inversions can also be counted with merge sort, topic 15).
- In interviews unless needed: they're rarely required. Knowing *when* they apply is often enough.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Range sum + point update** | Fenwick or segment tree | 307 Range Sum Query – Mutable |
| **Count smaller after self** | Fenwick over compressed values, scan from the right | 315 |
| **Inversions / reverse pairs** | Fenwick over values (or merge sort) | 493 |
| **Range sum within value bounds** | Prefix sums + Fenwick over compressed sums | 327 Count of Range Sum |
| **Range max with updates** | Segment tree storing max | 2407 Longest Increasing Subsequence II |
| **Interval booking** | Segment tree on coordinates (dynamic / lazy) | 729, 731, 732 My Calendar |
| **2D sums with updates** | 2D Fenwick | 308 (premium) |
| **Static range sums** | Just prefix sums | 303 |

## 7. Code template (Python)

```python
# ---------- 1. Fenwick tree (Binary Indexed Tree), 1-indexed inside ----------
class Fenwick:
    def __init__(self, n):
        self.n = n
        self.tree = [0] * (n + 1)

    @classmethod
    def from_list(cls, arr):                 # O(n) build
        fw = cls(len(arr))
        for i, x in enumerate(arr, 1):
            fw.tree[i] += x
            j = i + (i & -i)
            if j <= fw.n:
                fw.tree[j] += fw.tree[i]
        return fw

    def add(self, i, delta):                 # a[i] += delta (i is 0-indexed)
        i += 1
        while i <= self.n:
            self.tree[i] += delta
            i += i & -i                      # move to the next block that covers i

    def prefix(self, i):                     # sum of a[0..i-1]
        s = 0
        while i > 0:
            s += self.tree[i]
            i -= i & -i                      # strip the lowest set bit
        return s

    def range_sum(self, l, r):               # sum of a[l..r], inclusive
        return self.prefix(r + 1) - self.prefix(l)


# ---------- 2. Iterative segment tree (any associative op) ----------
class SegmentTree:
    def __init__(self, arr, op=lambda a, b: a + b, identity=0):
        self.n = len(arr)
        self.op, self.identity = op, identity
        self.t = [identity] * self.n + list(arr)       # leaves at n..2n-1
        for i in range(self.n - 1, 0, -1):
            self.t[i] = op(self.t[2 * i], self.t[2 * i + 1])

    def update(self, i, value):              # a[i] = value
        i += self.n
        self.t[i] = value
        while i > 1:
            i //= 2
            self.t[i] = self.op(self.t[2 * i], self.t[2 * i + 1])

    def query(self, l, r):                   # op over a[l..r], inclusive
        res_left, res_right = self.identity, self.identity
        l += self.n
        r += self.n + 1
        while l < r:
            if l & 1:
                res_left = self.op(res_left, self.t[l]); l += 1
            if r & 1:
                r -= 1; res_right = self.op(self.t[r], res_right)
            l //= 2
            r //= 2
        return self.op(res_left, res_right)


# ---------- 3. Recursive segment tree with lazy range-add, range-sum ----------
class LazySegTree:
    def __init__(self, arr):
        self.n = len(arr)
        self.sum = [0] * (4 * self.n)
        self.lazy = [0] * (4 * self.n)
        self._build(arr, 1, 0, self.n - 1)

    def _build(self, arr, node, lo, hi):
        if lo == hi:
            self.sum[node] = arr[lo]
            return
        mid = (lo + hi) // 2
        self._build(arr, 2 * node, lo, mid)
        self._build(arr, 2 * node + 1, mid + 1, hi)
        self.sum[node] = self.sum[2 * node] + self.sum[2 * node + 1]

    def _push(self, node, lo, hi):           # hand the pending add to the children
        if self.lazy[node]:
            mid = (lo + hi) // 2
            for child, size in ((2 * node, mid - lo + 1), (2 * node + 1, hi - mid)):
                self.sum[child] += self.lazy[node] * size
                self.lazy[child] += self.lazy[node]
            self.lazy[node] = 0

    def add(self, l, r, val, node=1, lo=0, hi=None):
        hi = self.n - 1 if hi is None else hi
        if r < lo or hi < l:
            return
        if l <= lo and hi <= r:              # fully covered: tag it, stop here
            self.sum[node] += val * (hi - lo + 1)
            self.lazy[node] += val
            return
        self._push(node, lo, hi)
        mid = (lo + hi) // 2
        self.add(l, r, val, 2 * node, lo, mid)
        self.add(l, r, val, 2 * node + 1, mid + 1, hi)
        self.sum[node] = self.sum[2 * node] + self.sum[2 * node + 1]

    def query(self, l, r, node=1, lo=0, hi=None):
        hi = self.n - 1 if hi is None else hi
        if r < lo or hi < l:
            return 0
        if l <= lo and hi <= r:
            return self.sum[node]
        self._push(node, lo, hi)
        mid = (lo + hi) // 2
        return self.query(l, r, 2 * node, lo, mid) + self.query(l, r, 2 * node + 1, mid + 1, hi)


# ---------- 4. Count Smaller Numbers After Self (LC 315) ----------
def count_smaller(nums):
    ranks = {v: i for i, v in enumerate(sorted(set(nums)))}   # coordinate compression
    fw = Fenwick(len(ranks))
    res = []
    for x in reversed(nums):
        r = ranks[x]
        res.append(fw.prefix(r))             # how many already-seen values have rank < r
        fw.add(r, 1)
    return res[::-1]


if __name__ == "__main__":
    a = [2, 1, 5, 3, 4]
    fw = Fenwick.from_list(a)
    assert fw.range_sum(0, 4) == 15 and fw.range_sum(1, 3) == 9
    fw.add(2, 10)                             # a[2] = 15
    assert fw.range_sum(1, 3) == 19 and fw.prefix(1) == 2

    st = SegmentTree(a)
    assert st.query(0, 4) == 15 and st.query(2, 2) == 5
    st.update(2, 15)
    assert st.query(1, 3) == 19
    mn = SegmentTree(a, op=min, identity=float("inf"))
    assert mn.query(0, 4) == 1 and mn.query(2, 4) == 3
    mn.update(1, 9)
    assert mn.query(0, 2) == 2

    lz = LazySegTree([1, 2, 3, 4, 5])
    lz.add(1, 3, 10)                          # [1, 12, 13, 14, 5]
    assert lz.query(0, 4) == 45 and lz.query(2, 2) == 13 and lz.query(3, 4) == 19
    lz.add(0, 4, 1)
    assert lz.query(0, 0) == 2 and lz.query(0, 4) == 50

    assert count_smaller([5, 2, 6, 1]) == [2, 1, 1, 0]
    assert count_smaller([-1, -1]) == [0, 0]
    print("all segment / Fenwick tree examples passed")
```

## 8. Pitfalls & edge cases

- **Fenwick is 1-indexed internally.** Index 0 would loop forever (`0 & -0 == 0`). Shift user indices by +1, as in the template.
- **Fenwick `add` takes a delta, not a new value.** To set `a[i] = v`, keep the current array and add `v - a[i]`.
- **Fenwick only handles invertible operations** for range queries. Range **min/max** needs a segment tree (`range = prefix(r) - prefix(l-1)` doesn't work for min).
- **Segment tree array size.** The recursive version needs `4n`. `2n` overflows for some n.
- **Wrong identity.** Sum → 0, min → +∞, max → −∞, gcd → 0, product → 1. A wrong identity silently corrupts results.
- **Inclusive vs exclusive bounds.** Decide whether `query(l, r)` includes r and stick with it. Most bugs are off-by-one here.
- **Order matters for non-commutative ops** in the iterative tree: combine the left results on the left and the right results on the right (as the template does).
- **Lazy propagation: forgetting to push** before recursing into children gives stale values. Also, the sum of a node with a pending add must already include that add.
- **Coordinate compression.** Values like 10⁹ or negatives can't index an array directly. Map the sorted distinct values to 0..k−1 first.
- **Recursion in Python** is slow. For 10⁵ operations, prefer the iterative tree or Fenwick.

## 9. Quick revision (cheat sheet)

```
Need: many updates + many range queries → O(log n) each
Static → prefix sums (sum) / sparse table (min/max)

Fenwick (BIT), 1-indexed: lowbit = i & -i
  add(i, d):   while i <= n: t[i] += d; i += i & -i
  prefix(i):   while i > 0:  s += t[i]; i -= i & -i
  range(l, r) = prefix(r) - prefix(l-1)        sums/XOR only
Segment tree: node = op(left, right); leaves = elements
  iterative: leaves at n..2n-1, parent i//2; query with l, r moving up
  recursive: size 4n; fully inside → return, outside → identity
  lazy: tag fully covered nodes, push down before going deeper
Identity: sum 0 · min +∞ · max -∞ · gcd 0
Count smaller/inversions: compress values → Fenwick over ranks
```
