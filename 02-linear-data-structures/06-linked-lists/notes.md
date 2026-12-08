# 06 · Linked Lists

> **Stage:** 02 Linear Data Structures · **Importance:** 🟠 High · **Prerequisites:** Arrays, Big-O
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **linked list** is a sequence of **nodes**, where each node holds:
- a **value**, and
- a **pointer** (reference) to the **next** node. In a doubly linked list, it also has a pointer to the previous node.

Unlike an array, the nodes are **not** stored next to each other in memory. They're scattered, and the pointers chain them together. You reach the list through its first node, the **head**. The last node points to `None`.

```
head
 │
 ▼
[3 | •]──►[7 | •]──►[1 | •]──►[9 | None]
```

| Type | Each node points to | Notes |
|---|---|---|
| **Singly linked** | `next` | Simplest. Can only move forward |
| **Doubly linked** | `prev` and `next` | Can move both ways. O(1) delete when you hold the node |
| **Circular** | The last node points back to the head | Round-robin, ring buffers |

The trade-off compared with arrays: **cheap insert/delete at a known position** in exchange for **no random access**.

## 2. Real-life example (daily things)

### 🗺️ A treasure hunt

Each clue tells you **where the next clue is hidden**: "Look under the doormat" → "Check inside the blue vase" → "Open the mailbox".
- You **can't jump** straight to clue #5. You have to follow clues 1 → 2 → 3 → 4 → 5. That's **O(n) access**.
- **Adding a new clue** between #2 and #3 is easy. Change clue #2 to point to the new hiding place, and have the new clue point to #3's spot. Nothing else moves. That's **O(1) insert** once you're at #2.
- Lose clue #3 and the whole rest of the hunt is unreachable. That's what happens when you **break a `next` pointer** by accident.

### 🚂 Train carriages

Each carriage is coupled to the next one.
- **Attaching a carriage at the front** of the train (insert at head) is quick.
- **Inserting a carriage in the middle:** uncouple at that point, hook the new carriage in, couple again. No other carriage has to move. In an array, every later element would shift.
- If each carriage has couplings at **both ends** and the guard can walk forwards *and* backwards, that's a **doubly linked list**.

### 🤝 People holding hands in a line

Each person holds the hand of the person in front. To remove someone from the middle, their neighbours just let go and hold hands with each other. Nobody else in the line moves.

## 3. How it works (internals)

### The node

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

### Memory layout vs arrays

```
Array:        [3][7][1][9]                ← one contiguous block, index math gives O(1) access
Linked list:  [3|•]   ...   [7|•]  ...  [1|•]   ← nodes anywhere in memory, joined by pointers
```

- **No index math:** to reach position `i` you must walk `i` pointers, which is O(i).
- **Extra memory per node** for the pointer(s). In Python, every node is a full object, which costs a lot more than a list slot.
- **Poor cache locality:** nodes are scattered, so the CPU can't prefetch them. In practice that makes linked lists slower to traverse than arrays, even though both are O(n).

### Inserting and deleting = rewiring pointers

```
Insert X after node A:              Delete node B (we hold A, the node before B):
  X.next = A.next                     A.next = B.next
  A.next = X
  A ──► X ──► B                       A ──────────► C      (B is now unreachable and gets garbage-collected)
```

**Order matters** on insert. If you set `A.next = X` first, you lose your only reference to `B`.

### The dummy (sentinel) node

A fake node placed **before the head** removes special cases for "the list is empty" or "we're changing the head":

```python
def some_list_operation(head):
    dummy = ListNode(0, head)
    # ... operate as if every real node has a predecessor ...
    return dummy.next          # the (possibly new) head
```

Doubly linked lists often use **two** sentinels, `head` and `tail`, so every real node always has both neighbours.

### In Python

Python has **no built-in linked list type** for everyday use.
- `collections.deque` is implemented as a **doubly linked list of fixed-size blocks**, giving O(1) operations at both ends.
- `OrderedDict` uses a dict combined with a doubly linked list internally. That's the same idea as an LRU cache.
- Interview and LeetCode problems hand you a `ListNode` class like the one above.

## 4. Operations & Complexity

| Operation | Singly | Doubly | Array (for comparison) |
|---|---|---|---|
| Access k-th element | O(k) | O(k) | **O(1)** |
| Search by value | O(n) | O(n) | O(n) |
| Insert at head | **O(1)** | **O(1)** | O(n) |
| Insert at tail | O(1) with a tail pointer, else O(n) | **O(1)** | O(1) amortized |
| Insert after a node you hold | **O(1)** | **O(1)** | O(n) |
| Delete head | **O(1)** | **O(1)** | O(n) |
| Delete tail | O(n) (you need the node before it) | **O(1)** | O(1) |
| Delete a node you hold | O(n) to find the previous node* | **O(1)** | O(n) |
| Length | O(n), or O(1) if you keep a counter | same | O(1) |
| Reverse | O(n) time, O(1) space | O(n) | O(n) |

\* The "copy the next node's value into this one, then delete the next node" trick makes it O(1) in a singly linked list, but it doesn't work on the tail node.

**Space:** O(n) for the nodes, plus pointer overhead (1 or 2 pointers per node).

## 5. When to use / When not to

**Use a linked list when:**
- You do lots of **insertions or deletions at the ends or at known positions**, and rarely need indexing.
- You need **O(1) removal of a known element**, as in an **LRU cache** (hash map + doubly linked list).
- You're building other structures: stacks, queues, adjacency lists, hash-table chaining.
- You need to **splice** lists together in O(1).

**Prefer an array / Python `list` when:**
- You need **random access** by index.
- You mostly iterate or append. Arrays are faster in practice thanks to cache locality.
- Memory matters, since pointers cost extra.

**In everyday Python:** use `list` for sequences and `deque` for queues. You'll write linked lists mostly for **interviews**, for **LRU caches**, and to **understand how other structures work**.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Dummy head** | A fake node before the head removes edge cases | Remove Elements, Merge Two Lists, Remove Nth From End |
| **Iterative reversal** | Three pointers: `prev`, `cur`, `nxt` | Reverse Linked List, Palindrome List, Reverse k-Group |
| **Fast & slow pointers** | `slow` moves 1 step, `fast` moves 2 | Middle of the List, Linked List Cycle (Floyd), Happy Number |
| **Cycle start (Floyd phase 2)** | After they meet, reset one pointer to the head and move both 1 step at a time | Linked List Cycle II |
| **Gap / lead pointer** | Move `fast` n steps ahead, then move both | Remove Nth Node From End |
| **Merge two sorted lists** | Compare heads and attach the smaller one to a tail pointer | Merge Two Sorted Lists, Merge k Lists |
| **Split → reverse → merge** | Find the middle, reverse the second half, then combine | Reorder List, Palindrome Linked List |
| **Two-pass length alignment** | Switch heads at the end so both pointers walk equal distances | Intersection of Two Lists |
| **Hash map + doubly linked list** | The map gives O(1) lookup; the list keeps O(1) ordering | LRU Cache |
| **Carry propagation** | Add digit by digit | Add Two Numbers |

## 7. Code template (Python)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


# ---------- Helpers for testing ----------
def build(values):
    dummy = tail = ListNode()
    for v in values:
        tail.next = ListNode(v)
        tail = tail.next
    return dummy.next


def to_list(head):
    out = []
    while head:
        out.append(head.val)
        head = head.next
    return out


# ---------- Reverse (iterative): O(n) time, O(1) space ----------
def reverse(head):
    prev, cur = None, head
    while cur:
        nxt = cur.next      # 1. save the next node
        cur.next = prev     # 2. reverse the pointer
        prev = cur          # 3. advance prev
        cur = nxt           # 4. advance cur
    return prev


# ---------- Fast & slow: middle node ----------
def middle(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    return slow             # for even length, returns the 2nd middle


# ---------- Floyd's cycle detection ----------
def cycle_start(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow is fast:                # phase 1: they meet inside the cycle
            slow = head
            while slow is not fast:     # phase 2: both move 1 step and meet at the cycle start
                slow, fast = slow.next, fast.next
            return slow
    return None


# ---------- Dummy head + merge two sorted lists ----------
def merge(a, b):
    dummy = tail = ListNode()
    while a and b:
        if a.val <= b.val:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a or b
    return dummy.next


# ---------- Gap pointer: remove n-th node from the end ----------
def remove_nth_from_end(head, n):
    dummy = ListNode(0, head)
    fast = slow = dummy
    for _ in range(n + 1):      # put n nodes between slow and fast
        fast = fast.next
    while fast:
        slow, fast = slow.next, fast.next
    slow.next = slow.next.next
    return dummy.next


# ---------- Split → reverse → compare: palindrome check, O(1) space ----------
def is_palindrome(head):
    second = reverse(middle(head))
    first = head
    while second:
        if first.val != second.val:
            return False
        first, second = first.next, second.next
    return True


# ---------- Doubly linked list with sentinels + LRU cache ----------
class DNode:
    __slots__ = ("key", "val", "prev", "next")

    def __init__(self, key=0, val=0):
        self.key, self.val = key, val
        self.prev = self.next = None


class LRUCache:
    """get/put in O(1). Most recently used nodes sit next to head; least recently used next to tail."""

    def __init__(self, capacity):
        self.cap = capacity
        self.map = {}                         # key → node
        self.head, self.tail = DNode(), DNode()
        self.head.next, self.tail.prev = self.tail, self.head

    def _remove(self, node):
        node.prev.next, node.next.prev = node.next, node.prev

    def _add_front(self, node):
        node.prev, node.next = self.head, self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        if key not in self.map:
            return -1
        node = self.map[key]
        self._remove(node)
        self._add_front(node)
        return node.val

    def put(self, key, val):
        if key in self.map:
            self._remove(self.map[key])
        node = DNode(key, val)
        self.map[key] = node
        self._add_front(node)
        if len(self.map) > self.cap:
            lru = self.tail.prev
            self._remove(lru)
            del self.map[lru.key]


if __name__ == "__main__":
    assert to_list(reverse(build([1, 2, 3, 4]))) == [4, 3, 2, 1]
    assert reverse(None) is None
    assert middle(build([1, 2, 3, 4, 5])).val == 3
    assert middle(build([1, 2, 3, 4])).val == 3

    # Build a cycle: 1 → 2 → 3 → 4 → back to 2
    head = build([1, 2, 3, 4])
    head.next.next.next.next = head.next
    assert cycle_start(head).val == 2
    assert cycle_start(build([1, 2, 3])) is None

    assert to_list(merge(build([1, 3, 5]), build([2, 4, 6]))) == [1, 2, 3, 4, 5, 6]
    assert to_list(remove_nth_from_end(build([1, 2, 3, 4, 5]), 2)) == [1, 2, 3, 5]
    assert to_list(remove_nth_from_end(build([1]), 1)) == []
    assert is_palindrome(build([1, 2, 2, 1])) and not is_palindrome(build([1, 2]))

    cache = LRUCache(2)
    cache.put(1, 1); cache.put(2, 2)
    assert cache.get(1) == 1          # order is now 1 (most recent), 2
    cache.put(3, 3)                   # evicts key 2
    assert cache.get(2) == -1 and cache.get(3) == 3
    print("all linked list examples passed")
```

## 8. Pitfalls & edge cases

- **Empty list (`head is None`)** and **single node.** Test both every time.
- **Losing the rest of the list.** Always save `cur.next` **before** you overwrite it.
- **`AttributeError: 'NoneType' has no attribute 'next'`.** Check `fast and fast.next` before stepping `fast.next.next`.
- **Forgetting to return the new head** after reversing or deleting the head. A dummy node avoids this.
- **Creating accidental cycles,** for example by not setting the old head's `next` to `None` after reversing part of a list.
- **Comparing nodes with `==` vs `is`.** Use `is` for node identity (same object). `==` on custom classes falls back to identity unless `__eq__` is defined, but `is` makes your intent clear.
- **Off-by-one with the gap pointer.** Starting from a dummy, move `fast` **n + 1** steps so `slow` stops *before* the node to delete.
- **Even vs odd length** changes which "middle" you get. Decide which one your algorithm needs.
- **Recursion depth.** Recursive reversal or traversal of a 10⁴-node list can hit Python's recursion limit (about 1000). Prefer iterative solutions.
- **Destroying the input.** Some problems expect the list restored afterwards (for example, reverse the second half back after a palindrome check).

## 9. Quick revision (cheat sheet)

- Nodes joined by pointers: **no random access**, O(n) to reach the k-th node.
- **O(1) insert/delete** once you hold the right node (doubly linked lists make deleting a held node O(1)).
- **Dummy head** removes head and empty-list edge cases. Return `dummy.next`.
- **Reverse:** `nxt = cur.next; cur.next = prev; prev = cur; cur = nxt`.
- **Fast/slow:** middle of the list, cycle detection, and cycle start (reset to head, then both move 1 step).
- **Gap pointer:** n-th node from the end.
- **Split → reverse → merge:** reorder list, palindrome check.
- **LRU cache** = hash map + doubly linked list with sentinels.
- Python: no built-in linked list. `deque` is a block-linked list. Use `list` or `deque` in real code.
- Always test: empty, 1 node, 2 nodes, even and odd length, operations on the head and the tail.
