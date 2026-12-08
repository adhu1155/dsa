# 45 · Skip Lists / LSM Trees

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟢 Low · **Prerequisites:** Linked Lists, Binary Search, Sorting
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

Two structures that often appear together inside modern databases (Redis, LevelDB, RocksDB, Cassandra).

### Skip list

A **sorted linked list with express lanes**. Level 0 is an ordinary sorted linked list of every element. Each higher level holds a random subset (about half) of the level below, and acts as a shortcut.

```
Level 3:  HEAD ─────────────────────────────→ 50 ─────────────────→ NIL
Level 2:  HEAD ──────────→ 20 ──────────────→ 50 ─────────────────→ NIL
Level 1:  HEAD ──→ 10 ──→ 20 ──────→ 35 ───→ 50 ──────→ 70 ──────→ NIL
Level 0:  HEAD ──→ 10 ──→ 20 ──→ 30 → 35 ──→ 50 ──→ 60 → 70 ──→ 80 → NIL

search(60): L3: 50 < 60 → move to 50, next is NIL → down
            L2: from 50, NIL → down    L1: 70 > 60 → down    L0: 60 ✓
```

Search, insert and delete are **O(log n) expected**, like a balanced BST, but with **no rotations**: balance comes from coin flips. It's simple to implement and works well with concurrency. Redis uses a skip list for its sorted sets (`ZADD`, `ZRANGE`).

### LSM tree (Log-Structured Merge tree)

A storage design for **write-heavy** workloads. Instead of updating data in place on disk (as a B-tree does), it:
1. Writes each change to an append-only **log** (WAL) for durability, and to an in-memory sorted table, the **memtable** (often a skip list).
2. When the memtable is full, flushes it to disk as an immutable, sorted file: an **SSTable** (Sorted String Table).
3. In the background, **compacts**: merges SSTables (like merge sort), discarding overwritten and deleted values.

Writes become **sequential** (fast on any disk). The cost is paid on reads, which may check several files; Bloom filters (topic 44) make that cheap.

## 2. Real-life example (daily things)

**Skip list = local train vs fast train.** Mumbai's local trains stop at every station (level 0). The fast trains stop only at major stations (level 1). Express services stop at even fewer (level 2). To reach a small station, take the express as far as possible without overshooting, switch to the fast train, then the local for the last few stops. You skip most stations, but never miss your stop.

**Skip list = a book's chapter and section headings.** To find page 347, glance at chapter starts (top level), then section starts inside the right chapter, then flip pages. Each level narrows it down by about half.

**LSM tree = a shopkeeper's daily notebook.** During the busy day, the shopkeeper doesn't update the big master ledger for every sale (slow: find the page, erase, rewrite). They jot each sale quickly in a **notebook** (the memtable + log). At closing time, they write the day's sorted entries as a new page bundle (an SSTable). Every weekend, they **merge** the week's bundles into the master ledger, crossing out returned items (compaction). Writing is always fast. Looking something up means checking today's notebook first, then the recent bundles, then the ledger.

**LSM tree = your phone's photo backup queue.** New photos are dumped quickly into an upload queue (sequential writes). Later, the app organises them into albums and removes duplicates (compaction).

## 3. How it works (internals)

### Skip list

**Node:** a key, a value, and an array `forward[0..level]` of next pointers, one per level it appears on.

**Search(x):** start at the top level of HEAD. On each level, move right while the next key is < x. Then drop down one level. At level 0, the next node is x if it exists.

**Insert(x):**
1. Search as above, recording in `update[i]` the last node visited on each level (where the new node must be spliced in).
2. Pick a random level: start at 0 and keep flipping a coin (p = ½). Each heads adds a level (capped at MAX_LEVEL).
3. For each level 0..lvl, splice it in: `new.forward[i] = update[i].forward[i]`, then `update[i].forward[i] = new`.

**Delete(x):** the same search with `update[]`, then unlink x on every level it appears on.

**Why O(log n):** a node reaches level i with probability 1/2ⁱ, so there are ~log₂ n levels. On each level, you move right about 2 steps on average before dropping down.

| | Skip list | Balanced BST (red-black) |
|---|---|---|
| Search / insert / delete | O(log n) **expected** | O(log n) **worst case** |
| Rebalancing | None (randomness) | Rotations + recolouring |
| Code size | ~50 lines | ~200+ lines |
| Range scans | Walk level 0 | In-order traversal |
| Concurrency | Easier (lock-free versions exist) | Harder |

### LSM tree

```
            write(k, v)
                │
     ┌──────────▼──────────┐        ┌────────────┐
     │ WAL (append-only)   │        │  memtable  │  ← sorted, in RAM (skip list / tree)
     └─────────────────────┘        └─────┬──────┘
                                          │ full → flush (one sorted sequential write)
  Disk:   L0: [SST] [SST] [SST]            ▼
          L1: [   SST   ][   SST   ]       ← compaction merges files, drops old versions
          L2: [  SST  ][  SST  ][  SST  ][  SST  ]   (each level ~10× bigger)
```

- **Write:** append to the WAL, insert into the memtable. O(log n) in RAM, with **no random disk I/O**.
- **Read(k):** check the memtable → then SSTables from **newest to oldest**. The first hit wins (the newest version). Each SSTable has a **Bloom filter** (skip files that surely lack k) and a sparse index (binary search to the right block).
- **Delete(k):** write a **tombstone** marker. Compaction removes it (and the older values) later.
- **Compaction:** k-way merge of sorted files (the merge step of merge sort, topic 15, or the heap merge of topic 23). Keep only the newest version of each key.

**Amplification trade-offs:**

| | B+ tree (topic 43) | LSM tree |
|---|---|---|
| Write pattern | Random in-place page updates | **Sequential** appends + background merges |
| Write throughput | Good | **Excellent** |
| Point reads | **1 tree walk** | Memtable + several files (Bloom filters help) |
| Range reads | Excellent (linked leaves) | Merge across levels |
| Write amplification | Moderate | Data rewritten during compaction |
| Space | Pages part-empty after splits | Old versions until compaction |
| Used in | MySQL InnoDB, PostgreSQL, SQLite | LevelDB, RocksDB, Cassandra, HBase, ScyllaDB |

## 4. Operations & Complexity

**Skip list** (n elements, p = ½):

| Operation | Expected | Worst case |
|---|---|---|
| Search | O(log n) | O(n) (astronomically unlikely) |
| Insert / delete | O(log n) | O(n) |
| Range scan of k items | O(log n + k) | |
| Space | O(n) (about 2n pointers on average) | |

**LSM tree** (N total entries, memtable of size M, size ratio T between levels):

| Operation | Cost |
|---|---|
| Write | O(log M) in RAM, plus amortised sequential disk I/O |
| Point read | O(number of levels) file probes, ~1 disk read with Bloom filters |
| Range read | Merge iterators across the memtable and every level |
| Levels | O(log_T(N / M)) |
| Delete | A write (tombstone) |

## 5. When to use / When not to

✅ **Skip list when:**
- You need an **ordered map/set in memory** with simple code: rank queries, range queries, leaderboards (Redis sorted sets).
- **Concurrent** access matters (lock-free skip lists are much simpler than lock-free balanced trees).
- In an interview: "design a leaderboard / sorted set" or LeetCode 1206.

✅ **LSM tree when:**
- The workload is **write-heavy**: logs, metrics, time series, messaging, IoT, event streams.
- Writes arrive faster than random disk updates can keep up with.
- You can tolerate slightly slower reads (and tune them with Bloom filters and caching).

❌ **Avoid:**
- A skip list when you need **guaranteed worst-case** time: use a balanced tree.
- An LSM tree for **read-heavy** workloads with many point lookups and in-place updates. A B+ tree (topic 43) is simpler and faster to read.
- Either one in Python coding interviews, unless asked: `sortedcontainers.SortedList` or `bisect` on a list usually does the job.

## 6. Common patterns

| Question / problem | Key idea |
|---|---|
| **Design Skiplist** (LC 1206) | Levels of linked lists + random level + `update[]` array |
| **Leaderboard / sorted set** | Skip list (Redis) or a balanced tree: rank, top-k, score ranges |
| **"Why is Cassandra/RocksDB fast at writes?"** | Memtable + WAL + sequential SSTable flushes, no in-place updates |
| **"How does an LSM tree read a key?"** | Memtable → newest to oldest SSTables, Bloom filter + sparse index per file |
| **"What is compaction?"** | K-way merge of sorted files, keep the newest version, drop tombstones |
| **K-way merge** (coding analogue) | Heap of the heads of k sorted lists, exactly what compaction does |
| **Merge sorted runs** | The merge step from merge sort |

LeetCode analogues: 1206 Design Skiplist, 23 Merge k Sorted Lists (compaction), 88 Merge Sorted Array, 981 Time Based Key-Value Store (versioned values like an LSM's newest-wins rule).

## 7. Code template (Python)

```python
import heapq
import random


# ---------- 1. Skip list (LC 1206 style) ----------
class SkipNode:
    __slots__ = ("key", "forward")

    def __init__(self, key, level):
        self.key = key
        self.forward = [None] * (level + 1)


class SkipList:
    MAX_LEVEL = 16
    P = 0.5

    def __init__(self, seed=None):
        self.head = SkipNode(float("-inf"), self.MAX_LEVEL)
        self.level = 0                                   # highest level in use
        self.rng = random.Random(seed)

    def _random_level(self):
        lvl = 0
        while self.rng.random() < self.P and lvl < self.MAX_LEVEL:
            lvl += 1                                     # coin flip: heads → one level up
        return lvl

    def search(self, key):
        node = self.head
        for i in range(self.level, -1, -1):              # top level down
            while node.forward[i] and node.forward[i].key < key:
                node = node.forward[i]                   # move right on this level
        node = node.forward[0]
        return node is not None and node.key == key

    def add(self, key):
        update = [self.head] * (self.MAX_LEVEL + 1)
        node = self.head
        for i in range(self.level, -1, -1):
            while node.forward[i] and node.forward[i].key < key:
                node = node.forward[i]
            update[i] = node                             # last node before key on level i
        lvl = self._random_level()
        self.level = max(self.level, lvl)
        new = SkipNode(key, lvl)
        for i in range(lvl + 1):                         # splice in on each level
            new.forward[i] = update[i].forward[i]
            update[i].forward[i] = new

    def erase(self, key):
        update = [None] * (self.MAX_LEVEL + 1)
        node = self.head
        for i in range(self.level, -1, -1):
            while node.forward[i] and node.forward[i].key < key:
                node = node.forward[i]
            update[i] = node
        target = node.forward[0]
        if target is None or target.key != key:
            return False
        for i in range(len(target.forward)):             # unlink on every level it's on
            if update[i].forward[i] is target:
                update[i].forward[i] = target.forward[i]
        while self.level > 0 and self.head.forward[self.level] is None:
            self.level -= 1
        return True

    def to_list(self):
        out, node = [], self.head.forward[0]
        while node:
            out.append(node.key)
            node = node.forward[0]
        return out


# ---------- 2. A toy LSM tree ----------
TOMBSTONE = object()


class ToyLSM:
    def __init__(self, memtable_limit=4):
        self.memtable = {}                               # real systems: a skip list / sorted tree
        self.sstables = []                               # newest LAST; each = sorted list of (key, value)
        self.limit = memtable_limit
        self.wal = []                                    # append-only log (durability)

    def put(self, key, value):
        self.wal.append((key, value))
        self.memtable[key] = value
        if len(self.memtable) >= self.limit:
            self._flush()

    def delete(self, key):
        self.put(key, TOMBSTONE)                         # deletes are writes too

    def _flush(self):
        self.sstables.append(sorted(self.memtable.items()))   # one sorted sequential write
        self.memtable = {}
        self.wal = []

    def get(self, key):
        if key in self.memtable:
            value = self.memtable[key]
            return None if value is TOMBSTONE else value
        for table in reversed(self.sstables):            # newest → oldest, first hit wins
            keys = [k for k, _ in table]
            lo, hi = 0, len(keys)
            while lo < hi:                               # binary search inside the sorted file
                mid = (lo + hi) // 2
                if keys[mid] < key:
                    lo = mid + 1
                else:
                    hi = mid
            if lo < len(keys) and keys[lo] == key:
                value = table[lo][1]
                return None if value is TOMBSTONE else value
        return None

    def compact(self):
        """K-way merge of all SSTables; newest version wins, tombstones dropped."""
        heap = []
        for age, table in enumerate(self.sstables):      # higher age = newer
            if table:
                heapq.heappush(heap, (table[0][0], -age, 0, age))
        merged, last_key = [], object()
        while heap:
            key, neg_age, idx, age = heapq.heappop(heap)
            if key != last_key:                          # first time we see key = newest version
                value = self.sstables[age][idx][1]
                if value is not TOMBSTONE:
                    merged.append((key, value))
                last_key = key
            if idx + 1 < len(self.sstables[age]):
                nxt = self.sstables[age][idx + 1][0]
                heapq.heappush(heap, (nxt, neg_age, idx + 1, age))
        self.sstables = [merged]


if __name__ == "__main__":
    sl = SkipList(seed=42)
    for x in [30, 10, 50, 20, 70, 35, 60, 80]:
        sl.add(x)
    assert sl.to_list() == [10, 20, 30, 35, 50, 60, 70, 80]
    assert sl.search(35) and not sl.search(40)
    assert sl.erase(35) and not sl.erase(35) and not sl.search(35)
    sl.add(20)                                           # duplicates allowed (LC 1206)
    assert sl.to_list() == [10, 20, 20, 30, 50, 60, 70, 80]

    big = SkipList(seed=1)
    nums = random.Random(3).sample(range(100_000), 5_000)
    for x in nums:
        big.add(x)
    assert big.to_list() == sorted(nums) and big.level <= 16

    db = ToyLSM(memtable_limit=3)
    for i, name in enumerate(["asha", "ben", "chetan", "divya", "esha", "farhan", "gita"]):
        db.put(name, i)
    assert len(db.sstables) == 2 and db.get("ben") == 1 and db.get("gita") == 6
    db.put("ben", 100)                                   # newer version in the memtable
    db.delete("chetan")                                  # memtable hits 3 → flushed as SST #3
    assert len(db.sstables) == 3
    assert db.get("ben") == 100 and db.get("chetan") is None
    db.put("hari", 7)                                    # stays in the memtable
    db.compact()
    assert len(db.sstables) == 1
    assert dict(db.sstables[0]) == {"asha": 0, "ben": 100, "divya": 3, "esha": 4,
                                    "farhan": 5, "gita": 6}   # old ben + chetan gone
    assert db.get("hari") == 7 and db.get("chetan") is None
    print("all skip list / LSM tree examples passed")
```

## 8. Pitfalls & edge cases

**Skip list**
- **Forgetting the `update[]` array.** Without remembering the last node on each level, you can't splice the new node in on the upper levels.
- **Not capping the level.** Always limit it (MAX_LEVEL ≈ log₂ of the maximum n, e.g. 16–32).
- **Lowering `self.level` after deletes** keeps searches efficient. Forgetting it is harmless, but wasteful.
- **Duplicates.** Decide whether they're allowed (LC 1206 allows them). Then `erase` removes only one copy.
- **Expected, not worst case.** With a fixed seed or a bad RNG, behaviour can be skewed. Interviewers like hearing "O(log n) expected".

**LSM tree**
- **Reading oldest-first.** Always search newest → oldest. Otherwise you return stale values.
- **Deleting by removing from the memtable only.** An older SSTable still has the key. You must write a **tombstone**.
- **Dropping tombstones too early** in a partial compaction can "resurrect" older values in levels that weren't merged. Only drop a tombstone when no older level can still contain the key.
- **No WAL.** The memtable is in RAM. Without a log, a crash loses recent writes.
- **Read amplification.** Without Bloom filters and compaction, reads must probe many files.

## 9. Quick revision (cheat sheet)

```
Skip list: sorted linked list + random express lanes (coin flips, p = ½)
  search: go right while next < key, then down; O(log n) expected
  insert: record update[i] per level, random level, splice on levels 0..lvl
  no rotations, easy concurrency, Redis sorted sets, LC 1206

LSM tree: write-optimised storage
  write → WAL (append) + memtable (sorted, RAM) → flush → immutable sorted SSTable
  read  → memtable, then SSTables NEWEST → OLDEST (Bloom filter + sparse index each)
  delete → tombstone · compaction = k-way merge, newest wins, drop dead data
  LevelDB, RocksDB, Cassandra, HBase
B+ tree: read-friendly, in-place updates · LSM: write-friendly, sequential I/O
```
