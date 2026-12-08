# 46 · Consistent Hashing

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium · **Prerequisites:** Hash Maps, Binary Search
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Consistent hashing** decides **which server stores which key** in a way that barely changes when servers are added or removed.

**The problem with `hash(key) % N`:** with N = 4 servers, key k goes to server `hash(k) % 4`. Add a 5th server and almost every key's `% 5` result changes, so **~80% of the data must move**. In a cache cluster, that means a flood of cache misses that can take the database down.

**Consistent hashing** places both **servers and keys on a ring** of hash values (say 0 … 2³² − 1). Each key belongs to the **first server clockwise** from it.

```
                 0 / 2³²
                    │
          key K1 ●  │   ■ Server A (hash 10)
                 ↘  │ ↙
        ■ Server D        ● key K2 → goes clockwise → Server B
          (hash 90)
                 ↖        ↙
                   ■ Server C          ■ Server B (hash 35)
                   (hash 70)
```

- **Add a server:** it takes over only the keys between it and its counter-clockwise neighbour. That's about **1/N of the keys**.
- **Remove a server:** only its keys move, to the next server clockwise.

**Virtual nodes (vnodes):** each physical server is placed on the ring **many times** (100–200 points). This smooths out the load, so one unlucky server doesn't own a huge arc, and lets bigger servers take more points (weighting).

Used by Amazon Dynamo / DynamoDB, Apache Cassandra, Riak, memcached clients, Discord, Akamai's CDN, and load balancers.

## 2. Real-life example (daily things)

**Assigning students to evaluators by roll number (`% N`).** 4 teachers check exam papers, and paper k goes to teacher `k % 4`. One more teacher joins: now it's `k % 5`, and almost every paper has to be handed to a different teacher. Chaos.

**The clock-face version (consistent hashing).** Put the teachers' names at points around a clock face: Anu at 2 o'clock, Babu at 5, Chitra at 8, Deepa at 11. Each paper gets a time from its roll number, and goes to the **next teacher clockwise**. A new teacher, Elan, sits at 6:30. Only the papers between 5 and 6:30 move (from Chitra to Elan). Everyone else keeps their pile.

**Virtual nodes = each teacher sitting at several spots.** If Anu happened to sit just after Deepa, she might get a tiny slice of the clock while Babu gets a huge one. If each teacher sits at 50 random spots, every slice evens out. A senior teacher who can check twice as many papers sits at twice as many spots.

**Pizza delivery zones.** A city is divided into zones around a central point, each served by the next outlet clockwise. Opening a new outlet takes over part of one neighbour's zone. Nobody else's deliveries change.

**Cache servers for a website.** 10 memcached servers hold user sessions. One crashes: only the ~10% of sessions on that server are lost and re-fetched, not all of them.

## 3. How it works (internals)

### The ring

1. Hash every server identifier (e.g. `"cache-3:11211"`, or `"cache-3#v17"` for virtual node 17) onto the ring 0 … 2³² − 1.
2. Keep the server positions in a **sorted array** (or a balanced tree / skip list).
3. To look up a key: hash it, then **binary-search** for the first server position ≥ the key's hash. If you run off the end, **wrap around** to index 0.

```
positions = [10, 35, 70, 90]   owners = [A, B, C, D]
key hash 40 → bisect → index 2 → C
key hash 95 → bisect → index 4 = len → wrap → index 0 → A
```

### Adding / removing a server

- **Add X at position p:** keys in the arc (predecessor(p), p] move from X's successor to X. Nothing else changes.
- **Remove X:** X's keys move to X's successor.
- Expected movement: **K / N keys** (K keys, N servers), versus nearly K with `% N`.

### Virtual nodes

Each server gets V positions: `hash("A#0")`, `hash("A#1")`, … With N servers and V vnodes each, the load is much more even. With 1 position per server, the largest arc can be several times the average; with 100–200 vnodes per server, every server typically ends up within about 10–20% of its fair share.

Vnodes also help when a server fails: its many small arcs are spread across **many** different successors, not dumped on one neighbour.

### Replication

To keep R copies (Dynamo / Cassandra), walk clockwise from the key and store it on the first **R distinct physical servers** (skipping extra vnodes of a server already chosen).

### Alternatives worth knowing

- **Rendezvous (highest random weight) hashing:** for each key, compute `hash(key, server)` for every server and pick the highest. Minimal movement, no ring, O(N) per lookup.
- **Jump consistent hash** (Google): tiny, fast, and perfectly balanced, but only for servers numbered 0..N−1 that are added/removed at the end.
- **Maglev hashing** (Google load balancers): a lookup table for O(1) lookups with near-minimal disruption.

## 4. Operations & Complexity

N servers, V virtual nodes per server, K keys.

| Operation | Ring with a sorted array | Modulo `% N` |
|---|---|---|
| Lookup a key | **O(log(N · V))** (binary search) | O(1) |
| Add a server | O(V log(N · V)) to insert positions, **~K/N keys move** | O(1), **~K · (1 − 1/(N+1)) keys move** |
| Remove a server | Same, ~K/N keys move | Nearly all keys move |
| Memory | O(N · V) ring entries | O(1) |
| Load balance | Good with enough vnodes | Perfect (if the hash is uniform) |

| Scheme | Keys moved when 4 → 5 servers | Lookup cost |
|---|---|---|
| `hash % N` | ~80% | O(1) |
| Consistent hashing | **~20%** (1/5) | O(log(N·V)) |
| Rendezvous hashing | ~20% | O(N) |

## 5. When to use / When not to

✅ **Use consistent hashing when:**
- Data or requests are **partitioned across servers that come and go**: distributed caches, distributed databases, sharded key-value stores, CDNs.
- Rebalancing has a real cost (cache misses, data transfer), so you want **minimal movement**.
- You want **sticky routing** (the same user goes to the same server) that survives scaling.
- It comes up in system design: "design a distributed cache / key-value store / URL shortener at scale".

❌ **Don't use it when:**
- The number of servers is **fixed** and never changes: plain `% N` is simpler and perfectly balanced.
- You need **range queries** across keys: hashing scatters neighbouring keys. Use range-based partitioning (by key ranges, as Bigtable/HBase do).
- A central coordinator already tracks the exact placement of every shard (a lookup service).
- The load is dominated by a few **hot keys**: consistent hashing spreads keys, not requests per key. You need replication or key splitting for hot keys.

## 6. Common patterns

| Design question | Consistent hashing answer |
|---|---|
| "Design a distributed cache (memcached/Redis cluster)" | Ring + vnodes. A node failure loses only ~1/N of the cache |
| "Design a key-value store like Dynamo/Cassandra" | Ring for partitioning, R successors for replication, vnodes for balance |
| "How do you add capacity without downtime?" | Add a node to the ring, and stream only its arc's keys from the successor |
| "Some servers are bigger" | Give them more virtual nodes (weighting) |
| "Load is uneven" | More vnodes per server, or bounded-load consistent hashing |
| "Sticky sessions behind a load balancer" | Hash the user/session id onto the ring of backends |
| Coding analogue | Sorted array + `bisect` with wrap-around, the "next greater element in a circle" idea |

LeetCode has no consistent hashing problem as such. The underlying skills are **binary search on a sorted array with wrap-around** and **design problems**: 535 Encode and Decode TinyURL, 146 LRU Cache, 981 Time Based Key-Value Store.

## 7. Code template (Python)

```python
import bisect
import hashlib
from collections import Counter


def stable_hash(text):
    """32-bit position on the ring. Python's hash() is randomised per process, so don't use it."""
    return int.from_bytes(hashlib.md5(text.encode()).digest()[:4], "big")


class ConsistentHashRing:
    def __init__(self, nodes=(), vnodes=100):
        self.vnodes = vnodes
        self.positions = []                      # sorted ring positions
        self.owner = {}                          # position → physical node
        for node in nodes:
            self.add_node(node)

    def add_node(self, node, weight=1):
        for i in range(self.vnodes * weight):    # bigger weight → more points on the ring
            pos = stable_hash(f"{node}#{i}")
            if pos in self.owner:
                continue                         # (extremely rare) collision: skip
            bisect.insort(self.positions, pos)
            self.owner[pos] = node

    def remove_node(self, node):
        self.positions = [p for p in self.positions if self.owner[p] != node]
        self.owner = {p: n for p, n in self.owner.items() if n != node}

    def get_node(self, key):
        if not self.positions:
            return None
        idx = bisect.bisect_left(self.positions, stable_hash(key))   # first position ≥ key hash
        if idx == len(self.positions):
            idx = 0                              # wrap around the ring
        return self.owner[self.positions[idx]]

    def get_replicas(self, key, r):
        """First r DISTINCT physical nodes clockwise from the key (Dynamo-style)."""
        out = []
        idx = bisect.bisect_left(self.positions, stable_hash(key))
        for step in range(len(self.positions)):
            node = self.owner[self.positions[(idx + step) % len(self.positions)]]
            if node not in out:
                out.append(node)
                if len(out) == r:
                    break
        return out


def modulo_node(key, nodes):
    return nodes[stable_hash(key) % len(nodes)]


def rendezvous_node(key, nodes):
    return max(nodes, key=lambda n: stable_hash(f"{n}|{key}"))   # highest random weight


if __name__ == "__main__":
    keys = [f"user:{i}" for i in range(20_000)]
    four = ["cache-A", "cache-B", "cache-C", "cache-D"]
    five = four + ["cache-E"]

    # 1. Modulo hashing: adding a 5th server moves ~80% of keys
    moved_mod = sum(modulo_node(k, four) != modulo_node(k, five) for k in keys) / len(keys)
    assert 0.75 < moved_mod < 0.85

    # 2. Consistent hashing: only ~1/5 of keys move, and only TO the new server
    ring = ConsistentHashRing(four, vnodes=150)
    before = {k: ring.get_node(k) for k in keys}
    ring.add_node("cache-E")
    after = {k: ring.get_node(k) for k in keys}
    moved = [k for k in keys if before[k] != after[k]]
    assert 0.15 < len(moved) / len(keys) < 0.25
    assert all(after[k] == "cache-E" for k in moved)      # nobody else's keys shuffle

    # 3. Virtual nodes balance the load
    load = Counter(after.values())
    assert max(load.values()) / min(load.values()) < 1.5

    one_point = ConsistentHashRing(five, vnodes=1)          # no vnodes → lopsided
    load1 = Counter(one_point.get_node(k) for k in keys)
    assert max(load1.values()) / max(1, min(load1.values())) > max(load.values()) / min(load.values())

    # 4. Removing a server: only its keys move
    ring.remove_node("cache-B")
    final = {k: ring.get_node(k) for k in keys}
    assert all(final[k] == after[k] for k in keys if after[k] != "cache-B")
    assert "cache-B" not in final.values()

    # 5. Replicas are distinct physical nodes; wrap-around works
    reps = ring.get_replicas("user:42", 3)
    assert len(reps) == 3 and len(set(reps)) == 3

    # 6. Rendezvous hashing also moves only ~1/5
    moved_rv = sum(rendezvous_node(k, four) != rendezvous_node(k, five) for k in keys) / len(keys)
    assert 0.15 < moved_rv < 0.25
    print("all consistent hashing examples passed")
```

## 8. Pitfalls & edge cases

- **Using Python's built-in `hash()`.** It's randomised per process for strings, so different servers (or restarts) would disagree about where keys live. Use a stable hash (MD5/SHA-1 for placement, MurmurHash/xxHash for speed).
- **Forgetting the wrap-around.** A key hashed past the last server position belongs to the **first** server on the ring.
- **Too few virtual nodes.** With one point per server, some servers can own several times their fair share. Use ~100–200 vnodes per server.
- **Replicas on the same physical machine.** When walking clockwise for R replicas, skip vnodes of servers already chosen (and ideally servers in the same rack or zone).
- **Hot keys.** Consistent hashing balances **keys**, not **traffic**. One viral key still hammers one server. Use replication, caching, or key splitting.
- **Moving data isn't free.** Adding a node still requires transferring ~1/N of the data. Throttle it to avoid overloading the network.
- **Ring membership must agree.** Every client/router must see the same set of nodes, or they'll route the same key to different servers. Use a coordination service or gossip.
- **No range queries.** Neighbouring keys (user:1, user:2) land on random servers.

## 9. Quick revision (cheat sheet)

```
Problem: hash(k) % N → adding/removing a server moves ~all keys
Ring: hash servers AND keys onto 0..2³²-1; key → first server CLOCKWISE
  lookup: bisect_left(sorted positions, hash(key)), wrap to 0 at the end → O(log(N·V))
  add/remove a server → only ~K/N keys move (its arc)
Virtual nodes: each server at ~100-200 points → even load, weights, spread failures
Replication: next R DISTINCT physical servers clockwise
Stable hash only (not Python's hash())
Alternatives: rendezvous (max hash(key, server), O(N)), jump hash, Maglev
Used in: Dynamo, Cassandra, Riak, memcached clients, CDNs, load balancers
Fixed N → just % N · range queries → range partitioning
```
