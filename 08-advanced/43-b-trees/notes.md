# 43 · B-Trees / B+ Trees

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium · **Prerequisites:** Binary Search Trees, Balanced Trees
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **B-tree** is a **self-balancing search tree where each node holds many keys** (often hundreds) and has many children. It's designed for **disks and SSDs**, where reading one block costs the same whether you use 1 byte or 4 KB of it. Packing many keys into one node (= one disk page) makes the tree **very short**, so a lookup needs only a few disk reads.

```
B-tree of order 4 (up to 3 keys per node):

                    [ 20 | 40 ]
                  /      |      \
        [ 5 | 10 ]   [ 25 | 30 ]   [ 50 | 60 | 70 ]
```

Rules (minimum degree **t**, so each node has between t − 1 and 2t − 1 keys):
- Keys inside a node are **sorted**. A node with k keys has k + 1 children.
- Every non-root node has **at least t − 1** keys (at least half full), and at most 2t − 1.
- **All leaves are at the same depth**: perfectly balanced, always.
- It grows **upwards**: when a node overflows, it **splits** and pushes its middle key up to the parent. When the root splits, the tree gets taller.

A **B+ tree** is the variant used by almost every database index (MySQL InnoDB, PostgreSQL, SQLite) and many file systems:
- **All data lives in the leaves.** Internal nodes hold only keys, as signposts.
- **Leaves are linked** in a list, so a **range scan** ("all orders from March to May") finds the first leaf, then walks sideways.

## 2. Real-life example (daily things)

**A dictionary's guide words + thumb index.** A printed dictionary has thumb tabs (A, B, C…), then guide words at the top of each page ("cabbage – cactus"). You jump to the right tab (root), the right page (internal node), then scan a page with many words (leaf). With 3 lookups you find any of 100 000 words. A binary search tree would need ~17 hops, each potentially a separate disk read.

**A library's catalogue cabinet.** One big cabinet has drawers labelled "A–C", "D–F"… Inside each drawer are cards in order. Each drawer holds **many** cards (a wide node), so you only open 2–3 things to find any book. When a drawer gets too full, the librarian splits it into two drawers and adds a new label to the cabinet: a B-tree split.

**Apartment building mailboxes by floor (B+ tree).** The lobby board says "Floors 1–5: flats 101–520, Floors 6–10: 601–1020" (internal signposts). The actual mail sits only in the mailboxes on each floor (leaves). If the postman must deliver to flats 305–712, they find 305's box and walk along the boxes in order (the linked leaves) instead of going back to the lobby each time.

**Why not a binary tree?** Think of every node visit as a **trip to a storeroom**. A binary tree of 1 billion keys is ~30 levels deep: 30 trips. A B-tree with 500 keys per node is only ~4 levels: 4 trips. Each trip brings back a whole shelf (one disk page) at the same cost as one item.

## 3. How it works (internals)

### Search

At each node, binary-search (or scan) its sorted keys. Either you find the key, or you learn which child range it falls into, and descend. Cost: O(height) node reads, plus O(log t) work inside each node.

### Insert (always into a leaf, split when full)

1. Walk down to the correct leaf.
2. Insert the key in sorted position.
3. If the leaf now has too many keys, **split** it: the middle key moves **up** into the parent, and the left and right halves become two nodes.
4. If the parent overflows, split it too. If the root splits, make a new root, and the tree height grows by 1.

The common "proactive" implementation (CLRS) splits any **full** node on the way down, so there's always room for a key coming up.

**Trace** (t = 2, so max 3 keys per node). Insert 10, 20, 30, 40, 50, 60, 70:
```
insert 10, 20, 30 :  [10 | 20 | 30]                         (root full)
insert 40         :  split root → middle 20 goes up
                         [20]
                       /      \
                    [10]    [30 | 40]
insert 50         :     [20]
                       /     \
                   [10]   [30 | 40 | 50]                    (leaf full)
insert 60         :  split [30|40|50] → 40 up
                       [20 | 40]
                      /    |     \
                  [10]   [30]  [50 | 60]
insert 70         :    [20 | 40]
                      /    |     \
                  [10]   [30]  [50 | 60 | 70]
```
Notice: all leaves stay at the same depth, and the tree only gets taller when the root splits.

### Delete (outline)

Remove from a leaf. If the node drops below t − 1 keys, **borrow** a key from a sibling (through the parent), or **merge** with a sibling. For a key in an internal node, replace it with its predecessor or successor from a leaf, then delete that one. Merging can shrink the root, which reduces the height. (Rarely asked to code in interviews; know the idea.)

### Height

With minimum degree t and n keys: **height ≤ log_t((n + 1) / 2)**. For t = 500 and n = 10⁹ that's about 3. The root (and often the next level) are cached in memory, so a lookup usually costs **1–2 disk reads**.

### B-tree vs B+ tree

| | B-tree | B+ tree |
|---|---|---|
| Where data/values live | In every node | **Only in leaves** |
| Internal nodes | Keys + values | Keys only → more keys fit → shorter tree |
| Leaves linked? | No | **Yes**: a sorted linked list |
| Range scans | In-order traversal (jumps up and down) | Find the start leaf, walk right |
| Duplicate keys in internal nodes | No | Yes, as copies used for routing |
| Used in | Some file systems and older databases | **Most database indexes**, file-system directory indexes (e.g. NTFS, XFS) |

### Clustered vs secondary indexes (databases)

- **Clustered index** (InnoDB primary key): the B+ tree's leaves hold the **full rows**, in key order.
- **Secondary index:** leaves hold the indexed column plus the primary key. A lookup finds the PK there, then does a second search in the clustered index.
- This is why **range queries on an indexed column are fast**, and why `WHERE name LIKE '%son'` can't use the index (no fixed prefix to search for).

## 4. Operations & Complexity

n = number of keys, t = minimum degree (node size ≈ 2t keys), B = keys per disk page.

| Operation | Disk reads (I/O) | CPU time |
|---|---|---|
| Search | O(log_t n) | O(t · log_t n), or O(log n) with binary search inside nodes |
| Insert | O(log_t n) | O(t · log_t n) |
| Delete | O(log_t n) | O(t · log_t n) |
| Range scan of k results (B+ tree) | O(log_t n + k / B) | O(log n + k) |
| Space | O(n), nodes at least half full | |

| Structure | Height for 10⁹ keys | Good for |
|---|---|---|
| Balanced BST (AVL / red-black) | ~30 | In-memory ordered maps |
| B-tree / B+ tree (t ≈ 500) | **~3–4** | **On-disk** indexes |
| Hash index | 1 lookup (no order) | Exact-match only, no ranges |
| LSM tree (topic 45) | Several levels | Write-heavy workloads |

## 5. When to use / When not to

✅ **B-trees / B+ trees are the right tool when:**
- Data lives on **disk/SSD** and you want few block reads per lookup: database indexes, file systems, key-value stores.
- You need **ordered** operations: range queries, `ORDER BY`, `MIN`/`MAX`, prefix searches (`LIKE 'abc%'`).
- Reads and writes are both common, and you need predictable O(log n) worst-case performance.

❌ **Pick something else when:**
- All the data fits in RAM and you just need an ordered map: a red-black tree, a skip list, or `sortedcontainers` is simpler.
- You only need **exact-match** lookups: a hash index is O(1).
- The workload is **extremely write-heavy** (logs, time series, metrics): LSM trees (topic 45) turn random writes into sequential ones.
- In coding interviews: you'll rarely implement one. You're expected to **explain** why databases use B+ trees, what an index is, and its trade-offs.

## 6. Common patterns

| Interview / design question | Key idea |
|---|---|
| "Why do databases use B+ trees, not BSTs?" | Wide nodes = one disk page, height ~3–4, linked leaves for ranges |
| "Why not a hash index everywhere?" | Hashes can't do ranges, ordering or prefix matching |
| "Why is my query slow even with an index?" | Leading wildcard, a function on the column, low selectivity, or not the leftmost column of a composite index |
| "Composite index (a, b) — which queries use it?" | `a = ?`, `a = ? AND b = ?`, `a = ? ORDER BY b`; **not** `b = ?` alone (the leftmost-prefix rule) |
| "Cost of adding many indexes?" | Every insert/update must update every B+ tree: slower writes, more storage |
| "Auto-increment vs random UUID primary key?" | Increasing keys append to the rightmost leaf. Random keys cause splits all over the tree and poor cache use |
| Coding analogue | Sorted arrays + binary search over "pages"; design problems such as a sorted key-value store |

## 7. Code template (Python)

```python
from bisect import bisect_left, insort


class BTreeNode:
    def __init__(self, leaf=True):
        self.keys = []
        self.children = []
        self.leaf = leaf


class BTree:
    """B-tree with minimum degree t: every node holds t-1 .. 2t-1 keys (root may hold fewer)."""

    def __init__(self, t=2):
        self.t = t
        self.root = BTreeNode()

    # ---------- search ----------
    def search(self, key, node=None):
        node = node or self.root
        i = bisect_left(node.keys, key)              # binary search inside the node
        if i < len(node.keys) and node.keys[i] == key:
            return True
        if node.leaf:
            return False
        return self.search(key, node.children[i])    # descend into the right gap

    # ---------- insert (CLRS: split full nodes on the way down) ----------
    def insert(self, key):
        root = self.root
        if len(root.keys) == 2 * self.t - 1:         # full root → tree grows taller
            new_root = BTreeNode(leaf=False)
            new_root.children.append(root)
            self._split_child(new_root, 0)
            self.root = new_root
        self._insert_non_full(self.root, key)

    def _split_child(self, parent, i):
        t = self.t
        full = parent.children[i]
        right = BTreeNode(leaf=full.leaf)
        middle = full.keys[t - 1]
        right.keys = full.keys[t:]                   # upper half → new right node
        full.keys = full.keys[:t - 1]                # lower half stays
        if not full.leaf:
            right.children = full.children[t:]
            full.children = full.children[:t]
        parent.keys.insert(i, middle)                # middle key moves UP
        parent.children.insert(i + 1, right)

    def _insert_non_full(self, node, key):
        if node.leaf:
            insort(node.keys, key)
            return
        i = bisect_left(node.keys, key)
        if len(node.children[i].keys) == 2 * self.t - 1:
            self._split_child(node, i)
            if key > node.keys[i]:
                i += 1
        self._insert_non_full(node.children[i], key)

    # ---------- helpers ----------
    def inorder(self, node=None):
        node = node or self.root
        if node.leaf:
            return list(node.keys)
        out = []
        for i, k in enumerate(node.keys):
            out += self.inorder(node.children[i])
            out.append(k)
        return out + self.inorder(node.children[-1])

    def height(self):
        h, node = 1, self.root
        while not node.leaf:
            node, h = node.children[0], h + 1
        return h

    def levels(self):
        out, level = [], [self.root]
        while level:
            out.append([n.keys for n in level])
            level = [c for n in level for c in n.children]
        return out


# ---------- B+ tree idea: range scan over linked leaves ----------
def range_scan(leaves, lo, hi):
    """leaves: list of sorted key lists, in order (simulates the linked leaf level)."""
    firsts = [leaf[0] for leaf in leaves]
    i = max(0, bisect_left(firsts, lo) - 1)          # find the starting leaf ("descend")
    out = []
    for leaf in leaves[i:]:                          # then walk sideways
        for k in leaf:
            if k > hi:
                return out
            if k >= lo:
                out.append(k)
    return out


if __name__ == "__main__":
    bt = BTree(t=2)
    for k in [10, 20, 30, 40, 50, 60, 70]:
        bt.insert(k)
    assert bt.levels() == [[[20, 40]], [[10], [30], [50, 60, 70]]]   # matches the trace
    assert bt.search(60) and not bt.search(65)

    import random
    random.seed(7)
    big = BTree(t=3)
    keys = random.sample(range(10_000), 2_000)
    for k in keys:
        big.insert(k)
    assert big.inorder() == sorted(keys)             # still a valid search tree
    assert all(big.search(k) for k in keys[:100]) and not big.search(10_001)
    assert big.height() <= 6                          # log_3(1000) ≈ 6.3 → very short

    leaves = [[1, 3, 5], [7, 9, 11], [13, 15, 17], [19, 21]]
    assert range_scan(leaves, 6, 16) == [7, 9, 11, 13, 15]
    assert range_scan(leaves, 0, 2) == [1]
    print("all B-tree examples passed")
```

## 8. Pitfalls & edge cases

- **Confusing "order" definitions.** Some books define a B-tree by its **order m** (max children), others by the **minimum degree t** (max keys 2t − 1). An "order-5 B-tree" holds up to 4 keys per node. Always state which definition you're using.
- **Splitting the wrong key up.** On a split, the **middle** key moves to the parent and the halves stay. In a B+ tree, the leaf's middle key is **copied** up (it stays in the leaf), while in an internal node split it **moves** up.
- **Forgetting to split the root.** It's the only way the tree grows taller. Every other split only widens a level.
- **Children bookkeeping.** A node with k keys must have exactly k + 1 children (unless it's a leaf). Off-by-one errors in `children[t:]` vs `children[:t]` break the tree.
- **Thinking B-trees are binary.** They're **multi-way**: the B doesn't stand for "binary" (its meaning was never officially stated; "balanced", "broad" and "Bayer" are common guesses).
- **Leftmost-prefix rule.** A composite index on (a, b) can't help a query filtering only on b.
- **Random primary keys** (UUIDv4) cause page splits all over an InnoDB tree. Sequential IDs or time-ordered UUIDs (v7) append at the right edge.
- **Over-indexing.** Each index is a separate B+ tree that every write must update.

## 9. Quick revision (cheat sheet)

```
B-tree: multi-way, sorted keys per node, ALL leaves same depth, nodes ≥ half full
  node = one disk page (hundreds of keys) → height ~3-4 for 10⁹ keys
  insert at a leaf; overflow → split, middle key goes UP; root split → taller
  delete: borrow from a sibling or merge
  search/insert/delete: O(log_t n) disk reads
B+ tree: data ONLY in leaves, internal = signposts, leaves LINKED
  → range scan = descend once + walk right   (every DB index: InnoDB, Postgres, SQLite)
Hash index: O(1) exact match, no ranges/order
Composite index (a, b): uses a, (a, b); NOT b alone (leftmost prefix)
In RAM → red-black tree / skip list; write-heavy → LSM tree (topic 45)
```
