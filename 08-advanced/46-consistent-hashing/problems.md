# 46 · Consistent Hashing — Practice Problems

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Consistent hashing is a **system-design** topic. Practise the ring by hand, measure it in code, and rehearse the design answers. The LeetCode problems drill the building blocks: circular binary search and design-style classes.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | H1 · Place keys on the ring | Easy | Clockwise lookup + wrap-around | [↓](#h1--place-keys-on-the-ring) | ⬜ | | |
| 2 | H2 · Modulo vs ring: count the moves | Easy | Why consistent hashing exists | [↓](#h2--modulo-vs-ring-count-the-moves) | ⬜ | | |
| 3 | H3 · Design a distributed cache | Medium | System-design answer | [↓](#h3--design-a-distributed-cache) | ⬜ | | Practise saying it out loud |
| 4 | 744 · Find Smallest Letter Greater Than Target | Easy | bisect with wrap-around | [LeetCode](https://leetcode.com/problems/find-smallest-letter-greater-than-target/) | ⬜ | | Exactly the ring lookup |
| 5 | 535 · Encode and Decode TinyURL | Medium | Hashing keys to storage | [LeetCode](https://leetcode.com/problems/encode-and-decode-tinyurl/) | ⬜ | | Discuss how you'd shard it |
| 6 | 146 · LRU Cache | Medium | What each cache node runs | [LeetCode](https://leetcode.com/problems/lru-cache/) | ⬜ | | |
| 7 | 1146 · Snapshot Array | Medium | Sorted positions + bisect | [LeetCode](https://leetcode.com/problems/snapshot-array/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### H1 · Place keys on the ring

A ring of positions 0–99. Servers: **A at 15, B at 40, C at 75**.
Keys hash to: k1 → 10, k2 → 20, k3 → 40, k4 → 60, k5 → 80, k6 → 99.

1. Which server owns each key?
2. Add server **D at 65**. Which keys move, and from where?
3. Now remove **A**. Which keys move, and to whom?
4. Write the `bisect` call that finds the owner of hash 99 when the positions are `[15, 40, 65, 75]`.

<details><summary>Answer</summary>

1. Each key goes to the first server **≥** its hash, wrapping around: k1 (10) → **A**, k2 (20) → **B**, k3 (40) → **B** (an exact hit counts), k4 (60) → **C**, k5 (80) → wraps → **A**, k6 (99) → wraps → **A**.
2. D at 65 takes over only the arc (40, 65], which used to belong to C. Only **k4 (60)** is in that arc, so it moves **from C to D**. Every other key stays where it was: adding a node only ever affects that one arc.
3. A's arc is (75, 100) ∪ [0, 15]. Its keys k1, k5 and k6 move to A's clockwise successor, which is **B** (at 40, after wrapping). Every other key stays.
4. `i = bisect_left([15, 40, 65, 75], 99)` → 4 = len, so wrap to **0** → the server at 15. (After removing A in step 3, the list is `[40, 65, 75]`, and 99 wraps to **B**.)
</details>

### H2 · Modulo vs ring: count the moves

1. With `hash(k) % N`, roughly what fraction of keys stay on the same server when N goes from 4 to 5? Why?
2. With consistent hashing, what fraction moves? To which servers?
3. Write a short script with 10 000 keys (use the notes' code) that prints both fractions. Then try 10 → 11 servers.

<details><summary>Answer</summary>

1. A key stays only if `h % 4 == h % 5`, which happens when `h mod 20` is in {0, 1, 2, 3}: **4 out of 20 = 20%** stay, and **~80% move**. (In general, going from N to N + 1 servers keeps about 1/(N + 1) of the keys.)
2. **~1/5 = 20%** move, and **all** of them go to the new server. With 10 → 11 servers it's ~1/11 ≈ 9%, while modulo would move ~91%.
3. Expect something like `modulo moved: 0.80, ring moved: 0.20` and `modulo moved: 0.91, ring moved: 0.09`. Exact values vary a little with the hash and the number of vnodes.
</details>

### H3 · Design a distributed cache

"Design a cache layer of 20 memcached servers in front of a database, for 50 million users."

Cover: how keys are mapped to servers, what happens when a server dies, how to add capacity, uneven load, and hot keys.

<details><summary>A strong answer covers</summary>

- **Mapping:** clients hash `user:<id>` with a stable hash onto a ring holding ~150 vnodes per server, and binary-search for the owner. No central router is needed.
- **Server failure:** only that server's ~1/20 of keys miss and fall back to the DB, spread across many successors thanks to vnodes. With `% N`, almost every key would miss at once (a "thundering herd" on the DB).
- **Adding capacity:** a new node takes ~1/21 of the keys. Warm it gradually, or accept misses only for its arc.
- **Uneven load / bigger machines:** add more vnodes for bigger servers (weights). Monitor the per-node key count.
- **Hot keys:** consistent hashing doesn't fix a celebrity key. Replicate it to several nodes (key + random suffix), or use a local in-process cache.
- **Membership:** every client must agree on the server list, kept via config management, a service registry (ZooKeeper/etcd), or gossip.
- **Each node:** an LRU cache (LeetCode 146) with TTLs.
</details>

---

## Hints (open only when stuck)

<details><summary>4 · Find Smallest Letter Greater Than Target</summary>

`i = bisect_right(letters, target)`, and return `letters[i % len(letters)]`. That's the clockwise lookup with wrap-around.
</details>

<details><summary>5 · Encode and Decode TinyURL</summary>

Map a counter or random 6-char code to the long URL in a dict. For discussion: at scale, the code is the key, and a consistent-hash ring picks the storage shard.
</details>

<details><summary>6 · LRU Cache</summary>

A hash map from key to a node in a doubly linked list (most recent at the front). `get` moves the node to the front. `put` inserts at the front and evicts from the back when over capacity. In Python, `OrderedDict` with `move_to_end` / `popitem(last=False)`.
</details>

<details><summary>7 · Snapshot Array</summary>

Per index, keep a sorted list of `(snap_id, value)` changes. `get` binary-searches for the last change with id ≤ snap_id. Same "sorted positions + bisect" mechanics as the ring.
</details>
