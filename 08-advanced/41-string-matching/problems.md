# 41 · String Matching (KMP, Rabin-Karp, Rolling Hash) — Practice Problems

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | S1 · Build the LPS table + roll a hash | Easy | KMP and Rabin-Karp internals | [↓](#s1--build-the-lps-table--roll-a-hash) | ⬜ | | |
| 2 | 28 · Find the Index of the First Occurrence in a String | Easy | KMP (implement it, don't use `find`) | [LeetCode](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) | ⬜ | | ⭐ Classic |
| 3 | 796 · Rotate String | Easy | Search in `s + s` | [LeetCode](https://leetcode.com/problems/rotate-string/) | ⬜ | | |
| 4 | 459 · Repeated Substring Pattern | Easy | lps → period | [LeetCode](https://leetcode.com/problems/repeated-substring-pattern/) | ⬜ | | |
| 5 | 686 · Repeated String Match | Medium | Repeat, then search | [LeetCode](https://leetcode.com/problems/repeated-string-match/) | ⬜ | | |
| 6 | 187 · Repeated DNA Sequences | Medium | Fixed windows / rolling hash | [LeetCode](https://leetcode.com/problems/repeated-dna-sequences/) | ⬜ | | Try the 2-bit rolling version too |
| 7 | 1392 · Longest Happy Prefix | Hard | lps[-1] | [LeetCode](https://leetcode.com/problems/longest-happy-prefix/) | ⬜ | | |
| 8 | 214 · Shortest Palindrome | Hard | lps of s + # + reverse | [LeetCode](https://leetcode.com/problems/shortest-palindrome/) | ⬜ | | |
| 9 | 1044 · Longest Duplicate Substring | Hard | Binary search + rolling hash | [LeetCode](https://leetcode.com/problems/longest-duplicate-substring/) | ⬜ | | |
| 10 | 1316 · Distinct Echo Substrings | Hard | Prefix hashes | [LeetCode](https://leetcode.com/problems/distinct-echo-substrings/) | ⬜ | | |
| 11 | 2223 · Sum of Scores of Built Strings | Hard | Z-algorithm | [LeetCode](https://leetcode.com/problems/sum-of-scores-of-built-strings/) | ⬜ | | Stretch |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### S1 · Build the LPS table + roll a hash

1. Build the lps table for `P = "aabaaab"`.
2. Run KMP on `T = "aabaabaaab"` with that pattern. Where does it match? At which positions does j fall back?
3. Rolling hash with base 10 and no modulus, where each digit is its own value: text `"31415"`, window size 3. Compute the hash of `"314"`, then roll it to `"141"` and `"415"` using the update formula.
4. For `s = "abcabcabc"`, what's `lps[-1]`, the period, and is s a repeated pattern?

<details><summary>Answer</summary>

1. | i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
   |---|---|---|---|---|---|---|---|
   | P | a | a | b | a | a | a | b |
   | lps | 0 | 1 | 0 | 1 | 2 | 2 | 3 |

   At i = 5: border "aa" (length 2) tries to extend with P[2] = 'b' ≠ 'a', so it falls back to lps[1] = 1. Then P[1] = 'a' matches, giving 2. At i = 6: P[2] = 'b' matches, giving 3 ("aab").
2. T = a a b a a b a a a b (indices 0–9). j climbs to 5 after "aabaa" (i = 0..4). At i = 5, T = 'b' vs P[5] = 'a' ✗ → j = lps[4] = 2. Now P[2] = 'b' ✓ → j = 3. i = 6 'a' ✓ j = 4, i = 7 'a' ✓ j = 5, i = 8 'a' vs P[5] 'a' ✓ j = 6, i = 9 'b' ✓ j = 7 = m. **Match at 9 − 7 + 1 = 3**. Fallback happened only at i = 5.
3. hash("314") = 3·100 + 1·10 + 4 = **314**. Roll: (314 − 3·100)·10 + 1 = **141**. Roll: (141 − 1·100)·10 + 5 = **415**. With a base of 10, the hash is just the number, which shows the formula drops the left digit and appends the right one.
4. lps = [0, 0, 0, 1, 2, 3, 4, 5, 6], so `lps[-1]` = **6**. Period = 9 − 6 = **3**, and 9 % 3 == 0, so **yes**: it's "abc" repeated 3 times.
</details>

---

## Hints (open only when stuck)

<details><summary>2 · First Occurrence</summary>

Build lps for the needle, then scan the haystack once. Return `i - m + 1` the first time j reaches m.
</details>

<details><summary>3 · Rotate String</summary>

Every rotation of s appears as a substring of `s + s`. Return `len(s) == len(goal) and goal in s + s` (or use KMP for the search).
</details>

<details><summary>4 · Repeated Substring Pattern</summary>

With lps on s, the smallest period is `n - lps[-1]`. It's a repetition if `lps[-1] > 0` and `n % period == 0`. (Trick alternative: `s in (s + s)[1:-1]`.)
</details>

<details><summary>5 · Repeated String Match</summary>

Repeat a until its length is ≥ len(b), giving k copies. b can only fit in k or k + 1 copies. Check both, otherwise return -1.
</details>

<details><summary>6 · Repeated DNA Sequences</summary>

Slide a window of 10 and keep "seen" and "repeated" sets. Rolling version: encode A/C/G/T as 2 bits each, so a window is a 20-bit integer: `h = ((h << 2) | code) & ((1 << 20) - 1)`.
</details>

<details><summary>7 · Longest Happy Prefix</summary>

It's exactly `s[:lps[-1]]`: the longest proper prefix that's also a suffix.
</details>

<details><summary>8 · Shortest Palindrome</summary>

Find the longest palindromic **prefix** of s: `lps(s + "#" + s[::-1])[-1]`. Add the reverse of the remaining suffix in front.
</details>

<details><summary>9 · Longest Duplicate Substring</summary>

If a duplicate of length L exists, one of length L − 1 does too, so binary search on L. For each L, hash every window with prefix hashes and look for a repeated hash (verify on a hit). O(n log n).
</details>

<details><summary>10 · Distinct Echo Substrings</summary>

An echo substring is `a + a`. For every start i and half-length k, compare `hash(i, i+k)` with `hash(i+k, i+2k)` in O(1). Store the hashes of the echoes in a set to count distinct ones. O(n²).
</details>

<details><summary>11 · Sum of Scores of Built Strings</summary>

The score of each suffix is the length of its common prefix with s. That's exactly the Z-array (with `z[0] = n`). Answer: `sum(z)`.
</details>
