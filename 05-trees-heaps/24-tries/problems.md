# 24 · Tries — Practice Problems

> **Stage:** 05 Trees & Heaps · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Make sure you can write `insert`, `search` and `starts_with` from memory (problem 2) before moving on.
For each problem, decide what each node needs to store beyond `children` and `is_end`: a count, a score, the word itself, or a list of suggestions.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 2185 · Counting Words With a Given Prefix | Easy | Prefix check (trie or `startswith`) | [LeetCode](https://leetcode.com/problems/counting-words-with-a-given-prefix/) | ⬜ | | Warm-up |
| 2 | 208 · Implement Trie (Prefix Tree) | Medium | Basic trie | [LeetCode](https://leetcode.com/problems/implement-trie-prefix-tree/) | ⬜ | | The core template |
| 3 | 211 · Design Add and Search Words Data Structure | Medium | Wildcard DFS | [LeetCode](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | ⬜ | | |
| 4 | 648 · Replace Words | Medium | Shortest matching prefix | [LeetCode](https://leetcode.com/problems/replace-words/) | ⬜ | | |
| 5 | 720 · Longest Word in Dictionary | Medium | Build words incrementally | [LeetCode](https://leetcode.com/problems/longest-word-in-dictionary/) | ⬜ | | |
| 6 | 677 · Map Sum Pairs | Medium | Prefix sums in the nodes | [LeetCode](https://leetcode.com/problems/map-sum-pairs/) | ⬜ | | |
| 7 | 1268 · Search Suggestions System | Medium | Autocomplete | [LeetCode](https://leetcode.com/problems/search-suggestions-system/) | ⬜ | | Also solvable with sort + bisect |
| 8 | 421 · Maximum XOR of Two Numbers in an Array | Medium | Binary trie | [LeetCode](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | ⬜ | | Uses topic 13 |
| 9 | 2416 · Sum of Prefix Scores of Strings | Hard | Prefix counts | [LeetCode](https://leetcode.com/problems/sum-of-prefix-scores-of-strings/) | ⬜ | | |
| 10 | 212 · Word Search II | Hard | Trie + grid backtracking | [LeetCode](https://leetcode.com/problems/word-search-ii/) | ⬜ | | A classic hard problem |
| 11 | 1032 · Stream of Characters | Hard | Reversed trie | [LeetCode](https://leetcode.com/problems/stream-of-characters/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>3 · Add and Search Words</summary>

A normal trie insert. For search, use DFS by index: a normal character follows one child, and `.` tries **every** child. Return True if any branch reaches the end with `is_end` set.
</details>

<details><summary>4 · Replace Words</summary>

Insert all the roots. For each word in the sentence, walk the trie and stop at the **first** node with `is_end` set. That's the shortest root. If the walk falls off the trie, keep the word as it is.
</details>

<details><summary>5 · Longest Word in Dictionary</summary>

Insert all the words. DFS (or BFS) from the root, only moving into children with `is_end` set, because every prefix must itself be a word. Track the longest word, breaking ties by the lexicographically smaller one.
</details>

<details><summary>6 · Map Sum Pairs</summary>

Keep a dict of each key's current value. On insert, compute `delta = new - old` and add `delta` to the `score` of every node along the key's path. `sum(prefix)` is then the `score` at the prefix node.
</details>

<details><summary>7 · Search Suggestions System</summary>

Trie: at each node, store up to 3 lexicographically smallest words passing through (insert the words in sorted order). Or sort the products and, for each typed prefix, `bisect_left` and check the next 3 entries.
</details>

<details><summary>8 · Maximum XOR</summary>

Insert every number's 32 bits from the MSB. For each number, walk the trie preferring the opposite bit at each level, and build up the XOR value. Take the maximum over all numbers.
</details>

<details><summary>9 · Sum of Prefix Scores</summary>

When inserting, increment `count` on every node along the path. A word's score is the sum of `count` along its own path.
</details>

<details><summary>10 · Word Search II</summary>

Build a trie of the words, storing the full word at its end node. DFS from every cell, moving in the trie at the same time. Mark cells as visited while on the path. When you reach a node holding a word, record it and clear it (so it isn't found twice). Prune trie nodes that become empty.
</details>

<details><summary>11 · Stream of Characters</summary>

Insert every word **reversed**. Keep the recent characters in a buffer (at most as long as the longest word). On each query, walk the trie from the newest character backwards. If you hit `is_end`, return True.
</details>
