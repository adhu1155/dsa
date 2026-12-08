# 04 · Strings — Practice Problems

> **Stage:** 01 Foundations · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

For each problem, ask yourself: *Am I building the string efficiently? Did I handle empty strings, spaces and case?*

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 1108 · Defanging an IP Address | Easy | Build with list + join | [LeetCode](https://leetcode.com/problems/defanging-an-ip-address/) | ⬜ | | |
| 2 | 709 · To Lower Case | Easy | Character arithmetic | [LeetCode](https://leetcode.com/problems/to-lower-case/) | ⬜ | | Try without `.lower()` |
| 3 | 58 · Length of Last Word | Easy | Scan from the end | [LeetCode](https://leetcode.com/problems/length-of-last-word/) | ⬜ | | |
| 4 | 344 · Reverse String | Easy | In-place swap | [LeetCode](https://leetcode.com/problems/reverse-string/) | ⬜ | | |
| 5 | 1768 · Merge Strings Alternately | Easy | Build with list + join | [LeetCode](https://leetcode.com/problems/merge-strings-alternately/) | ⬜ | | |
| 6 | 14 · Longest Common Prefix | Easy | Vertical scanning | [LeetCode](https://leetcode.com/problems/longest-common-prefix/) | ⬜ | | |
| 7 | 13 · Roman to Integer | Easy | Parsing / look-ahead | [LeetCode](https://leetcode.com/problems/roman-to-integer/) | ⬜ | | |
| 8 | 125 · Valid Palindrome | Easy | Compare from both ends | [LeetCode](https://leetcode.com/problems/valid-palindrome/) | ⬜ | | |
| 9 | 387 · First Unique Character in a String | Easy | Frequency count | [LeetCode](https://leetcode.com/problems/first-unique-character-in-a-string/) | ⬜ | | |
| 10 | 28 · Find the Index of the First Occurrence in a String | Easy | Substring search | [LeetCode](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) | ⬜ | | Write it without `find()` |
| 11 | 151 · Reverse Words in a String | Medium | Split → transform → join | [LeetCode](https://leetcode.com/problems/reverse-words-in-a-string/) | ⬜ | | |
| 12 | 443 · String Compression | Medium | Run-length grouping, in place | [LeetCode](https://leetcode.com/problems/string-compression/) | ⬜ | | |
| 13 | 6 · Zigzag Conversion | Medium | Simulation with row buckets | [LeetCode](https://leetcode.com/problems/zigzag-conversion/) | ⬜ | | |
| 14 | 12 · Integer to Roman | Medium | Greedy table lookup | [LeetCode](https://leetcode.com/problems/integer-to-roman/) | ⬜ | | |
| 15 | 8 · String to Integer (atoi) | Medium | Careful parsing + clamping | [LeetCode](https://leetcode.com/problems/string-to-integer-atoi/) | ⬜ | | Edge cases galore |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>7 · Roman to Integer</summary>

Walk left to right. If the current symbol's value is **less than the next one**, subtract it (as in IV, IX, XL…). Otherwise add it.
</details>

<details><summary>9 · First Unique Character</summary>

Do two passes: count every character, then find the first index whose count is 1. That's O(n) time and O(1) space, because there are at most 26 letters.
</details>

<details><summary>12 · String Compression</summary>

Use a **read** index and a **write** index on the same list. For each group, write the character, then the digits of the count (only if the count is greater than 1).
</details>

<details><summary>13 · Zigzag Conversion</summary>

Make `numRows` lists. Walk the string, appending each character to the current row, and flip direction at the top and bottom rows. Join the rows at the end. Edge case: `numRows == 1`.
</details>

<details><summary>14 · Integer to Roman</summary>

Use a table ordered from largest to smallest that **includes the subtractive pairs**: 1000 M, 900 CM, 500 D, 400 CD, … 4 IV, 1 I. Repeatedly take the largest value that fits.
</details>

<details><summary>15 · String to Integer (atoi)</summary>

Go step by step: skip leading spaces → optional sign → read digits until a non-digit → clamp to `[-2³¹, 2³¹ − 1]`. Test `""`, `"   "`, `"+-1"`, `"-91283472332"` and `"words 987"`.
</details>
