# 44 · Bloom Filters — Practice Problems

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Bloom filters show up in **system design** interviews, not LeetCode. Practise the mechanics by hand, the sizing maths, and when to use one. The two LeetCode problems build the hash-set basics underneath.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | F1 · Flip the bits by hand | Easy | add / check mechanics | [↓](#f1--flip-the-bits-by-hand) | ⬜ | | |
| 2 | F2 · Size a filter | Easy | m, k, p formulas | [↓](#f2--size-a-filter) | ⬜ | | |
| 3 | F3 · Bloom filter or not? | Medium | Design judgement | [↓](#f3--bloom-filter-or-not) | ⬜ | | Common in system design |
| 4 | F4 · Build and measure | Medium | Implement + measure the real FP rate | [↓](#f4--build-and-measure) | ⬜ | | |
| 5 | 705 · Design HashSet | Easy | Buckets + hashing | [LeetCode](https://leetcode.com/problems/design-hashset/) | ⬜ | | Exact version of the same idea |
| 6 | 706 · Design HashMap | Easy | Buckets + hashing | [LeetCode](https://leetcode.com/problems/design-hashmap/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### F1 · Flip the bits by hand

m = 10 bits (0–9), k = 2 hash functions with these values:

| item | h₁ | h₂ |
|---|---|---|
| apple | 1 | 4 |
| mango | 4 | 7 |
| grape | 2 | 9 |
| peach | 1 | 7 |
| lemon | 3 | 7 |

1. Add apple, mango and grape. Write the bit array.
2. Check peach and lemon. What does the filter say? Which answer is a false positive?
3. Now someone "deletes" mango by clearing bits 4 and 7. What goes wrong?

<details><summary>Answer</summary>

1. apple sets 1, 4 · mango sets 4, 7 · grape sets 2, 9.
   Bits: `0 1 1 0 1 0 0 1 0 1` (positions 1, 2, 4, 7, 9 are set).
2. **peach** (1, 7): both set → "probably yes", but peach was never added, so it's a **false positive**. **lemon** (3, 7): bit 3 is 0 → "**definitely not**", which is correct.
3. Bit 4 is shared with **apple**. After clearing it, checking apple finds bit 4 = 0 → "definitely not", a **false negative**. That's why plain Bloom filters can't delete.
</details>

### F2 · Size a filter

You want to store **50 million** email addresses with a **0.1%** false-positive rate.

1. How many bits (and MB) are needed? Use `m ≈ 1.44 · n · log₂(1/p)`.
2. What's the best k?
3. How does that compare with storing the emails in a hash set (average 25 bytes each, ignoring overhead)?
4. What happens to the false-positive rate if you actually insert 100 million?

<details><summary>Answer</summary>

1. log₂(1000) ≈ 9.97. m ≈ 1.44 × 50 × 10⁶ × 9.97 ≈ **7.2 × 10⁸ bits ≈ 90 MB**.
2. k = 0.7 × m/n ≈ 0.7 × 14.4 ≈ **10** hash functions.
3. 50 M × 25 B = **1.25 GB** of raw keys alone, about 14× bigger, before any hash-table overhead.
4. m/n halves to ~7.2 bits per item, while k stays 10 (now too many). p ≈ (1 − e^(−10/7.2))^10 ≈ (1 − 0.25)^10 ≈ **5.6%**, about 56× worse.
</details>

### F3 · Bloom filter or not?

For each scenario, would a Bloom filter help? Why or why not?

1. A web crawler must avoid re-downloading pages it has already fetched (10 billion URLs).
2. A bank checks whether an account number exists before showing its balance.
3. A key-value store on disk wants to avoid reading data files that don't contain the requested key.
4. A CDN only wants to cache a file after it's requested a second time.
5. A system must list every user who liked a post.
6. A password-reset form wants to tell users "no account with this email" without hitting the DB for every typo.

<details><summary>Answer</summary>

1. ✅ A false positive just skips one page, and an exact set of 10 B URLs would be huge.
2. ❌ (as the final answer) You need exact results. You can use it as a **pre-check** ("definitely not" → reject without a DB hit), but must confirm a "maybe" with the database.
3. ✅ The classic LSM-tree use: one filter per file, and "definitely not" skips the disk read.
4. ✅ Add the URL on the first request. If it's "probably seen", cache it. False positives just cache a few extra one-hit files.
5. ❌ Bloom filters can't list their contents.
6. ✅ "Definitely not" answers most typos instantly. A "maybe" goes to the DB to confirm. (Careful: this can still reveal which emails exist, a privacy concern regardless of the data structure.)
</details>

### F4 · Build and measure

Implement a `BloomFilter(n, p)` without looking at the notes. Then:
1. Insert 100 000 random strings and check that **all** of them are reported present.
2. Query 100 000 different strings and measure the false-positive rate. Compare it with p.
3. Repeat with 3× more insertions than planned, and plot (or print) how the rate grows.
4. Bonus: implement `union(other)` as a bitwise OR, and check that it behaves like a filter of both sets.

<details><summary>Checklist</summary>

- m = `ceil(-n · ln p / (ln 2)²)`, k = `round(m/n · ln 2)`.
- Bits in a `bytearray`: set with `bits[i >> 3] |= 1 << (i & 7)`, test with `bits[i >> 3] & (1 << (i & 7))`.
- Positions from two stable hashes: `(h1 + i·h2) % m`. Don't use Python's `hash()` for strings (it's randomised per run).
- Expected results: the measured rate is close to p when n is as planned, and much higher when overfilled.
</details>

---

## Hints (open only when stuck)

<details><summary>5 · Design HashSet</summary>

An array of buckets (lists). `hash(key) % size` picks the bucket. add / remove / contains scan only that bucket. Compare: a Bloom filter keeps just bits, not the keys themselves.
</details>

<details><summary>6 · Design HashMap</summary>

Same as HashSet, but each bucket stores `[key, value]` pairs. `put` updates in place if the key exists.
</details>
