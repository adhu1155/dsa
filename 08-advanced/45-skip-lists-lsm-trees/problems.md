# 45 · Skip Lists / LSM Trees — Practice Problems

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟢 Low
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | L1 · Walk the express lanes | Easy | Skip list search/insert trace | [↓](#l1--walk-the-express-lanes) | ⬜ | | |
| 2 | L2 · Follow a key through an LSM tree | Easy | Write path, read path, compaction | [↓](#l2--follow-a-key-through-an-lsm-tree) | ⬜ | | |
| 3 | 88 · Merge Sorted Array | Easy | Merge two sorted runs | [LeetCode](https://leetcode.com/problems/merge-sorted-array/) | ⬜ | | The core of compaction |
| 4 | 981 · Time Based Key-Value Store | Medium | Versioned values, newest ≤ t wins | [LeetCode](https://leetcode.com/problems/time-based-key-value-store/) | ⬜ | | Same "newest version" rule as LSM reads |
| 5 | 23 · Merge k Sorted Lists | Hard | K-way merge with a heap | [LeetCode](https://leetcode.com/problems/merge-k-sorted-lists/) | ⬜ | | Compaction of k SSTables |
| 6 | 1206 · Design Skiplist | Hard | Skip list | [LeetCode](https://leetcode.com/problems/design-skiplist/) | ⬜ | | ⭐ Implement it from scratch |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### L1 · Walk the express lanes

Skip list (each line shows which keys appear on that level):
```
L2:  3 ─────────────── 21
L1:  3 ──── 9 ──────── 21 ──── 30
L0:  3 ─ 6 ─ 9 ─ 12 ─ 21 ─ 25 ─ 30
```

1. List every node visited when searching for **25**, and for **10** (not present).
2. Insert **15** with random level 1. Which `update[i]` nodes are recorded, and which pointers change?
3. With p = ½ and 1 million keys, about how many levels will there be, and about how many nodes on level 3?

<details><summary>Answer</summary>

1. **Search 25:** L2: head → 3 → 21 (next is NIL, so drop down). L1: 21 → 30 > 25, so drop down. L0: 21 → 25 ✓. Visited: 3, 21, then 25.
   **Search 10:** L2: head → 3, and 21 > 10, so drop down. L1: 3 → 9, and 21 > 10, so drop down. L0: 9 → 12 > 10, so stop. Next is 12 ≠ 10 → **not found**. Visited: 3, 9, 12 (compared).
2. The search for 15 records `update[2] = 3`, `update[1] = 9`, `update[0] = 12`. With level 1, it's spliced in on L0 and L1: `15.forward[0] = 21` and `12.forward[0] = 15`; `15.forward[1] = 21` and `9.forward[1] = 15`. L2 is unchanged.
3. About log₂(10⁶) ≈ **20 levels**. Level 3 holds about n / 2³ = **125 000** nodes.
</details>

### L2 · Follow a key through an LSM tree

Memtable limit: 3 keys. Operations in order:
`put(a,1) put(b,2) put(c,3) put(a,10) put(d,4) delete(b) put(e,5) get(a) get(b) get(c)`

1. When does each flush happen, and what does each SSTable contain?
2. What do the three `get` calls return, and which structure answers each?
3. After a full compaction (with everything flushed), what's left?

<details><summary>Answer</summary>

1. After `put(c,3)` the memtable has 3 keys → **flush SST1 = [(a,1), (b,2), (c,3)]**. Then `put(a,10)`, `put(d,4)`, `delete(b)` (tombstone) fill it again → **flush SST2 = [(a,10), (b,☠), (d,4)]**. Then `put(e,5)` sits in the memtable.
2. `get(a)`: not in the memtable → SST2 (newest) has a = **10** (SST1's a = 1 is stale and never checked). `get(b)`: SST2 has a **tombstone** → **not found** (SST1's b = 2 is hidden). `get(c)`: not in the memtable or SST2 → SST1 → **3**.
3. Flush e, then merge newest-wins and drop tombstones: **[(a,10), (c,3), (d,4), (e,5)]**.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · Merge Sorted Array</summary>

Fill from the **back**: compare the largest remaining elements of both arrays, and write the bigger one at the end of nums1. Then no elements need shifting.
</details>

<details><summary>4 · Time Based Key-Value Store</summary>

`dict: key → list of (timestamp, value)`. Timestamps arrive in increasing order, so each list is sorted. `get`: `bisect_right` on the timestamps, minus 1.
</details>

<details><summary>5 · Merge k Sorted Lists</summary>

Push the head of each list into a min-heap as `(val, index, node)`. The index breaks ties so nodes are never compared. Pop the smallest, append it, and push its next node. O(N log k).
</details>

<details><summary>6 · Design Skiplist</summary>

A head node with MAX_LEVEL forward pointers. `search`: go right while `next.val < target`, then down. `add`: record `update[i]`, pick a random level with coin flips, splice it in. `erase`: unlink from every level where `update[i].forward[i]` is the target. Duplicates are allowed.
</details>
