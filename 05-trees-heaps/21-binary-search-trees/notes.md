# 21 · Binary Search Trees (BST)

> **Stage:** 05 Trees & Heaps · **Importance:** 🟠 High · **Prerequisites:** Binary Trees, Binary Search
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **binary search tree** is a binary tree with an ordering rule, the **BST property**:

> For every node, **all** values in its **left subtree are smaller**, and **all** values in its **right subtree are larger**.

```
            8
          /   \
         3     10
        / \      \
       1   6      14
          / \     /
         4   7   13
```

Because of this rule:
- **Searching** works like binary search. At each node, go left or right and discard half the tree.
- An **in-order traversal** (left → node → right) visits the values in **sorted order**: `1 3 4 6 7 8 10 13 14`.
- Search, insert, delete, min, max, floor, ceiling and successor all cost **O(h)**, where h is the tree's height.

The catch is that **h depends on the shape**. A balanced BST has h ≈ log₂ n, so operations are fast. Inserting already-sorted data creates a **skewed** tree with h = n, which is as slow as a linked list. Balanced trees (topic 22) fix this automatically.

## 2. Real-life example (daily things)

### 🛣️ Finding a house using signposts at junctions

Imagine a town where every junction has a sign: **"House numbers below 50 → left. Above 50 → right."** At the next junction: "Below 25 → left, above 25 → right", and so on.
- To find house #37, you follow the signs: right at 25, left at 50, … You never walk down roads that can't contain #37.
- With well-placed junctions, even a town with 1,000 houses takes only about 10 decisions. That's **O(log n)**.

### 🗂️ A filing cabinet with labelled dividers

Each divider says "**A–M** in front, **N–Z** behind". Inside the A–M part, another divider says "**A–F** in front, **G–M** behind". To file a new document you follow the dividers down to the right spot. To **list everything alphabetically**, you just read the cabinet from front to back. That's the **in-order traversal**.

### 📚 A badly built tree: always adding on the right

If you add books **already in alphabetical order** (A, B, C, D, …), each new book goes to the right of the previous one. You get a long single chain: A → B → C → D… Finding Z means walking past every book. That's a **skewed BST**, and why balancing matters.

### 🎯 The guess-my-number game as a tree

Guessing between 1 and 100, your first guess (50) is the root. "Lower" sends you to the left subtree (1–49) and "higher" to the right (51–100). Each guess is one step down a BST.

## 3. How it works (internals)

### Search

```
search 6 in the tree above:
8 → 6 < 8 → go left → 3 → 6 > 3 → go right → 6 ✅   (3 comparisons)
```

### Insert

Search for the value. When you fall off the tree (reach `None`), attach the new node there. New nodes are **always leaves**.

### Delete (three cases)

| Case | What to do |
|---|---|
| **The node is a leaf** | Just remove it |
| **The node has one child** | Replace the node with that child |
| **The node has two children** | Replace its value with its **in-order successor** (the smallest value in the right subtree), then delete that successor from the right subtree. The successor has at most one child, so this reduces to one of the first two cases. (The in-order *predecessor* works too.) |

### Validating a BST: the classic trap

Checking only `left.val < node.val < right.val` at each node is **wrong**. In this tree:

```
      5
     / \
    1   6
       / \
      3   7      ← 3 < 5 but sits in 5's right subtree ❌
```

Every node is fine compared with its direct children, but 3 is in the **right** subtree of 5 and is smaller than 5. **The correct check passes down bounds:** each node must lie strictly inside `(low, high)`, which narrows as you descend. Alternatively, check that the in-order traversal is **strictly increasing**.

### Ordered queries

| Query | How |
|---|---|
| **Min / Max** | Go left (or right) until you can't |
| **Floor(x)**: largest ≤ x | If `node.val <= x`, record it and go right. Otherwise go left |
| **Ceiling(x)**: smallest ≥ x | The mirror image of floor |
| **In-order successor** | If there's a right child: the min of the right subtree. Otherwise the last ancestor where you went left |
| **k-th smallest** | In-order traversal, stopping at the k-th node. O(h + k) |
| **Range [lo, hi]** | In-order, but skip subtrees that are entirely out of range |
| **LCA in a BST** | Walk from the root: both values smaller → go left, both larger → go right, otherwise this node is the LCA |

### Height is everything

| Insert order of 1..7 | Shape | Height |
|---|---|---|
| 4, 2, 6, 1, 3, 5, 7 | Perfectly balanced | 2 |
| 1, 2, 3, 4, 5, 6, 7 | A right-skewed chain | 6 |

Random insertion order gives an expected height of about 2·ln n ≈ 1.39·log₂ n, but adversarial or sorted input gives n − 1. That's why real libraries use **self-balancing** trees (topic 22).

### In Python

Python has **no built-in BST**. In practice, people use:
- `bisect` on a sorted `list`: O(log n) search, but **O(n) insert** (elements shift).
- `sortedcontainers.SortedList` (third-party, very popular): about O(log n) insert, delete and index.
- `dict` / `set` when order doesn't matter.

You'll implement BSTs by hand for interviews and understanding.

## 4. Operations & Complexity

| Operation | Average (balanced, h ≈ log n) | Worst (skewed, h = n) |
|---|---|---|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Min / Max | O(log n) | O(n) |
| Floor / Ceiling / Successor | O(log n) | O(n) |
| k-th smallest | O(log n + k) | O(n) |
| In-order traversal (sorted output) | O(n) | O(n) |
| Validate a BST | O(n) | O(n) |
| Build from a sorted array (middle as root) | O(n), and the result is balanced | — |

| Compared with | Search | Insert | Ordered iteration | Floor/ceiling |
|---|---|---|---|---|
| Sorted array + `bisect` | O(log n) | O(n) | ✅ O(n) | ✅ O(log n) |
| Hash map | **O(1)** | **O(1)** | ❌ | ❌ |
| Balanced BST | O(log n) | O(log n) | ✅ | ✅ |

## 5. When to use / When not to

**Use a (balanced) BST when you need *order* plus fast updates:**
- Keep data **sorted** while inserting and deleting often.
- **Floor / ceiling / predecessor / successor** queries ("the nearest booking before 3 pm").
- **Range queries** ("all prices between 100 and 500").
- Ordered iteration: leaderboards, event schedules, calendars.
- **k-th smallest/largest** with updates (with size-augmented nodes).

**Use something else when:**
- You only need **lookup by key** → a hash map is O(1) average.
- The data is **static** → a sorted array + binary search is simpler and more cache-friendly.
- You only need the **min or max** → a heap (topic 23).
- The data can arrive **sorted** and the BST isn't self-balancing → it degrades to O(n). Use a balanced tree.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Walk down with comparisons** | Go left or right, O(h) | Search in a BST, Insert into a BST, LCA of a BST |
| **Delete with a successor** | The three cases | Delete Node in a BST |
| **Validate with bounds** | Pass `(low, high)` down | Validate Binary Search Tree |
| **In-order = sorted** | Process values in increasing order | Kth Smallest, Minimum Absolute Difference, Find Mode, Recover BST |
| **Reverse in-order** | Right → node → left gives decreasing order | Convert BST to Greater Tree |
| **Prune by range** | Skip subtrees outside `[lo, hi]` | Range Sum of BST, Trim a BST |
| **Controlled iteration** | A stack-based in-order iterator | BST Iterator, Two Sum IV (two iterators) |
| **Build balanced** | Middle element as root | Convert Sorted Array to BST, Balance a BST |
| **Floor / ceiling** | Record the candidate while walking | Closest value, nearest booking |

## 7. Code template (Python)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right


# ---------- Search / insert ----------
def search(root, val):
    while root and root.val != val:
        root = root.left if val < root.val else root.right
    return root


def insert(root, val):
    if not root:
        return TreeNode(val)
    if val < root.val:
        root.left = insert(root.left, val)
    elif val > root.val:
        root.right = insert(root.right, val)
    return root                                  # duplicates are ignored


# ---------- Delete (three cases) ----------
def delete(root, key):
    if not root:
        return None
    if key < root.val:
        root.left = delete(root.left, key)
    elif key > root.val:
        root.right = delete(root.right, key)
    else:
        if not root.left:                        # 0 or 1 child
            return root.right
        if not root.right:
            return root.left
        succ = root.right                        # 2 children: in-order successor
        while succ.left:
            succ = succ.left
        root.val = succ.val
        root.right = delete(root.right, succ.val)
    return root


# ---------- Validate with bounds ----------
def is_valid_bst(root, low=float("-inf"), high=float("inf")):
    if not root:
        return True
    if not (low < root.val < high):
        return False
    return is_valid_bst(root.left, low, root.val) and is_valid_bst(root.right, root.val, high)


# ---------- In-order (sorted) ----------
def inorder(root):
    return inorder(root.left) + [root.val] + inorder(root.right) if root else []


def kth_smallest(root, k):
    stack, cur = [], root
    while True:
        while cur:
            stack.append(cur); cur = cur.left
        cur = stack.pop()
        k -= 1
        if k == 0:
            return cur.val
        cur = cur.right


# ---------- Floor / ceiling ----------
def floor(root, x):
    best = None
    while root:
        if root.val == x:
            return x
        if root.val < x:
            best, root = root.val, root.right    # a candidate; try for something bigger
        else:
            root = root.left
    return best


def ceiling(root, x):
    best = None
    while root:
        if root.val == x:
            return x
        if root.val > x:
            best, root = root.val, root.left
        else:
            root = root.right
    return best


# ---------- LCA in a BST ----------
def lca_bst(root, p, q):
    while root:
        if p < root.val and q < root.val:
            root = root.left
        elif p > root.val and q > root.val:
            root = root.right
        else:
            return root


# ---------- Range sum with pruning ----------
def range_sum(root, lo, hi):
    if not root:
        return 0
    if root.val < lo:
        return range_sum(root.right, lo, hi)      # the left subtree is all too small
    if root.val > hi:
        return range_sum(root.left, lo, hi)       # the right subtree is all too big
    return root.val + range_sum(root.left, lo, hi) + range_sum(root.right, lo, hi)


# ---------- Build a balanced BST from sorted values ----------
def from_sorted(vals, lo=0, hi=None):
    if hi is None:
        hi = len(vals) - 1
    if lo > hi:
        return None
    mid = (lo + hi) // 2
    return TreeNode(vals[mid], from_sorted(vals, lo, mid - 1), from_sorted(vals, mid + 1, hi))


# ---------- Iterator: next smallest in O(1) amortized, O(h) space ----------
class BSTIterator:
    def __init__(self, root):
        self._stack = []
        self._push_left(root)

    def _push_left(self, node):
        while node:
            self._stack.append(node); node = node.left

    def next(self):
        node = self._stack.pop()
        self._push_left(node.right)
        return node.val

    def has_next(self):
        return bool(self._stack)


def height(root):
    return -1 if not root else 1 + max(height(root.left), height(root.right))


if __name__ == "__main__":
    root = None
    for v in [8, 3, 10, 1, 6, 14, 4, 7, 13]:
        root = insert(root, v)
    assert inorder(root) == [1, 3, 4, 6, 7, 8, 10, 13, 14]
    assert search(root, 6).val == 6 and search(root, 5) is None
    assert is_valid_bst(root)

    bad = TreeNode(5, TreeNode(1), TreeNode(6, TreeNode(3), TreeNode(7)))
    assert not is_valid_bst(bad)                  # the classic trap

    assert kth_smallest(root, 3) == 4
    assert floor(root, 5) == 4 and ceiling(root, 5) == 6 and floor(root, 0) is None
    assert lca_bst(root, 4, 7).val == 6 and lca_bst(root, 1, 13).val == 8
    assert range_sum(root, 4, 10) == 4 + 6 + 7 + 8 + 10

    root = delete(root, 3)                        # two children
    root = delete(root, 14)                       # one child
    root = delete(root, 1)                        # leaf
    assert inorder(root) == [4, 6, 7, 8, 10, 13] and is_valid_bst(root)

    it = BSTIterator(root)
    out = []
    while it.has_next():
        out.append(it.next())
    assert out == [4, 6, 7, 8, 10, 13]

    skewed = None
    for v in range(1, 8):
        skewed = insert(skewed, v)
    balanced = from_sorted(list(range(1, 8)))
    assert height(skewed) == 6 and height(balanced) == 2
    print("all BST examples passed")
```

## 8. Pitfalls & edge cases

- **Validating with only the direct children** → wrong. Pass bounds down, or check that the in-order sequence is strictly increasing.
- **Using `0` or a sentinel as a bound** fails when values can be 0 or extreme. Use `float("-inf")` / `float("inf")`, or `None`.
- **Duplicates.** Decide on a policy (ignore them, always go left, or keep a count per node) and apply it consistently. LeetCode BST problems usually assume distinct values.
- **Delete with two children.** After copying the successor's value, delete the successor from the **right subtree** (by value), not from the whole tree.
- **Forgetting to return the (possibly new) root** from a recursive insert or delete. The caller must reassign it: `root = delete(root, key)`.
- **Skewed trees** from sorted inserts → O(n) operations and deep recursion. Use iterative code or balance the tree.
- **The k-th smallest is 1-indexed** in most problems.
- **Comparing with `<` vs `<=`** in floor/ceiling and range checks decides whether boundaries are included.
- **Edge cases:** an empty tree, a single node, deleting the root, deleting a missing key, k out of range.

## 9. Quick revision (cheat sheet)

- **BST property:** the *entire* left subtree < node < the *entire* right subtree.
- **In-order traversal = sorted order.** Reverse in-order = descending order.
- Search, insert, delete, min, max, floor and ceiling are **O(h)**: log n if balanced, **n if skewed**.
- Delete: leaf → remove. One child → replace with the child. Two children → copy the successor (min of the right subtree), then delete it from the right.
- **Validate with `(low, high)` bounds** passed down.
- LCA in a BST: walk down until p and q split.
- k-th smallest: iterative in-order with a stack. Iterator: push the left spine.
- Sorted array → balanced BST: middle element as the root.
- Python: no built-in BST. Use `bisect` (O(n) insert) or `sortedcontainers.SortedList`.
