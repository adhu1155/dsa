# 08 · Queues / Deques

> **Stage:** 02 Linear Data Structures · **Importance:** 🟠 High · **Prerequisites:** Arrays, Linked Lists
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **queue** is a collection where items **join at the back** and **leave from the front**.
It follows **FIFO: First In, First Out**. The item that has waited longest is served first.

Core operations, all O(1):
- **enqueue(x)** (or push/offer): add to the back.
- **dequeue()** (or pop/poll): remove from the front.
- **peek() / front():** look at the front item without removing it.

A **deque** ("deck", short for **double-ended queue**) lets you add and remove at **both ends** in O(1). It can act as a stack *and* a queue.

Related variants:
| Variant | Behaviour |
|---|---|
| **Circular queue (ring buffer)** | A fixed-size array whose front and back indices wrap around |
| **Priority queue** | The highest-priority item leaves first, not the oldest. It's built with a **heap** (topic 23) |
| **Monotonic deque** | A deque kept in sorted order to answer sliding-window min/max queries |

## 2. Real-life example (daily things)

### 🎟️ The ticket counter line

People join at the **back** of the line and are served from the **front**. Whoever arrived first is served first. Nobody cuts in, and nobody leaves from the middle.
- Joining the line = **enqueue**.
- Being served = **dequeue**.
- "Who's next?" = **peek**.

If the counter used the line as a *stack*, the newest arrival would be served first, which would be outrageous. That's the difference between FIFO and LIFO.

### 🚌 Passengers at a bus stop

The first person to arrive gets on the bus first. Buses are fair: FIFO.

### 🃏 A deck of cards (deque)

You can draw from the **top** or the **bottom** and put cards back at either end. That's a deque: O(1) at both ends.

### 🍣 A sushi conveyor belt (circular queue)

The belt has a **fixed number of plates** that go round and round. The chef places a plate in the next empty spot, and customers take from the front. When the end of the belt is reached, it **wraps around** to the start. That's a **ring buffer**: a fixed-size array with wrapping indices.

### 🛝 Kids taking turns on a swing (round-robin)

Each child gets one turn and then goes to the **back of the line**. Operating systems schedule programs on the CPU the same way.

### 🏥 Hospital emergency room (priority queue)

Patients aren't seen in arrival order. The most urgent case goes first. That's a **priority queue**, covered in topic 23.

## 3. How it works (internals)

### Why not a Python `list`?

```python
q = [1, 2, 3]
q.append(4)      # enqueue: O(1) ✅
q.pop(0)         # dequeue: O(n) ❌ every remaining element shifts left
```

With a million items, each `pop(0)` moves about a million pointers. Use `collections.deque` instead.

### `collections.deque`

- Implemented as a **doubly linked list of fixed-size blocks** (64 slots each in CPython).
- **O(1)** `append`, `appendleft`, `pop` and `popleft`, with no resizing spikes.
- Indexing `d[i]` is **O(n)** in the middle (O(1) near the ends), because it has to walk the blocks.
- `deque(maxlen=k)` keeps only the **last k items**. Adding beyond k automatically drops items from the other end.
- `append` / `popleft` are thread-safe (atomic) in CPython.

### Circular queue (ring buffer)

A fixed-size array plus a `head` index and a `size`. Indices **wrap around** using modulo:

```
capacity = 5, head = 3, size = 3

index:   0    1    2    3    4
        [ C ][ _ ][ _ ][ A ][ B ]
                         ▲head
front = data[head] = A
back  = data[(head + size - 1) % capacity] = C
enqueue position = (head + size) % capacity = 1
```

There's no shifting and no allocation after creation, which is why ring buffers are used for audio buffers, network packets and logging the last N events.

### Queue built from two stacks

An **inbox** stack receives pushes. Pops come from an **outbox** stack, which is refilled (reversing the order) only when it's empty. That makes dequeue O(1) amortized. See [02 Amortized Analysis](../../01-foundations/02-amortized-analysis/notes.md).

### Python options

| Choice | Use when |
|---|---|
| `collections.deque` | ✅ The default for queues and deques |
| `queue.Queue` | Producer/consumer between **threads** (blocking `get`/`put`, thread-safe) |
| `asyncio.Queue` | Producer/consumer between **async tasks** |
| `heapq` on a list | A **priority** queue (topic 23) |
| Your own ring buffer | Fixed memory and no allocations (embedded systems, interviews) |

## 4. Operations & Complexity

| Operation | `deque` | `list` | Notes |
|---|---|---|---|
| Add to back | `append(x)`: O(1) | O(1) amortized | |
| Remove from front | `popleft()`: **O(1)** | `pop(0)`: **O(n)** | The main reason to use deque |
| Add to front | `appendleft(x)`: **O(1)** | `insert(0, x)`: O(n) | |
| Remove from back | `pop()`: O(1) | O(1) | |
| Peek front / back | `d[0]`, `d[-1]`: O(1) | O(1) | |
| Index in the middle | `d[i]`: O(n) | **O(1)** | The trade-off |
| Length | O(1) | O(1) | |
| Search | `x in d`: O(n) | O(n) | |
| Rotate by k | `d.rotate(k)`: O(k) | — | Positive k rotates right |
| Bounded size | `deque(maxlen=k)` | — | Old items drop automatically |

**Space:** O(n).

## 5. When to use / When not to

**Use a queue when:**
- Things must be processed **in arrival order**: task queues, print jobs, request handling, message queues (Kafka, RabbitMQ and SQS are distributed queues).
- **Breadth-first search (BFS):** explore level by level, and find the shortest path in unweighted graphs and grids (topic 26).
- You're **simulating** turn-taking or round-robin scheduling.
- **Buffering** between a producer and a consumer that run at different speeds.

**Use a deque when:**
- You need O(1) operations at **both ends**: sliding windows, palindrome checks, undo stacks with a size limit.
- You need the **sliding-window maximum or minimum** (monotonic deque).
- You need to keep **the last N items** (`maxlen`).

**Use something else when:**
- You need the **highest priority**, not the oldest item → heap / priority queue (topic 23).
- You need fast **random access** → list.
- You need **LIFO** only → list as a stack (topic 07).

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **BFS with a queue** | `popleft` a node and append its unvisited neighbours. Process level by level with `for _ in range(len(q))` | Rotting Oranges, Binary Tree Level Order (topics 20, 26) |
| **Sliding window over time** | Pop old entries from the front while they're outside the window | Number of Recent Calls |
| **Round-robin simulation** | `popleft`, process, `append` back if not finished | Time Needed to Buy Tickets, Dota2 Senate, Josephus problem |
| **Monotonic deque** | Keep indices whose values decrease. Pop smaller ones from the back and expired ones from the front | Sliding Window Maximum |
| **Fixed-size buffer** | `deque(maxlen=k)` or a ring buffer | Moving average, last N log lines |
| **Ring buffer design** | Array + head + size, with modulo indexing | Design Circular Queue / Deque |
| **Queue ↔ stack conversions** | Two stacks → queue; one queue with rotation → stack | Implement Queue using Stacks |
| **Reverse simulation** | Build the answer by undoing the process with a deque | Reveal Cards In Increasing Order |

### Monotonic deque: the key idea (sliding window maximum)

- The deque holds **indices**, and their values are **decreasing** from front to back.
- For each new index `i`:
  1. Pop from the **back** while the value there is ≤ `nums[i]`. Those elements can never be a maximum again, because a bigger, newer value exists.
  2. Append `i`.
  3. Pop from the **front** if that index has slid out of the window.
  4. The **front** is the current window's maximum.
- Each index enters and leaves once, so the whole thing is **O(n)**.

## 7. Code template (Python)

```python
from collections import deque


# ---------- Basic queue / deque usage ----------
def queue_basics():
    q = deque()
    q.append(1); q.append(2); q.append(3)     # enqueue
    front = q.popleft()                       # dequeue → 1
    q.appendleft(0)                           # deque: add to the front
    back = q.pop()                            # deque: remove from the back → 3
    return front, back, list(q)               # (1, 3, [0, 2])


# ---------- Circular queue (ring buffer) ----------
class CircularQueue:
    def __init__(self, capacity):
        self._data = [None] * capacity
        self._head = 0
        self._size = 0

    def enqueue(self, x):
        if self.is_full():
            return False
        self._data[(self._head + self._size) % len(self._data)] = x
        self._size += 1
        return True

    def dequeue(self):
        if self.is_empty():
            raise IndexError("dequeue from empty queue")
        x = self._data[self._head]
        self._data[self._head] = None          # drop the reference
        self._head = (self._head + 1) % len(self._data)
        self._size -= 1
        return x

    def front(self):
        return None if self.is_empty() else self._data[self._head]

    def rear(self):
        if self.is_empty():
            return None
        return self._data[(self._head + self._size - 1) % len(self._data)]

    def is_empty(self):
        return self._size == 0

    def is_full(self):
        return self._size == len(self._data)


# ---------- BFS on a grid: shortest path in steps ----------
def shortest_path(grid, start, goal):
    """grid: list of strings, '#' = wall. Returns the min steps or -1."""
    rows, cols = len(grid), len(grid[0])
    q = deque([(start, 0)])
    seen = {start}
    while q:
        (r, c), dist = q.popleft()
        if (r, c) == goal:
            return dist
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] != "#" and (nr, nc) not in seen:
                seen.add((nr, nc))             # mark when enqueuing, not when dequeuing
                q.append(((nr, nc), dist + 1))
    return -1


# ---------- Sliding window over time ----------
class RecentCounter:
    """Count requests in the last 3000 ms."""

    def __init__(self):
        self._q = deque()

    def ping(self, t):
        self._q.append(t)
        while self._q[0] < t - 3000:
            self._q.popleft()
        return len(self._q)


# ---------- Monotonic deque: sliding window maximum ----------
def max_sliding_window(nums, k):
    dq, out = deque(), []                      # dq holds indices with decreasing values
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()                           # smaller values can never be a max again
        dq.append(i)
        if dq[0] <= i - k:
            dq.popleft()                       # front index slid out of the window
        if i >= k - 1:
            out.append(nums[dq[0]])
    return out


# ---------- Round-robin simulation ----------
def last_survivor(n, k):
    """Josephus: n people in a circle, every k-th person leaves. Returns the 1-based survivor."""
    q = deque(range(1, n + 1))
    while len(q) > 1:
        q.rotate(-(k - 1))                     # move k-1 people from the front to the back
        q.popleft()                            # the k-th person leaves
    return q[0]


# ---------- Fixed-size buffer ----------
class MovingAverage:
    def __init__(self, size):
        self._window = deque(maxlen=size)
        self._total = 0

    def next(self, val):
        if len(self._window) == self._window.maxlen:
            self._total -= self._window[0]     # this value is about to be dropped
        self._window.append(val)
        self._total += val
        return self._total / len(self._window)


if __name__ == "__main__":
    assert queue_basics() == (1, 3, [0, 2])

    cq = CircularQueue(3)
    assert cq.enqueue(1) and cq.enqueue(2) and cq.enqueue(3) and not cq.enqueue(4)
    assert cq.dequeue() == 1 and cq.enqueue(4)              # wraps around
    assert cq.front() == 2 and cq.rear() == 4

    maze = ["..#",
            ".##",
            "..."]
    assert shortest_path(maze, (0, 0), (2, 2)) == 4
    assert shortest_path([".#", "#."], (0, 0), (1, 1)) == -1

    rc = RecentCounter()
    assert [rc.ping(t) for t in (1, 100, 3001, 3002)] == [1, 2, 3, 3]

    assert max_sliding_window([1, 3, -1, -3, 5, 3, 6, 7], 3) == [3, 3, 5, 5, 6, 7]
    assert last_survivor(5, 2) == 3

    ma = MovingAverage(3)
    assert [ma.next(v) for v in (1, 10, 3, 5)] == [1.0, 5.5, 14 / 3, 6.0]
    print("all queue examples passed")
```

## 8. Pitfalls & edge cases

- **Using `list.pop(0)` as a dequeue** → O(n) per operation, O(n²) overall. Always use `deque.popleft()`.
- **Dequeue from an empty queue.** `deque.popleft()` raises `IndexError`. Check `if q` first.
- **BFS: mark visited when you *enqueue*, not when you dequeue.** Otherwise the same node is added many times, which wastes time and can blow up memory.
- **Level-by-level BFS:** capture `len(q)` *before* the inner loop. The queue grows while you process it.
- **Ring buffer full vs empty.** If `head == tail` could mean either, keep a separate `size` (as above) or leave one slot unused.
- **Modulo wrap-around.** Forgetting `% capacity` writes past the end of the array.
- **Monotonic deque: store indices**, so you can tell when the front has slid out of the window.
- **`deque` indexing in the middle is O(n).** Don't use a deque as a random-access array.
- **`deque.rotate(k)` direction:** positive k rotates **right** (the last items move to the front). Negative rotates left.
- **Priority ≠ FIFO.** If the order depends on importance, use a heap, not a queue.

## 9. Quick revision (cheat sheet)

- **Queue = FIFO:** enqueue at the back, dequeue at the front, both **O(1)**.
- **Deque** = O(1) at **both ends**. It can act as a stack or a queue.
- Python: **`collections.deque`**: `append`, `popleft`, `appendleft`, `pop`, `rotate`, `maxlen`. **Never** `list.pop(0)`.
- **Ring buffer:** fixed array + head + size, with `% capacity` wrap-around.
- **BFS** uses a queue → shortest path in unweighted graphs. Mark visited on enqueue.
- **Monotonic deque** → sliding window max/min in O(n).
- `deque(maxlen=k)` → keep the last k items.
- Thread or async producer/consumer → `queue.Queue` / `asyncio.Queue`. By priority → `heapq` (topic 23).
