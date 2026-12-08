# 41 · String Matching (KMP, Rabin-Karp, Rolling Hash)

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium · **Prerequisites:** Strings, Hash Maps
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**String matching** answers: where does a **pattern** P (length m) occur inside a **text** T (length n)?

The naive way tries every starting position and compares character by character: **O(n · m)** in the worst case (text `"aaaa…ab"`, pattern `"aaab"`). Two classic algorithms do better:

| Algorithm | Idea | Time |
|---|---|---|
| **Naive** | Compare at every shift | O(n · m) worst |
| **KMP** (Knuth–Morris–Pratt) | Precompute, for each prefix of P, how much of it can be **reused** after a mismatch. Never move backwards in T | **O(n + m)** guaranteed |
| **Rabin-Karp** | Compare **hashes** of each window of T with the hash of P. Update the window hash in O(1) (**rolling hash**) | O(n + m) expected |
| **Z-algorithm** | `Z[i]` = length of the longest substring starting at i that matches a prefix | O(n + m) |

Rolling hashes are also a general tool: they let you compare **any two substrings in O(1)** after O(n) preprocessing, which powers problems like "longest duplicate substring".

## 2. Real-life example (daily things)

**Ctrl + F in a document.** Every time you search for a word in a PDF or a web page, the program runs string matching. Editors and `grep` use KMP-like or Boyer–Moore-like algorithms so searching a huge file stays fast.

**Looking for your friend's car number plate in a parking lot (Rabin-Karp).** Instead of reading every plate letter by letter, you first glance at just the **colour + first digit** (a cheap "hash"). Only when that matches do you read the full plate. Most cars are ruled out instantly. Occasionally the quick check matches a wrong car (a collision), so you still confirm by reading the whole plate.

**Singing along with a song you half-remember (KMP).** You're humming "do-re-mi-do-re-fa". You've matched "do-re-mi-do-re", then the song goes "mi" instead of "fa". You don't restart from scratch: you know the last "do-re" you heard could be the **start** of the tune, so you continue from there. KMP's failure table is exactly "how much of what I've already matched can be the start of a new match?"

**Plagiarism checkers and DNA search.** Hash every 50-word window of an essay (rolling hash) and look for matching hashes across documents. Genome tools search for gene patterns in 3-billion-letter DNA the same way.

**A sliding train window.** Watching a train go by through a window that shows exactly 5 carriages: one carriage leaves on the left, one enters on the right. You don't re-count all 5, just subtract one and add one. That's the rolling hash update.

## 3. How it works (internals)

### KMP: the LPS / failure table

`lps[i]` = length of the **longest proper prefix** of `P[0..i]` that is also a **suffix** of it.

```
P   =  a  b  a  b  c  a  b  a  b
lps =  0  0  1  2  0  1  2  3  4

e.g. i = 3: "abab" — prefix "ab" = suffix "ab" → 2
     i = 8: "ababcabab" — "abab" is both prefix and suffix → 4
```

**Matching:** walk T with index i and P with index j.
- If `T[i] == P[j]`: advance both. If j reaches m, a match ends at i, so set `j = lps[j-1]` to keep looking.
- If they differ and j > 0: **don't move i**. Fall back with `j = lps[j-1]` (reuse the longest border).
- If they differ and j == 0: advance i.

i never moves backwards, and each fallback decreases j, so the total work is O(n + m).

**Trace:** T = `"abababcabab"`, P = `"ababc"` (lps = [0, 0, 1, 2, 0])
```
i=0..3: "abab" matches, j = 4
i=4:  T='a' vs P[4]='c' ✗ → j = lps[3] = 2 (keep "ab")
      T='a' vs P[2]='a' ✓ → j = 3
i=5:  'b' = P[3] ✓ → j = 4
i=6:  'c' = P[4] ✓ → j = 5 = m → MATCH at 6 − 5 + 1 = 2
```

**Building lps** is the same idea run on P against itself.

### Rabin-Karp: polynomial rolling hash

Treat a string as a number in base B, modulo a large prime M:

```
hash("abc") = (a·B² + b·B + c) mod M

Slide the window one step right ("abc" → "bcd"):
hash("bcd") = ((hash("abc") − a·B²) · B + d) mod M
                       ↑ remove left char   ↑ shift   ↑ add right char
```
Precompute `B^(m−1) mod M` once. Each slide is O(1).

When the window hash equals the pattern hash, **verify** with a direct comparison (collisions are possible). With a good B and M, collisions are rare, so it's O(n + m) expected. For extra safety, use two different moduli (double hashing).

### Prefix hashes: compare any substrings in O(1)

```
h[i] = hash of s[:i];   h[i+1] = h[i]·B + s[i]
hash(s[l:r]) = (h[r] − h[l] · B^(r−l)) mod M
```
After O(n) preprocessing, any two substrings can be compared in O(1) (up to collisions). Combined with binary search on the length, this solves "longest duplicate substring" in O(n log n).

### Z-algorithm (bonus)

`Z[i]` = the length of the longest prefix of s that starts at position i. To find P in T, compute Z on `P + "$" + T`: every position with `Z[i] == m` is a match.

## 4. Operations & Complexity

| Algorithm | Preprocessing | Matching | Space | Worst case |
|---|---|---|---|---|
| Naive | – | O(n · m) | O(1) | O(n · m) |
| KMP | O(m) | O(n) | O(m) | **O(n + m)** |
| Rabin-Karp | O(m) | O(n) expected | O(1) | O(n · m) (all collisions) |
| Z-algorithm | – | O(n + m) | O(n + m) | O(n + m) |
| Prefix hash, substring compare | O(n) | O(1) per comparison | O(n) | – |
| Python `str.find` / `in` | – | Very fast in practice (optimised C) | – | – |

In Python, for a single search, just use `text.find(pattern)` or `pattern in text`. Implement KMP / rolling hash when the problem needs the **lps table itself**, multiple patterns/windows, or substring comparisons.

## 5. When to use / When not to

✅ **Use these when:**
- **KMP / lps table:** the problem is about **prefixes that are also suffixes**: shortest palindrome, repeated substring pattern, longest happy prefix, string periodicity.
- **Rolling hash:** comparing many **substrings of the same length** (duplicate DNA sequences, longest duplicate substring, distinct substrings).
- **Rabin-Karp:** searching for **many patterns of the same length** at once (hash them all into a set).
- **Z-algorithm:** "for every position, how much matches the prefix?"

❌ **Don't use them when:**
- A single "does P occur in T?" in Python: `in` / `find` is simpler and faster.
- You need fuzzy/approximate matching: that's edit distance (topic 39).
- Searching many different patterns of different lengths in one text at scale: Aho–Corasick (beyond this roadmap) or a trie (topic 24).

## 6. Common patterns

| Pattern | Tool | Example problems |
|---|---|---|
| **Find first occurrence** | KMP / built-in | 28 |
| **Repeated substring pattern** | lps: period = n − lps[-1] | 459 |
| **Longest prefix = suffix** | lps[-1] | 1392 Longest Happy Prefix |
| **Shortest palindrome by adding in front** | lps of `s + "#" + reverse(s)` | 214 |
| **Repeat A until B is a substring** | Repeat ⌈len(B)/len(A)⌉ (+1) times, then search | 686 |
| **Fixed-length duplicate windows** | Rolling hash / set of substrings | 187 Repeated DNA Sequences |
| **Longest duplicate substring** | Binary search on length + rolling hash | 1044 |
| **Distinct echo substrings** | Prefix hashes, compare halves | 1316 |
| **Count prefix matches per position** | Z-algorithm | 2223 |

## 7. Code template (Python)

```python
# ---------- 1. KMP ----------
def build_lps(p):
    lps = [0] * len(p)
    length = 0                               # length of the current border
    for i in range(1, len(p)):
        while length and p[i] != p[length]:
            length = lps[length - 1]         # fall back to a shorter border
        if p[i] == p[length]:
            length += 1
        lps[i] = length
    return lps


def kmp_search(text, pattern):
    """All start indices of pattern in text."""
    if not pattern:
        return list(range(len(text) + 1))
    lps, res, j = build_lps(pattern), [], 0
    for i, ch in enumerate(text):
        while j and ch != pattern[j]:
            j = lps[j - 1]                   # reuse what matched; i never moves back
        if ch == pattern[j]:
            j += 1
        if j == len(pattern):
            res.append(i - j + 1)
            j = lps[j - 1]                   # keep going (overlapping matches)
    return res


# ---------- 2. lps applications ----------
def repeated_substring_pattern(s):          # LC 459
    period = len(s) - build_lps(s)[-1]
    return period < len(s) and len(s) % period == 0


def shortest_palindrome(s):                 # LC 214
    rev = s[::-1]
    longest_pal_prefix = build_lps(s + "#" + rev)[-1]
    return rev[: len(s) - longest_pal_prefix] + s


# ---------- 3. Rabin-Karp ----------
def rabin_karp(text, pattern, base=131, mod=(1 << 61) - 1):
    n, m = len(text), len(pattern)
    if m == 0 or m > n:
        return [] if m else list(range(n + 1))
    high = pow(base, m - 1, mod)             # weight of the leftmost char
    hp = ht = 0
    for i in range(m):
        hp = (hp * base + ord(pattern[i])) % mod
        ht = (ht * base + ord(text[i])) % mod
    res = []
    for i in range(n - m + 1):
        if ht == hp and text[i:i + m] == pattern:    # verify on a hash hit
            res.append(i)
        if i + m < n:                                 # roll: drop text[i], add text[i+m]
            ht = ((ht - ord(text[i]) * high) * base + ord(text[i + m])) % mod
    return res


# ---------- 4. Prefix hashes: O(1) substring comparisons ----------
class StringHash:
    def __init__(self, s, base=131, mod=(1 << 61) - 1):
        self.mod = mod
        n = len(s)
        self.h = [0] * (n + 1)
        self.pw = [1] * (n + 1)
        for i, ch in enumerate(s):
            self.h[i + 1] = (self.h[i] * base + ord(ch)) % mod
            self.pw[i + 1] = self.pw[i] * base % mod

    def get(self, l, r):
        """Hash of s[l:r]."""
        return (self.h[r] - self.h[l] * self.pw[r - l]) % self.mod


def longest_dup_substring(s):               # LC 1044: binary search on length
    sh = StringHash(s)

    def find_dup(length):
        seen = {}
        for i in range(len(s) - length + 1):
            hv = sh.get(i, i + length)
            if hv in seen and s[seen[hv]:seen[hv] + length] == s[i:i + length]:
                return i
            seen.setdefault(hv, i)
        return -1

    lo, hi, best = 1, len(s) - 1, ""
    while lo <= hi:
        mid = (lo + hi) // 2
        start = find_dup(mid)
        if start != -1:
            best, lo = s[start:start + mid], mid + 1
        else:
            hi = mid - 1
    return best


# ---------- 5. Repeated DNA Sequences (LC 187): fixed windows ----------
def find_repeated_dna(s):
    seen, repeated = set(), set()
    for i in range(len(s) - 9):
        window = s[i:i + 10]
        (repeated if window in seen else seen).add(window)
    return sorted(repeated)


# ---------- 6. Z-algorithm ----------
def z_function(s):
    n = len(s)
    z = [0] * n
    l = r = 0                                # [l, r) = rightmost window matching a prefix
    for i in range(1, n):
        if i < r:
            z[i] = min(r - i, z[i - l])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] > r:
            l, r = i, i + z[i]
    if n:
        z[0] = n
    return z


if __name__ == "__main__":
    assert build_lps("ababcabab") == [0, 0, 1, 2, 0, 1, 2, 3, 4]
    assert build_lps("aaaa") == [0, 1, 2, 3]
    assert kmp_search("abababcabab", "ababc") == [2]
    assert kmp_search("aaaaa", "aa") == [0, 1, 2, 3]
    assert kmp_search("hello", "ll") == [2] and kmp_search("abc", "d") == []
    assert repeated_substring_pattern("abab") and not repeated_substring_pattern("aba")
    assert repeated_substring_pattern("abcabcabcabc") and not repeated_substring_pattern("a")
    assert shortest_palindrome("aacecaaa") == "aaacecaaa" and shortest_palindrome("abcd") == "dcbabcd"
    assert rabin_karp("abababcabab", "ababc") == [2] and rabin_karp("aaaaa", "aa") == [0, 1, 2, 3]
    sh = StringHash("banana")
    assert sh.get(1, 4) == sh.get(3, 6)          # "ana" == "ana"
    assert sh.get(0, 3) != sh.get(1, 4)          # "ban" != "ana"
    assert longest_dup_substring("banana") == "ana" and longest_dup_substring("abcd") == ""
    assert find_repeated_dna("AAAAACCCCCAAAAACCCCCCAAAAAGGGTTT") == ["AAAAACCCCC", "CCCCCAAAAA"]
    assert z_function("aabxaab") == [7, 1, 0, 0, 3, 1, 0]
    text, pat = "abababcabab", "abab"
    z = z_function(pat + "$" + text)
    assert [i - len(pat) - 1 for i in range(len(z)) if z[i] == len(pat)] == kmp_search(text, pat)
    print("all string matching examples passed")
```

## 8. Pitfalls & edge cases

- **Moving i backwards in KMP.** On a mismatch, only j falls back (`j = lps[j-1]`). Re-checking from `i - j + 1` turns it back into the naive algorithm.
- **`while`, not `if`, for the fallback.** One fallback may not be enough. Keep falling back until the characters match or j = 0.
- **Missing overlapping matches.** After a full match, set `j = lps[j-1]`, not `j = 0`, or "aa" in "aaaa" finds only 2 of the 3 matches.
- **Hash collisions.** Two different strings can share a hash. Always **verify** on a hit, or use double hashing (two moduli). Never return "match" on the hash alone when correctness matters.
- **Negative values in the rolling update.** `(ht - ord(c) * high)` can be negative. Python's `%` fixes it; in other languages add `mod` before taking `%`.
- **Small modulus.** A modulus like 10⁹ + 7 with many windows (10⁵+) gives collisions by the birthday paradox. Use 2⁶¹ − 1 or double hashing.
- **Empty pattern.** By convention it matches at index 0 (LC 28 returns 0).
- **Separator in combined strings.** For `s + "#" + reverse(s)` or `P + "$" + T`, choose a character that can't appear in the inputs.
- **Z-array `z[0]`.** It's either defined as n or left as 0. Be consistent.

## 9. Quick revision (cheat sheet)

```
Naive O(n·m) · KMP O(n+m) guaranteed · Rabin-Karp O(n+m) expected · Z O(n+m)

KMP lps[i] = longest proper prefix of P[0..i] that's also a suffix
  mismatch → j = lps[j-1] (WHILE), i never goes back
  full match → record, j = lps[j-1]
  period of s = n - lps[-1]; repeats iff n % period == 0 and period < n
  shortest palindrome: lps(s + '#' + rev(s))[-1]

Rolling hash: h = (h*B + c) % M
  slide: h = ((h - left*B^(m-1)) * B + right) % M
  substring: hash(l, r) = (H[r] - H[l]*B^(r-l)) % M
  verify on hits / double hash; big M (2^61 - 1)
Longest duplicate substring = binary search on length + rolling hash
Python single search → `in` / str.find
```
