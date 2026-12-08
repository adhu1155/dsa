# 02 · Amortized Analysis

> **Stage:** 01 Foundations · **Importance:** 🟡 Medium · **Prerequisites:** Big-O
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Amortized analysis** finds the **average cost per operation over a whole sequence of operations**, even when a few of those operations are very expensive.

- Some operations are occasionally slow (for example, resizing an array copies every element).
- Those slow operations are **rare**, and they "prepay" for many future cheap operations.
- Spread across the whole sequence, the cost per operation is small.

It is **not** the same as average-case analysis:

| | Average case | Amortized |
|---|---|---|
| Depends on | Random or typical inputs | Any sequence of operations, including the worst one |
| Guarantee | Probabilistic ("usually fast") | **Guaranteed** total cost for any n operations |
| Example | Hash map lookup O(1) average | `list.append` O(1) amortized |

"O(1) amortized" means **n operations cost O(n) total, guaranteed**, even though a single operation might cost O(n).

## 2. Real-life example (daily things)

### 📚 The growing bookshelf (dynamic array)

You buy a shelf that holds 4 books. Adding a book is quick: just put it on the shelf.
When the shelf is full, you buy a **shelf twice the size** and move all your books across. Moving them is slow.

- Books 1–4: quick.
- Book 5: move 4 books to an 8-slot shelf, then add it. Slow, once.
- Books 6–8: quick.
- Book 9: move 8 books to a 16-slot shelf. Slow, once.

After adding 16 books, you've moved 4 + 8 = 12 books in total, plus 16 quick placements. That's fewer than 2 "moves" per book on average. Because the shelf **doubles**, the slow moves get rarer and rarer.

Now suppose you only ever bought a shelf **one slot bigger**. You'd move every book, every time: 1 + 2 + 3 + … = O(n²) work. **Growing by a factor (geometric growth) is what makes it cheap.**

### 🧺 The laundry basket

Every day you drop clothes in the basket. That's cheap: O(1). Once a week you do one big wash, which is expensive.
Per day, your laundry cost is still small and steady. The big wash is "amortized" over the 7 cheap days.

### 💰 Saving coins (the accounting method)

Each time you add a book, you put **3 coins** in a jar: 1 pays for placing it now, and 2 are saved. When it's time to move to a bigger shelf, the jar already has enough coins to pay for moving every book. You **never go into debt**, so each book really costs a constant 3 coins.

## 3. How it works (internals)

There are three standard techniques. All of them prove the same kind of statement: *the total cost of n operations is at most some bound*.

### 1) Aggregate method

Add up the total cost of n operations and divide by n.

**Dynamic array with doubling**, starting at capacity 1 and doing n appends:
- Each append writes once: n writes.
- Resizes copy 1 + 2 + 4 + … + (largest power of 2 below n) < **2n** elements.
- Total < 3n, so the amortized cost per append is **O(1)**.

### 2) Accounting (banker's) method

Charge each operation a fixed "amortized cost". When the actual cost is less, store the difference as **credit**. Expensive operations spend saved credit. The proof works as long as the credit never goes negative.

Dynamic array: charge **3** per append.
- 1 pays for writing the new element.
- 1 is saved on that element to pay for copying it at the next resize.
- 1 is saved to pay for copying an *old* element that already spent its credit.

### 3) Potential method

Define a "potential energy" Φ for the data structure, such as `Φ = 2·size − capacity`.
Amortized cost = actual cost + ΔΦ. Cheap operations raise the potential; expensive ones release it. This is the formal version of the accounting method, and you'll mostly see it in textbooks.

### Why geometric growth matters

| Growth strategy | Total copying for n appends | Amortized per append |
|---|---|---|
| Add a constant `+k` slots | ~n²/(2k) | **O(n)** ❌ |
| Multiply by a factor `× r` (r > 1) | ~n · r/(r − 1) | **O(1)** ✅ |

**CPython's `list`** over-allocates by roughly **12.5%** (about ×1.125, plus a small constant), not ×2. Any factor greater than 1 still gives O(1) amortized. A smaller factor wastes less memory but resizes more often.

## 4. Operations & Complexity

| Data structure / operation | Worst single op | Amortized |
|---|---|---|
| Dynamic array `append` (Python `list.append`) | O(n) on resize | **O(1)** |
| Dynamic array `pop()` from end (with shrinking at ¼ full) | O(n) on shrink | **O(1)** |
| Hash map insert, including rehash on growth | O(n) on rehash | **O(1)** (also average-case over hashing) |
| Queue built from two stacks: `dequeue` | O(n) when transferring | **O(1)** |
| Stack with `multipop(k)` | O(k) | **O(1)** per operation |
| Binary counter `increment` | O(log n) bit flips | **O(1)** |
| Union-Find with path compression + union by rank | O(log n) | ~**O(α(n))**, effectively constant (topic 30) |
| Monotonic stack, each element pushed/popped once | O(n) for one step | **O(1)** per element (topic 07) |

## 5. When to use / When not to

**Use amortized reasoning when:**
- A data structure does **occasional bulk work**: resizing, rehashing, rebuilding, transferring.
- A loop contains an inner `while` that looks like O(n²), but **each element is processed at most once** overall (monotonic stacks, sliding windows).
- You're explaining why `list.append` or `dict` insertion is "O(1)".

**Be careful when:**
- You need a **hard latency guarantee for every single operation**: real-time systems, games at 60 FPS, trading systems. One O(n) resize could cause a visible pause. You might need pre-allocation or incremental resizing.
- Operations alternate in a way that defeats the analysis. For example, if an array **shrinks at ½ full** and grows when full, alternating push/pop at the boundary causes repeated O(n) resizes. That's why arrays shrink at **¼ full**.

## 6. Common patterns

1. **Geometric resizing.** Grow by a factor, never by a constant. Shrink at ¼ capacity, not ½.
2. **"Each element moves at most once/twice".** Count how many times each element is touched over the *entire* run, not per iteration.
   - Two-stack queue: each element is pushed to `in`, moved to `out` once, and popped once, so 3 operations per element.
   - Monotonic stack: each element is pushed once and popped at most once.
   - Sliding window: each index enters the window once and leaves once.
3. **Lazy rebuilding.** Let small inefficiencies pile up, then clean up in one batch, such as rehashing or compaction in databases (LSM trees, topic 45).
4. **Binary counter argument.** Bit `i` flips every 2ⁱ increments, so total flips < 2n.

## 7. Code template (Python)

```python
import sys


class DynamicArray:
    """Fixed-capacity storage that doubles when full. Counts copies to show amortized O(1)."""

    def __init__(self):
        self._capacity = 1
        self._size = 0
        self._data = [None] * self._capacity
        self.copies = 0                      # total elements copied during resizes

    def append(self, value):
        if self._size == self._capacity:     # full: expensive resize, O(n)
            self._resize(self._capacity * 2)
        self._data[self._size] = value       # cheap write, O(1)
        self._size += 1

    def _resize(self, new_capacity):
        new_data = [None] * new_capacity
        for i in range(self._size):
            new_data[i] = self._data[i]
            self.copies += 1
        self._data = new_data
        self._capacity = new_capacity

    def __getitem__(self, i):
        if not 0 <= i < self._size:
            raise IndexError(i)
        return self._data[i]

    def __len__(self):
        return self._size


class QueueWithTwoStacks:
    """Each element is moved from inbox to outbox at most once → O(1) amortized dequeue."""

    def __init__(self):
        self._inbox = []
        self._outbox = []

    def enqueue(self, x):                    # O(1)
        self._inbox.append(x)

    def dequeue(self):                       # O(n) worst, O(1) amortized
        if not self._outbox:
            while self._inbox:
                self._outbox.append(self._inbox.pop())
        return self._outbox.pop()


def increment(bits):
    """Binary counter stored least-significant bit first. Amortized O(1) flips."""
    i = 0
    while i < len(bits) and bits[i] == 1:
        bits[i] = 0
        i += 1
    if i == len(bits):
        bits.append(1)
    else:
        bits[i] = 1
    return i + 1                             # number of bits flipped


if __name__ == "__main__":
    # 1) Dynamic array: total copies stay below 2n
    arr = DynamicArray()
    n = 1_000
    for k in range(n):
        arr.append(k)
    print(f"{n} appends → {arr.copies} copies ({arr.copies / n:.2f} per append)")
    assert arr.copies < 2 * n

    # 2) Two-stack queue keeps FIFO order
    q = QueueWithTwoStacks()
    for k in range(5):
        q.enqueue(k)
    assert [q.dequeue() for _ in range(5)] == [0, 1, 2, 3, 4]

    # 3) Binary counter: total flips for n increments < 2n
    bits, flips = [], 0
    for _ in range(n):
        flips += increment(bits)
    assert flips < 2 * n

    # 4) See CPython's real list over-allocation (sizes jump occasionally)
    lst, last = [], sys.getsizeof([])
    for k in range(64):
        lst.append(k)
        size = sys.getsizeof(lst)
        if size != last:
            print(f"len={len(lst):>2} → resized to {size} bytes")
            last = size
```

## 8. Pitfalls & edge cases

- **Amortized ≠ average case.** Amortized is a *guarantee over any sequence*. Average case relies on input randomness. Don't mix them up in interviews.
- **"O(1) amortized" can still spike.** A single append can take O(n). That matters for latency-sensitive systems.
- **Additive growth kills it.** Growing by `+10` each time gives O(n) amortized per append.
- **Thrashing.** If you shrink at ½ full and grow at full, alternating push/pop at the boundary resizes every time. Shrink at ¼.
- **Pre-allocate when you know the size.** `[0] * n` is one allocation, while n appends cause about log n resizes. In Python the difference is small, but the idea matters in lower-level languages.
- **Persistence breaks amortization.** If you could "rewind" to the state just before an expensive operation and repeat it many times, the amortized bound no longer holds. That's an advanced but real issue with immutable data structures.

## 9. Quick revision (cheat sheet)

- Amortized = **total cost of n operations ÷ n**, guaranteed for **any** sequence.
- A few expensive operations are paid for by many cheap ones.
- Three methods: **aggregate** (sum it up), **accounting** (save credits), **potential** (energy function).
- Dynamic array doubling: copies < 2n, so `append` is **O(1) amortized**.
- **Geometric growth** → O(1) amortized. **Constant growth** → O(n) amortized.
- CPython list grows by about **12.5%**. Still geometric, still O(1) amortized.
- "Each element pushed/popped/moved **at most once**" → the whole loop is O(n), even with a nested `while`.
- Shrink at **¼** full to avoid thrashing.
