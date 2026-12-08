# 43 · B-Trees / B+ Trees — Practice Problems

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

B-trees are a **system-design** topic: LeetCode has no problems that ask you to build one. Practise with hand traces, design questions, and a few LeetCode problems built on the same idea (sorted keys + binary search, ordered lookups).

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | E1 · Insert with splits | Easy | B-tree insertion trace | [↓](#e1--insert-with-splits) | ⬜ | | |
| 2 | E2 · How tall is the index? | Easy | Height maths | [↓](#e2--how-tall-is-the-index) | ⬜ | | |
| 3 | E3 · Will the index be used? | Medium | B+ tree index reasoning | [↓](#e3--will-the-index-be-used) | ⬜ | | Common interview question |
| 4 | E4 · Code a mini B-tree | Medium | Implement search + insert | [↓](#e4--code-a-mini-b-tree) | ⬜ | | Without looking at the notes |
| 5 | 981 · Time Based Key-Value Store | Medium | Sorted values + binary search | [LeetCode](https://leetcode.com/problems/time-based-key-value-store/) | ⬜ | | Ordered lookups, like an index |
| 6 | 1146 · Snapshot Array | Medium | Per-key sorted versions + bisect | [LeetCode](https://leetcode.com/problems/snapshot-array/) | ⬜ | | |
| 7 | 729 · My Calendar I | Medium | Ordered set: neighbours of a key | [LeetCode](https://leetcode.com/problems/my-calendar-i/) | ⬜ | | Also in topic 42 |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### E1 · Insert with splits

B-tree with minimum degree **t = 2** (max 3 keys per node). Start empty and insert in this order:
`5, 15, 25, 35, 45, 55, 65, 75, 85`

1. Draw the tree after each split.
2. What's the final height? How many nodes are there?
3. What's different if the same keys are inserted into a **B+ tree** leaf level?

<details><summary>Answer</summary>

Using the "split full nodes on the way down" method from the notes:

1. - 5, 15, 25 → `[5 | 15 | 25]` (root full)
   - 35: split the root (15 up) → `[15]` with leaves `[5]` and `[25 | 35]`
   - 45 → leaves `[5]`, `[25 | 35 | 45]`
   - 55: that leaf is full → split it (35 up) → root `[15 | 35]`, leaves `[5]`, `[25]`, `[45 | 55]`
   - 65 → `[45 | 55 | 65]`
   - 75: split that leaf (55 up) → root `[15 | 35 | 55]` (now full), leaves `[5]`, `[25]`, `[45]`, `[65 | 75]`
   - 85: the root is full → split it first (35 up, new root). Then 85 goes into `[65 | 75]`:
   ```
                 [35]
               /      \
          [15]          [55]
         /    \        /    \
      [5]    [25]   [45]   [65 | 75 | 85]
   ```
2. Height **3** (levels). **7 nodes**. Note how increasing keys always split the right edge, leaving half-empty nodes behind. That's why databases treat sequential inserts specially.
3. In a B+ tree, all 9 keys stay in the **leaves** (linked left to right). When a leaf splits, a **copy** of the separator key goes up into the internal node, and the key itself also remains in the leaf.
</details>

### E2 · How tall is the index?

A table has **2 billion** rows. Each index page is 16 KB, and each entry (key + pointer) takes about 16 bytes, so a node holds about 1000 entries.

1. Roughly how many levels does the B+ tree need?
2. If the top two levels are cached in RAM, how many disk reads does a lookup cost?
3. How many levels would a balanced **binary** tree need?

<details><summary>Answer</summary>

1. Each level multiplies the reach by ~1000: 1000¹ = 10³, 1000² = 10⁶, 1000³ = 10⁹, 1000⁴ = 10¹². 2 × 10⁹ needs **4 levels** (3 is just short of it, since 10⁹ < 2 × 10⁹).
2. 4 levels − 2 cached = about **2 disk reads**.
3. log₂(2 × 10⁹) ≈ **31 levels**, so up to 31 reads if nothing is cached.
</details>

### E3 · Will the index be used?

Table `users(id PK, email, city, age, created_at)` with a B+ tree index on `email` and a composite index on `(city, age)`.

For each query, can an index find the rows efficiently? Which one?

1. `WHERE email = 'a@b.com'`
2. `WHERE email LIKE 'adw%'`
3. `WHERE email LIKE '%@gmail.com'`
4. `WHERE city = 'Kochi' AND age > 25`
5. `WHERE age = 30`
6. `WHERE LOWER(email) = 'a@b.com'`
7. `WHERE city = 'Kochi' ORDER BY age LIMIT 10`

<details><summary>Answer</summary>

1. ✅ `email` index, exact lookup.
2. ✅ `email` index: a fixed prefix means a **range scan** from 'adw' up to 'adx'.
3. ❌ A leading wildcard has no starting point in sorted order, so it's a full scan.
4. ✅ `(city, age)`: jump to city = 'Kochi', then range-scan age > 25 inside it.
5. ❌ `age` isn't the **leftmost** column of the composite index (leftmost-prefix rule).
6. ❌ (usually) A function on the column hides the sorted order. Fixes: an expression index on `LOWER(email)`, or store emails normalised.
7. ✅ `(city, age)`: within city = 'Kochi', entries are already sorted by age. Read the first 10 leaf entries; no sort needed.
</details>

### E4 · Code a mini B-tree

Without looking at the notes, implement a `BTree(t)` with `search(key)` and `insert(key)` (no delete). Test it:
- Insert 1..1000 in random order, and check that an in-order traversal returns 1..1000.
- Check that all leaves are at the same depth.
- Check that every non-root node has between t − 1 and 2t − 1 keys.

<details><summary>Checklist</summary>

- Root full → make a new root, split the old one as its child 0.
- `split_child(parent, i)`: middle = `keys[t-1]` goes up, the right node gets `keys[t:]` (and `children[t:]` if internal), and the left keeps `keys[:t-1]` (and `children[:t]`).
- Descending: if the target child is full, split it first, then pick the side by comparing with the promoted key.
- Leaves: `bisect.insort(node.keys, key)`.
- Compare your code with `BTree` in the notes' section 7 afterwards.
</details>

---

## Hints (open only when stuck)

<details><summary>5 · Time Based Key-Value Store</summary>

Timestamps for each key arrive in increasing order, so each key's list is already sorted. `get(key, t)`: `bisect_right(times, t) - 1` gives the latest timestamp ≤ t.
</details>

<details><summary>6 · Snapshot Array</summary>

For each index, store a list of `(snap_id, value)` only when it changes. `get(index, snap_id)`: binary-search for the last entry with id ≤ snap_id. That's the same "sorted keys + search" idea as an index.
</details>

<details><summary>7 · My Calendar I</summary>

Keep the start times sorted. For a new [s, e), find where s would go with bisect. Check that the previous booking ends ≤ s and the next one starts ≥ e. An ordered structure gives "neighbours of a key" quickly, just like a B-tree.
</details>
