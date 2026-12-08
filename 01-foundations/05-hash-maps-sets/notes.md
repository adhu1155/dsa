# 05 · Hash Maps / Hash Sets

> **Stage:** 01 Foundations · **Importance:** 🔴 Critical · **Prerequisites:** Arrays, Big-O
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **hash map** (Python `dict`) stores **key → value** pairs and finds a value by its key in **O(1) average time**.
A **hash set** (Python `set`) stores **unique keys only** and answers "is X in here?" in **O(1) average time**.

Both work by running the key through a **hash function**, which turns it into a number. That number decides **which slot (bucket) of an internal array** the item lives in. So instead of searching, you **compute** where the item is.

The hash map is arguably the most important tool for turning a slow O(n²) solution into a fast O(n) one.

## 2. Real-life example (daily things)

### 🧥 The coat-check counter

At a theatre, you hand over your coat and get **ticket #47**. When you come back, the attendant doesn't search every hook. They go **straight to hook #47**.
- **Key** = your ticket. **Value** = your coat.
- **Hash function** = the rule that turns your ticket into a hook number.
- **O(1) lookup** = walking straight to the right hook, however many coats there are.

Now imagine the rule is "hook number = last digit of your ticket". Tickets #47 and #17 both map to hook 7: that's a **collision**. The attendant hangs both coats on hook 7 and checks the ticket tag on each. That's **chaining**. If too many coats pile onto the same hooks, things slow down, so the theatre adds more hooks and re-hangs every coat. That's **resizing / rehashing**.

### 📬 Apartment mailboxes

In an apartment building, the postman doesn't search every mailbox for yours. Your **flat number** tells them exactly which box to open. **Flat number → mailbox contents** is a key → value lookup, and going straight to the box is the O(1) step.
If the building used the rule "box = last digit of the flat number", flats 104 and 204 would share box 4. That's another collision, and both families' letters go in the same box, so they have to check the name on each letter.

### 🎉 The party guest list (hash set)

A bouncer has a guest list. All they need to know is **"Is this person on the list?"** Yes or no. No extra value is attached to each name, so that's a **set**. And each name appears only once: sets hold **unique** items.

### 🗳️ Counting votes (frequency map)

Tallying votes on a whiteboard: each time a name is called, add a mark next to it. `votes[name] += 1` is the **frequency counting** pattern.

## 3. How it works (internals)

### Step by step

```
key "apple"
   │  hash("apple") → 8413...901 (a big integer)
   ▼
index = hash % capacity        → e.g. 5
   ▼
buckets: [ _ | _ | _ | _ | _ | ("apple", 3) | _ | _ ]
                                 ▲ stored at slot 5
```

1. **Hash:** convert the key to an integer. The same key must **always** give the same hash.
2. **Map to a slot:** `index = hash % capacity` (or a bitmask when the capacity is a power of 2).
3. **Handle collisions:** two keys can land in the same slot.
4. **Compare:** confirm the match with `==`, because different keys can share a hash.

### Collision handling

| Strategy | How | Used by |
|---|---|---|
| **Separate chaining** | Each slot holds a small list of (key, value) pairs | Java `HashMap` (switches long chains to trees) |
| **Open addressing** | On collision, probe other slots in a fixed sequence until an empty one is found | **CPython `dict` / `set`** (perturbed probing) |

### Load factor and resizing

- **Load factor** = items ÷ slots. As it rises, collisions rise and lookups slow down.
- When it crosses a threshold (CPython dict: about **⅔ full**), the table **grows** and every key is re-inserted (rehashed). That costs O(n), but it's rare, so inserts are **O(1) amortized** (topic 02).

### Why "O(1) average, O(n) worst"

With a good hash function, keys spread evenly, so each slot has about 1 item. In the **worst case** (a bad hash function, or deliberately crafted keys), every key collides into one chain or probe sequence, and a lookup becomes O(n). Python randomises string hashes on each run (`PYTHONHASHSEED`) to defend against this kind of attack.

### Python specifics

- **Keys must be hashable**, which in practice means immutable: `int`, `str`, `tuple` (of hashables) and `frozenset` work. `list`, `dict` and `set` don't.
- If you define `__eq__` on a class, you must also define a consistent `__hash__`. Objects that are equal **must** have equal hashes.
- Since Python 3.7, `dict` **preserves insertion order**. `set` does **not** guarantee any order.
- Useful tools: `collections.Counter` (counting), `defaultdict` (auto-create missing values), `OrderedDict` (has `move_to_end`, handy for an LRU cache).

## 4. Operations & Complexity

| Operation | Python | Average | Worst |
|---|---|---|---|
| Insert / update | `d[k] = v`, `s.add(x)` | O(1) | O(n) |
| Lookup | `d[k]`, `d.get(k)` | O(1) | O(n) |
| Membership | `k in d`, `x in s` | O(1) | O(n) |
| Delete | `del d[k]`, `d.pop(k)`, `s.discard(x)` | O(1) | O(n) |
| Length | `len(d)` | O(1) | O(1) |
| Iterate | `for k, v in d.items()` | O(n) | O(n) |
| Copy | `d.copy()`, `set(s)` | O(n) | O(n) |
| Union | `a \| b` | O(len(a) + len(b)) | |
| Intersection | `a & b` | O(min(len(a), len(b))) | |
| Difference | `a - b` | O(len(a)) | |
| Build from a list | `set(lst)`, `Counter(lst)` | O(n) | |
| Top k from Counter | `Counter.most_common(k)` | O(n log k) | |

**Space:** O(n). Hash tables keep spare empty slots, so they use more memory than a plain list.

## 5. When to use / When not to

**Use a hash map / set when:**
- You need **fast lookup by key** or fast **membership checks**.
- You're **counting** things (word frequencies, character counts, votes).
- You need to **remove duplicates** or track "seen" items.
- You want to **group** items by some property (anagrams, by category).
- You're **caching** results (memoization, topic 38) or mapping IDs to objects.
- The brute force has a nested loop that **searches** for something. A map usually removes the inner loop.

**Don't use one when:**
- You need items in **sorted order** or **range queries** ("all keys between 10 and 20") → sort, use `bisect`, or a BST (topic 21).
- You need the **min or max** repeatedly → heap (topic 23).
- Keys are small dense integers `0..n` → a plain **list indexed by key** is faster and smaller.
- Memory is very tight → hash tables carry overhead.
- You need **guaranteed** worst-case O(log n) → a balanced tree.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Complement lookup** | Store what you've seen; for each x, check whether `target - x` was seen | Two Sum |
| **Seen set** | Detect duplicates or cycles | Contains Duplicate, Happy Number |
| **Frequency count** | `Counter` / `d[x] = d.get(x, 0) + 1` | Valid Anagram, Ransom Note, Top K Frequent |
| **Group by key** | `defaultdict(list)` keyed by a canonical form | Group Anagrams |
| **Bijection / two maps** | Map a→b **and** b→a to ensure one-to-one | Isomorphic Strings, Word Pattern |
| **Set as fast lookup for sequences** | Only start counting at the sequence's start (`x - 1 not in s`) | Longest Consecutive Sequence |
| **Bucket by frequency** | Index a list by count to avoid sorting | Top K Frequent Elements (O(n)) |
| **Composite keys** | Use tuples as keys: `(row, col)`, `(box, digit)` | Valid Sudoku |
| **Map + array combo** | The map stores value → index in an array for O(1) delete | Insert Delete GetRandom O(1) |
| **Prefix sum + map** | Count subarrays with a target sum (comes in topic 11) | Subarray Sum Equals K |

## 7. Code template (Python)

```python
from collections import Counter, defaultdict


# ---------- A tiny hash map from scratch (separate chaining) ----------
class MyHashMap:
    def __init__(self, capacity=8):
        self._buckets = [[] for _ in range(capacity)]
        self._size = 0

    def _bucket(self, key):
        return self._buckets[hash(key) % len(self._buckets)]

    def put(self, key, value):
        bucket = self._bucket(key)
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)        # update existing
                return
        bucket.append((key, value))
        self._size += 1
        if self._size > 0.75 * len(self._buckets):
            self._resize()                      # keep the load factor low

    def get(self, key, default=None):
        for k, v in self._bucket(key):
            if k == key:
                return v
        return default

    def remove(self, key):
        bucket = self._bucket(key)
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket.pop(i)
                self._size -= 1
                return

    def _resize(self):
        old = self._buckets
        self._buckets = [[] for _ in range(len(old) * 2)]
        self._size = 0
        for bucket in old:
            for k, v in bucket:
                self.put(k, v)                  # rehash into the bigger table


# ---------- Pattern: complement lookup ----------
def two_sum(nums, target):
    seen = {}                                   # value → index
    for i, x in enumerate(nums):
        if target - x in seen:
            return [seen[target - x], i]
        seen[x] = i
    return []


# ---------- Pattern: seen set ----------
def contains_duplicate(nums):
    seen = set()
    for x in nums:
        if x in seen:
            return True
        seen.add(x)
    return False


# ---------- Pattern: group by canonical key ----------
def group_anagrams(words):
    groups = defaultdict(list)
    for w in words:
        groups["".join(sorted(w))].append(w)    # or a tuple of 26 counts for O(k) keys
    return list(groups.values())


# ---------- Pattern: bucket by frequency (O(n)) ----------
def top_k_frequent(nums, k):
    counts = Counter(nums)
    buckets = [[] for _ in range(len(nums) + 1)]   # index = frequency
    for num, freq in counts.items():
        buckets[freq].append(num)
    result = []
    for freq in range(len(buckets) - 1, 0, -1):
        for num in buckets[freq]:
            result.append(num)
            if len(result) == k:
                return result
    return result


# ---------- Pattern: set for sequences ----------
def longest_consecutive(nums):
    s = set(nums)
    best = 0
    for x in s:
        if x - 1 not in s:                      # x starts a sequence
            length = 1
            while x + length in s:
                length += 1
            best = max(best, length)
    return best                                 # O(n): each number is visited at most twice


# ---------- Pattern: bijection with two maps ----------
def is_isomorphic(s, t):
    s_to_t, t_to_s = {}, {}
    for a, b in zip(s, t):
        if s_to_t.get(a, b) != b or t_to_s.get(b, a) != a:
            return False
        s_to_t[a], t_to_s[b] = b, a
    return len(s) == len(t)


# ---------- Hashability ----------
def hashable_keys_demo():
    grid_seen = {(0, 0), (1, 2)}                # tuples are hashable
    try:
        {[1, 2]: "x"}                           # lists are not
    except TypeError:
        return (1, 2) in grid_seen
    return False


if __name__ == "__main__":
    m = MyHashMap()
    for i in range(20):
        m.put(f"k{i}", i)
    m.put("k3", 333)
    m.remove("k4")
    assert m.get("k3") == 333 and m.get("k4") is None and m.get("k19") == 19

    assert two_sum([2, 7, 11, 15], 9) == [0, 1]
    assert contains_duplicate([1, 2, 3, 1]) and not contains_duplicate([1, 2, 3])
    groups = group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"])
    assert sorted(map(sorted, groups)) == [["ate", "eat", "tea"], ["bat"], ["nat", "tan"]]
    assert sorted(top_k_frequent([1, 1, 1, 2, 2, 3], 2)) == [1, 2]
    assert longest_consecutive([100, 4, 200, 1, 3, 2]) == 4
    assert is_isomorphic("egg", "add") and not is_isomorphic("foo", "bar")
    assert not is_isomorphic("badc", "baba")
    assert hashable_keys_demo()

    word_counts = Counter("the cat and the hat".split())
    assert word_counts.most_common(1) == [("the", 2)]
    print("all hash map examples passed")
```

## 8. Pitfalls & edge cases

- **`d[k]` on a missing key raises `KeyError`.** Use `d.get(k, default)`, `k in d`, or `defaultdict`.
- **`defaultdict` side effect.** Just *reading* `dd[k]` inserts `k` with a default value. Use `k in dd` to check without inserting.
- **Unhashable keys.** Lists and dicts can't be keys. Convert to a `tuple` or `frozenset`.
- **Mutating a key after inserting it** (for example a custom object whose hash depends on mutable fields) makes it unfindable.
- **Changing size while iterating** (`for k in d: del d[k]`) raises `RuntimeError`. Iterate over `list(d)`.
- **Sets are unordered.** Don't rely on set iteration order, and don't index a set (`s[0]` fails).
- **Duplicates in Two Sum.** Check for the complement **before** inserting the current element, so you don't pair an element with itself.
- **Worst case O(n).** Mention it in interviews ("O(1) average, assuming a good hash function").
- **Floats as keys.** `0.1 + 0.2 != 0.3`, so rounding errors create "different" keys. Also, `1 == 1.0 == True`, so they collide as the *same* key.
- **Memory.** A dict of n items uses several times more memory than a list of n items.

## 9. Quick revision (cheat sheet)

- `dict` = key → value. `set` = unique keys. Both are **O(1) average** for insert, lookup and delete.
- How: `hash(key) % capacity` → slot. Collisions are handled by chaining or open addressing (Python uses open addressing).
- They resize when the table gets fairly full (dict at about ⅔; set at a slightly lower threshold) → **O(1) amortized** inserts.
- Keys must be **hashable** (immutable): str, int, tuple, frozenset.
- Python 3.7+ `dict` keeps insertion order. `set` has no order.
- Tools: `Counter`, `defaultdict(list/int)`, `OrderedDict`, set ops `| & -`.
- Patterns: **complement lookup**, **seen set**, **frequency count**, **group by key**, **two-map bijection**, **bucket by frequency**, **tuple keys**.
- Not for sorted order, range queries or repeated min/max.
- Rule of thumb: a nested loop that *searches* → replace the inner loop with a hash lookup.
