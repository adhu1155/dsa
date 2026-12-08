# 22 · Balanced Trees (AVL, Red-Black)

> **Stage:** 05 Trees & Heaps · **Importance:** 🟡 Medium · **Prerequisites:** Binary Search Trees
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A plain BST (topic 21) is only fast if it stays **short**. Insert sorted data and it degrades into a chain with **O(n)** operations.
A **self-balancing BST** automatically restructures itself after inserts and deletes so that its height always stays **O(log n)**. That **guarantees** O(log n) search, insert and delete.

The two classic designs:

| Tree | Balance rule | Height bound | Character |
|---|---|---|---|
| **AVL tree** | At every node, the left and right subtree heights differ by **at most 1** | ≤ ~1.44 · log₂ n | **Strictly** balanced → faster lookups, more rotations on updates |
| **Red-black tree** | Colour rules (below) keep every path within **2×** of every other | ≤ 2 · log₂(n + 1) | **Loosely** balanced → fewer rotations, faster inserts and deletes |

Both rebalance using **rotations**: small, local pointer changes that keep the BST order intact while changing the shape.

You'll rarely write one from scratch at work, but you use them all the time:
- **Red-black trees:** Java `TreeMap`/`TreeSet`, C++ `std::map`/`std::set`, the Linux kernel's scheduler (CFS) and memory maps.
- **AVL trees:** some databases and in-memory indexes where lookups dominate.
- **B-trees** (topic 43) are the balanced trees behind databases and file systems.

## 2. Real-life example (daily things)

### ⚖️ A hanging mobile decoration

A baby's cot mobile has toys hanging from balanced rods. If you add a heavy toy to one side, the mobile **tilts**. To fix it you **shift the hanging point** or move a toy across, which is a small local adjustment, and the whole mobile is level again. You don't rebuild it from scratch.

That's a **rotation**: a quick local fix that keeps the overall structure balanced.

### 🛝 A seesaw at the playground

If too many kids pile onto one side, the seesaw tips. The fix is to **move the pivot** toward the heavy side, or move a kid across. AVL trees do the same: when one side becomes **2 levels taller** than the other, they rotate to move the pivot.

### 🏢 Restructuring a company with a long chain of managers

Suppose a company grows as a long chain: CEO → VP → Director → Manager → Lead → Engineer. A message from the CEO has to pass through six people. The company **promotes someone from the middle** of the chain so that two shorter branches report to them. Communication paths get shorter, and **nobody's relative seniority changes**. That's exactly what a rotation does: it changes the shape but **keeps the order**.

## 3. How it works (internals)

### Rotations

```
Right rotation at y (fixes a left-heavy subtree):

        y                    x
       / \                  / \
      x   C     ──►        A   y
     / \                      / \
    A   B                    B   C

In-order before: A x B y C      In-order after: A x B y C   ✅ order unchanged
```

Only three pointers change, so it's **O(1)**. A left rotation is the mirror image.

### AVL trees

Each node stores its **height**. Its **balance factor** = `height(left) − height(right)` must stay in **{−1, 0, +1}**.

After a normal BST insert or delete, walk back up the path. At the first node whose balance factor becomes ±2, apply one of **four cases**:

| Case | Shape | Fix |
|---|---|---|
| **LL** (left-left) | Left-heavy, and the left child is left-heavy (or balanced) | **Right rotation** at the node |
| **RR** (right-right) | Right-heavy, and the right child is right-heavy (or balanced) | **Left rotation** at the node |
| **LR** (left-right) | Left-heavy, but the left child is right-heavy | **Left rotation on the left child**, then **right rotation** at the node |
| **RL** (right-left) | Right-heavy, but the right child is left-heavy | **Right rotation on the right child**, then **left rotation** at the node |

```
Inserting 1, 2, 3 into an empty AVL tree:

1               1                  2
 \               \                / \
  2      ──►      2     ──►      1   3      (RR case → left rotation at 1)
                   \
                    3
```

An **insert** needs at most **one** (single or double) rotation. A **delete** may need rotations at every level, but that's still only O(log n).

### Red-black trees: the rules

1. Every node is **red** or **black**.
2. The **root** is black.
3. All **leaves** (the `None` children) count as black.
4. A red node **can't have a red child**: no two reds in a row.
5. Every path from a node down to its leaves has the **same number of black nodes** (the "black height").

Together, rules 4 and 5 mean the longest path (alternating red and black) is at most **twice** the shortest (all black), so the height is O(log n). Inserts fix violations with **recolouring** plus at most **2 rotations**, and deletes need at most **3 rotations**. That's why red-black trees are preferred when there are many writes.

### Other balanced structures (good to know)

| Structure | Idea | Used in |
|---|---|---|
| **B-tree / B+ tree** (topic 43) | Many keys per node, very shallow | Databases (MySQL InnoDB, PostgreSQL), file systems |
| **Treap** | BST by key + heap by a random priority | Randomised balancing, simple to code |
| **Splay tree** | Moves each accessed node to the root | Caches (recently used items are fast to reach) |
| **Skip list** (topic 45) | Probabilistic layered linked lists | Redis sorted sets, LevelDB/RocksDB memtables |
| **Scapegoat / weight-balanced** | Rebuild a subtree when it gets too unbalanced | Teaching, simplicity |

### In Python

Python's standard library has **no balanced BST**. Options:
- `sortedcontainers.SortedList` / `SortedDict` (third-party, widely used): about O(log n) add, remove and index. It's a clever list of sorted lists, not a tree, but it gives the same guarantees in practice.
- `bisect` + `list`: O(log n) search, **O(n)** insert. That's fine for small n or few inserts.
- `heapq` if you only need the min.

## 4. Operations & Complexity

| Operation | Plain BST (worst) | AVL | Red-black |
|---|---|---|---|
| Search | O(n) | **O(log n)** | **O(log n)** |
| Insert | O(n) | O(log n), ≤ 1 rotation | O(log n), ≤ 2 rotations |
| Delete | O(n) | O(log n), up to O(log n) rotations | O(log n), ≤ 3 rotations |
| Min / max / floor / ceiling | O(n) | O(log n) | O(log n) |
| Ordered iteration | O(n) | O(n) | O(n) |
| Height | up to n − 1 | ≤ 1.44 log₂ n | ≤ 2 log₂(n + 1) |
| Extra memory per node | — | Height (an int) | Colour (1 bit) |

| Choose | When |
|---|---|
| **AVL** | Read-heavy workloads: lookups dominate and you want the shortest possible tree |
| **Red-black** | Write-heavy or mixed workloads, general-purpose library maps and sets |
| **B-tree** | Data on disk or SSD: minimise the number of block reads |
| **Hash map** | You don't need order at all |

## 5. When to use / When not to

**Use a balanced BST (or `SortedList`) when you need *all* of these at once:**
- Fast **inserts and deletes**, **and**
- **Sorted order** / ordered iteration, **and/or**
- **Floor, ceiling, predecessor, successor** or **range** queries, **and**
- A **guaranteed** O(log n) even for sorted or adversarial input.

Typical uses: an order book in a trading system (prices sorted, frequent updates), calendar or booking systems (find the nearest free slot), sliding-window median or order statistics, interval scheduling, leaderboards with rank queries.

**Don't use one when:**
- You only need lookups by key → a hash map (O(1)).
- The data is static → a sorted array + binary search.
- You only need the min or max → a heap (topic 23) is simpler and faster.
- You're in an interview and nobody asked you to implement one. Say "I'd use a balanced BST / TreeMap / SortedList here", explain the guarantees, and move on.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Check balance** | Bottom-up heights, stop early at −1 | Balanced Binary Tree (topic 20) |
| **Rebuild balanced** | In-order → sorted list → middle as the root | Balance a BST, Convert Sorted List to BST |
| **Sorted container for floor/ceiling** | Insert, then look up neighbours | My Calendar I, Contains Duplicate III |
| **Sorted window** | Keep the window's values in a sorted structure | Longest Subarray With Absolute Diff ≤ Limit, Sliding Window Median |
| **Interval merging with ordered keys** | Find the neighbouring intervals in O(log n) | Data Stream as Disjoint Intervals |
| **Implement it yourself** | AVL insert with rotations | Exercise below |

## 7. Code template (Python)

```python
class Node:
    __slots__ = ("key", "left", "right", "height")

    def __init__(self, key):
        self.key, self.left, self.right, self.height = key, None, None, 1


def h(node):
    return node.height if node else 0


def update(node):
    node.height = 1 + max(h(node.left), h(node.right))


def balance_factor(node):
    return h(node.left) - h(node.right)


def rotate_right(y):
    x = y.left
    y.left, x.right = x.right, y                 # B moves from x to y
    update(y); update(x)                         # update the child first, then the new parent
    return x


def rotate_left(x):
    y = x.right
    x.right, y.left = y.left, x
    update(x); update(y)
    return y


def rebalance(node):
    update(node)
    bf = balance_factor(node)
    if bf > 1:                                   # left-heavy
        if balance_factor(node.left) < 0:        # LR case
            node.left = rotate_left(node.left)
        return rotate_right(node)                # LL case (or the second step of LR)
    if bf < -1:                                  # right-heavy
        if balance_factor(node.right) > 0:       # RL case
            node.right = rotate_right(node.right)
        return rotate_left(node)                 # RR case (or the second step of RL)
    return node


def insert(node, key):
    if not node:
        return Node(key)
    if key < node.key:
        node.left = insert(node.left, key)
    elif key > node.key:
        node.right = insert(node.right, key)
    else:
        return node                              # ignore duplicates
    return rebalance(node)


def delete(node, key):
    if not node:
        return None
    if key < node.key:
        node.left = delete(node.left, key)
    elif key > node.key:
        node.right = delete(node.right, key)
    else:
        if not node.left:
            return node.right
        if not node.right:
            return node.left
        succ = node.right
        while succ.left:
            succ = succ.left
        node.key = succ.key
        node.right = delete(node.right, succ.key)
    return rebalance(node)


def inorder(node):
    return inorder(node.left) + [node.key] + inorder(node.right) if node else []


def is_avl(node):
    """Checks the BST order, the stored heights and the balance factors everywhere."""
    def check(n, lo, hi):
        if not n:
            return 0
        assert lo < n.key < hi, "BST order violated"
        lh, rh = check(n.left, lo, n.key), check(n.right, n.key, hi)
        assert abs(lh - rh) <= 1, "unbalanced"
        assert n.height == 1 + max(lh, rh), "stale height"
        return 1 + max(lh, rh)
    check(node, float("-inf"), float("inf"))
    return True


# ---------- Using a sorted structure in practice: bisect on a list ----------
from bisect import bisect_left, insort


class MyCalendar:
    """Book [start, end) if it doesn't overlap. O(log n) search + O(n) insert with a list.
    With sortedcontainers.SortedList the insert would be about O(log n)."""

    def __init__(self):
        self.starts, self.ends = [], []

    def book(self, start, end):
        i = bisect_left(self.starts, start)
        if i > 0 and self.ends[i - 1] > start:            # overlaps the previous booking
            return False
        if i < len(self.starts) and self.starts[i] < end:  # overlaps the next booking
            return False
        self.starts.insert(i, start)
        self.ends.insert(i, end)
        return True


if __name__ == "__main__":
    import math
    import random

    root = None
    for k in range(1, 1025):                     # sorted inserts: worst case for a plain BST
        root = insert(root, k)
    assert is_avl(root) and inorder(root) == list(range(1, 1025))
    assert root.height <= 1.45 * math.log2(1024 + 2)   # height ~ 11, not 1024

    keys = random.sample(range(10_000), 2_000)
    root = None
    for k in keys:
        root = insert(root, k)
    for k in keys[:1_000]:
        root = delete(root, k)
        is_avl(root)
    assert inorder(root) == sorted(keys[1_000:])

    # the textbook example: inserting 1, 2, 3 causes one left rotation
    r = insert(insert(insert(None, 1), 2), 3)
    assert (r.key, r.left.key, r.right.key) == (2, 1, 3)

    cal = MyCalendar()
    assert [cal.book(10, 20), cal.book(15, 25), cal.book(20, 30), cal.book(5, 10)] == [True, False, True, True]
    print("all balanced tree examples passed")
```

## 8. Pitfalls & edge cases

- **Updating heights in the wrong order.** After a rotation, update the **lower** node first (the old parent, now a child), then the new parent.
- **Forgetting the double-rotation cases (LR/RL).** A single rotation on a zig-zag shape doesn't fix it. You must rotate the child first.
- **Not rebalancing on delete.** Deletes can unbalance every ancestor, so call `rebalance` on the way back up for deletes too.
- **Returning the new subtree root.** Rotations change which node is on top, so always reassign: `node.left = rotate_left(node.left)`, `root = insert(root, k)`.
- **Off-by-one height conventions** (leaf = 1 vs 0). Pick one and use it everywhere.
- **Duplicates.** Decide on a policy (ignore, count, or always go one side).
- **Overengineering in interviews.** Unless they ask, don't implement red-black deletion. Explain the guarantees and use a library structure.
- **`bisect` + `list.insert` is O(n) per insert.** It's fine up to about 10⁴–10⁵ operations, then use `SortedList`.

## 9. Quick revision (cheat sheet)

- A plain BST degrades to O(n). **Self-balancing** BSTs keep the height **O(log n)** → guaranteed O(log n) operations.
- **Rotation** = an O(1) local restructure that **preserves in-order (sorted) order**.
- **AVL:** |height(left) − height(right)| ≤ 1. Four cases: **LL → right**, **RR → left**, **LR → left on the child, then right**, **RL → right on the child, then left**. Strict, best for lookups.
- **Red-black:** no red-red, the same black height on every path, root black → height ≤ 2 log n. Fewer rotations, used in **TreeMap and std::map**.
- **B-trees** for disk (topic 43). **Skip lists** as an alternative (topic 45).
- Python: no built-in. Use `sortedcontainers.SortedList`, or `bisect` + list for small sizes.
- Use one when you need **order + updates + floor/ceiling/range queries** with guarantees.
