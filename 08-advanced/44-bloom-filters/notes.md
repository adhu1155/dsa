# 44 · Bloom Filters

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium · **Prerequisites:** Hash Maps, Bit Manipulation
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **Bloom filter** is a tiny, probabilistic set. It answers "**have I seen this item before?**" with one of two replies:

- **"Definitely not"**: always correct.
- **"Probably yes"**: usually correct, but occasionally wrong (a **false positive**).

It **never gives false negatives**. If it says "no", the item was never added.

```
Bit array (m = 12), k = 3 hash functions

add("cat"):  h1=2, h2=7, h3=9      →  0 0 1 0 0 0 0 1 0 1 0 0
add("dog"):  h1=4, h2=7, h3=11     →  0 0 1 0 1 0 0 1 0 1 0 1

check("cow"): h1=2, h2=4, h3=11    →  all three bits are 1 → "probably yes"  (FALSE POSITIVE!)
check("fox"): h1=3, ...            →  bit 3 is 0 → "definitely not"
```

Why use something that can be wrong? Because it's **tiny**: about **10 bits per item** gives a ~1% false-positive rate, regardless of how big each item is. Storing 100 million URLs in a hash set takes gigabytes; a Bloom filter for them takes ~120 MB. It's used as a cheap **pre-check** before an expensive lookup (disk, network, database).

## 2. Real-life example (daily things)

**The guest list bouncer with a fuzzy memory.** A bouncer can't remember every guest's full name, only a few features: "starts with A, wears glasses, tall". If someone matches **none** of the remembered features, they're definitely not on the list: rejected instantly. If they match, the bouncer says "probably on the list" and checks the real list (slow) to be sure. Occasionally a stranger happens to match every feature (a false positive), but a real guest is never wrongly turned away.

**"Username already taken?"** When you type a username on a signup page, the site can check a Bloom filter instantly. "Definitely available" needs no database query. Only "maybe taken" goes to the database.

**Chrome's (former) malicious-URL check.** Browsers used to keep a compact filter of known-bad URLs locally. Most URLs got "definitely not malicious" instantly, offline. Only a "maybe" triggered a network check with Google's servers.

**Avoiding pointless trips to the storeroom (databases).** Databases like Cassandra, HBase and RocksDB (LSM trees, topic 45) keep a Bloom filter per data file. Before reading a file from disk to look for a key, they ask its filter. "Definitely not here" skips the disk read entirely. That saves huge numbers of reads.

**A news feed's "don't recommend what you've already seen."** A filter of articles a user has already read lets the recommender skip them cheaply. A rare false positive just hides one article you hadn't read, which is harmless.

## 3. How it works (internals)

**Parts:** a bit array of size **m** (all 0 at first) and **k** independent hash functions, each mapping an item to a position 0..m−1.

- **add(x):** set the k bits `h₁(x), …, h_k(x)` to 1.
- **might_contain(x):** if **any** of the k bits is 0 → **definitely not**. If all are 1 → **probably yes**.

**Why there are no false negatives:** adding x sets its bits, and bits are never turned off, so checking x later always finds them all set.

**Why false positives happen:** other items' bits may happen to cover all k positions of x.

**Why you can't delete:** clearing x's bits may also clear bits that other items share, which would create false negatives. (A **counting Bloom filter** stores small counters instead of bits to allow deletion, at about 4× the space.)

### The maths (just the useful parts)

With n items inserted, m bits and k hash functions:

```
false-positive rate      p ≈ (1 − e^(−k·n/m))^k
best number of hashes    k = (m / n) · ln 2  ≈ 0.7 · (m / n)
bits needed for rate p   m = −n · ln p / (ln 2)²  ≈ 1.44 · n · log₂(1/p)
```

| Bits per item (m/n) | Best k | False-positive rate |
|---|---|---|
| 5 | 3–4 | ~9% |
| 8 | 5–6 | ~2% |
| **10** | **7** | **~1%** |
| 15 | 10 | ~0.1% |
| 20 | 14 | ~0.007% |

**Rule of thumb: ~10 bits per item → 1%. Every extra ~4.8 bits per item cuts the rate by 10×.**

**Getting k hash functions cheaply:** compute two hashes h₁, h₂ once, and use `gᵢ(x) = (h₁ + i·h₂) mod m` for i = 0..k−1 (the Kirsch–Mitzenmacher trick). It works as well as k independent hashes in practice.

**Overfilling:** the rate is only guaranteed for the n you designed for. Insert 3× more items and the filter fills with 1s, and the false-positive rate shoots up. Size it for the expected n, or use a scalable Bloom filter (a chain of filters).

## 4. Operations & Complexity

| Operation | Time | Space |
|---|---|---|
| add(x) | O(k) | – |
| might_contain(x) | O(k) | – |
| delete(x) | ❌ not supported (counting Bloom filter: O(k)) | – |
| Whole structure | – | **m bits ≈ 1.44 · n · log₂(1/p)**, independent of item size |
| Union of two filters (same m, k, hashes) | O(m / 64) bitwise OR | – |

| Structure | Exact? | Space for 10⁸ URLs (~50 bytes each) | Delete? |
|---|---|---|---|
| Hash set | ✅ Exact | ~5+ GB (keys + overhead) | ✅ |
| **Bloom filter, 1%** | False positives only | **~120 MB** | ❌ |
| Counting Bloom filter | False positives only | ~480 MB | ✅ |
| Cuckoo filter | False positives only | Similar to Bloom | ✅ |

## 5. When to use / When not to

✅ **Use a Bloom filter when:**
- The real lookup is **expensive** (disk, network, DB), and most queries are for items that **don't exist**.
- Memory is tight and the set is huge (millions to billions of items).
- A **false positive is acceptable** because it only costs an extra real check (or hides one harmless item).
- Examples: skipping disk reads in LSM trees, CDN "seen this URL twice?" caching rules, web crawlers' "already visited?", spell-check pre-filters, username availability, distributed joins.

❌ **Don't use one when:**
- You need **exact** answers with no follow-up check (bank balances, permissions).
- You need to **delete** items (use a counting Bloom filter or a cuckoo filter).
- You need to **list** or **retrieve** the items. A Bloom filter stores no items, only bits.
- The set is small enough to fit in a normal hash set comfortably.

## 6. Common patterns

| Use case | How the filter is used |
|---|---|
| **LSM-tree databases** (RocksDB, Cassandra, HBase, LevelDB) | One filter per SSTable. "Definitely not" skips a disk read |
| **Web crawler** | "Have I visited this URL?" A false positive skips one page, which is acceptable |
| **CDN one-hit-wonder filter** | Cache an object only on its 2nd request: the filter remembers the 1st |
| **Username / email availability** | Instant "available" for most names, DB check on "maybe" |
| **Malicious URL / password breach checks** | Local filter of bad items, server check on "maybe" |
| **Distributed join** | Send a filter of one table's keys to the other node to drop non-matches early |
| **Interview design questions** | "Design a URL shortener / crawler / cache": mention Bloom filters for existence checks |

## 7. Code template (Python)

```python
import hashlib
import math


class BloomFilter:
    def __init__(self, expected_items, fp_rate=0.01):
        n, p = expected_items, fp_rate
        self.m = max(8, math.ceil(-n * math.log(p) / (math.log(2) ** 2)))   # bits
        self.k = max(1, round(self.m / n * math.log(2)))                    # hash count
        self.bits = bytearray((self.m + 7) // 8)
        self.count = 0

    def _positions(self, item):
        digest = hashlib.sha256(str(item).encode()).digest()
        h1 = int.from_bytes(digest[:8], "big")
        h2 = int.from_bytes(digest[8:16], "big") | 1      # odd → cycles through positions
        return [(h1 + i * h2) % self.m for i in range(self.k)]   # Kirsch–Mitzenmacher

    def add(self, item):
        for pos in self._positions(item):
            self.bits[pos >> 3] |= 1 << (pos & 7)
        self.count += 1

    def __contains__(self, item):                        # "probably yes" / "definitely not"
        return all(self.bits[pos >> 3] & (1 << (pos & 7)) for pos in self._positions(item))

    def estimated_fp_rate(self):
        return (1 - math.exp(-self.k * self.count / self.m)) ** self.k


class CountingBloomFilter:
    """Counters instead of bits → supports remove()."""

    def __init__(self, m, k):
        self.m, self.k = m, k
        self.counts = [0] * m

    def _positions(self, item):
        digest = hashlib.sha256(str(item).encode()).digest()
        h1 = int.from_bytes(digest[:8], "big")
        h2 = int.from_bytes(digest[8:16], "big") | 1
        return [(h1 + i * h2) % self.m for i in range(self.k)]

    def add(self, item):
        for pos in self._positions(item):
            self.counts[pos] += 1

    def remove(self, item):                              # only remove items that were added!
        if item in self:
            for pos in self._positions(item):
                self.counts[pos] -= 1

    def __contains__(self, item):
        return all(self.counts[pos] > 0 for pos in self._positions(item))


def optimal_parameters(n, p):
    m = math.ceil(-n * math.log(p) / (math.log(2) ** 2))
    k = round(m / n * math.log(2))
    return m, k


if __name__ == "__main__":
    bf = BloomFilter(expected_items=10_000, fp_rate=0.01)
    assert 90_000 < bf.m < 100_000 and bf.k == 7            # ≈ 9.6 bits/item, 7 hashes
    words = [f"user{i}" for i in range(10_000)]
    for w in words:
        bf.add(w)
    assert all(w in bf for w in words)                        # NO false negatives, ever

    others = [f"stranger{i}" for i in range(20_000)]
    fp = sum(o in bf for o in others) / len(others)
    assert fp < 0.02                                           # ≈ 1% as designed
    assert abs(bf.estimated_fp_rate() - 0.01) < 0.003

    overfull = BloomFilter(expected_items=1_000, fp_rate=0.01)
    for w in words:                                            # 10× more items than planned
        overfull.add(w)
    assert sum(o in overfull for o in others) / len(others) > 0.5   # rate explodes

    cbf = CountingBloomFilter(m=2_000, k=5)
    cbf.add("apple"); cbf.add("banana")
    assert "apple" in cbf and "banana" in cbf
    cbf.remove("apple")
    assert "apple" not in cbf and "banana" in cbf

    assert optimal_parameters(1_000_000, 0.01) == (9585059, 7)
    print("all Bloom filter examples passed")
```

## 8. Pitfalls & edge cases

- **Treating "probably yes" as "yes".** Always confirm with the real data source when correctness matters.
- **Deleting by clearing bits.** That causes false negatives for other items. Use a counting Bloom filter or a cuckoo filter if you need removal.
- **Overfilling.** Inserting more than the designed n makes the false-positive rate climb fast. Monitor the count, or rebuild/scale.
- **Too many or too few hash functions.** k far from `0.7 · m/n` raises the error rate. More hashes isn't always better.
- **Weak or correlated hashes.** Python's built-in `hash()` is randomised per process for strings (so it's unusable for persisted filters) and is weak for this purpose. Use a stable hash (SHA-256, MurmurHash, xxHash) and derive k positions from two values.
- **Counting filter: removing an item that was never added** decrements other items' counters, which can cause false negatives. Only remove items you know were inserted.
- **Counter overflow** in counting filters with small (4-bit) counters under heavy load.
- **Merging filters** only works if they share m, k and the same hash functions.
- **Bloom filters store nothing retrievable.** You can't list items or count exactly.

## 9. Quick revision (cheat sheet)

```
Bloom filter = m-bit array + k hashes
add: set k bits · check: any bit 0 → DEFINITELY NOT; all 1 → PROBABLY YES
False positives possible, false negatives NEVER, no delete (counting BF / cuckoo for that)

p ≈ (1 - e^(-kn/m))^k
best k = 0.7 · m/n
m = 1.44 · n · log2(1/p)  → ~10 bits/item ≈ 1%, +4.8 bits/item → 10× fewer FPs
k hashes from two: g_i = h1 + i·h2 (mod m)

Use as a cheap pre-check before an expensive lookup (disk/network/DB):
LSM trees (RocksDB, Cassandra), crawlers, CDN caching, username checks
```
