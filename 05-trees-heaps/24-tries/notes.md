# 24 · Tries

> **Stage:** 05 Trees & Heaps · **Importance:** 🟡 Medium · **Prerequisites:** Hash Maps, Binary Trees
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **trie** (pronounced "try", from re*trie*val), also called a **prefix tree**, is a tree for storing **strings**, where:
- each **edge** represents **one character**,
- each **path from the root** spells a **prefix**,
- a node is marked **end-of-word** if the path to it spells a complete word.

```
Words: "car", "cat", "cart", "dog"

            (root)
            /    \
           c      d
           |      |
           a      o
          / \     |
         r*  t*   g*        (* = end of a word)
         |
         t*
```

Words that share a prefix **share nodes**: "car", "cat" and "cart" all reuse `c → a`.

What it's good at:
- **Insert / search a word:** O(L), where L is the word's length, **independent of how many words** are stored.
- **"Does any word start with this prefix?"** O(L). A hash set can't do that efficiently.
- **List all words with a given prefix** (autocomplete), **count words by prefix**, find the **shortest or longest matching prefix**.

A **binary trie** stores numbers bit by bit (0/1 edges) and solves **maximum XOR** problems.

## 2. Real-life example (daily things)

### 📖 The thumb-index tabs on a big dictionary

A thick paper dictionary has **tabs for each letter**. To find "cart", you open the **C** tab, then flip to the pages starting with **CA**, then **CAR**, then you find **CART**. Each letter narrows the search, and words with the same beginning sit **together**. That's a trie: one step per character.

### 🏠 Postal addresses

An address narrows down step by step: **Country → State → City → Street → House number**. Everyone in the same city **shares** the path up to that city. To find "all houses on MG Road, Kochi", you walk down to that street and list everything below it. That's a **prefix query**.

### 🌳 A family surname tree

All the "Sharma"s in a town branch off the same "Sh…" path. Then "Sha…" splits into "Shah", "Sharma" and "Shastri". Shared beginnings mean shared branches.

### 🔤 Playing a word game with a friend

You call out letters one at a time: "C… A… R…" and your friend says "that could still become **car**, **card**, **cart** or **carpet**". Your friend is walking down a trie in their head, and everything below the current node is a possible completion.

## 3. How it works (internals)

### The node

```python
class TrieNode:
    def __init__(self):
        self.children = {}      # char → TrieNode  (or a list of 26 for 'a'..'z')
        self.is_end = False     # does a word end here?
        self.count = 0          # optional: how many words pass through this node
```

| Children storage | Pros | Cons |
|---|---|---|
| `dict` | Only stores existing children, works with any alphabet | Hashing overhead |
| `[None] * 26` | Fast indexing (`ord(c) - ord('a')`) | 26 slots per node, mostly empty |

### Operations

- **Insert(word):** start at the root. For each character, follow the child or create it. Mark the last node `is_end = True`.
- **Search(word):** follow the characters. If any child is missing → False. At the end → return `node.is_end`.
- **StartsWith(prefix):** like search, but return True if you **reach the end of the prefix**, whether or not `is_end` is set.
- **Delete(word):** unmark `is_end`, then remove nodes on the way back up that have no children and don't end another word.
- **Autocomplete(prefix):** walk to the prefix node, then **DFS** below it to collect every word.

### Search with wildcards

For `.` meaning "any character" (Add and Search Words), a search becomes a **DFS**: at a `.`, try **every** child. In the worst case that explores many branches, but real data prunes it quickly.

### Trie + grid backtracking (Word Search II)

Instead of searching the grid once per word (slow), build a trie of **all** the words, then DFS from each cell, walking the trie **at the same time**. Stop as soon as the current path isn't a prefix of any word. That's one grid search for all the words, with heavy pruning.

### Binary trie for maximum XOR

Insert each number's bits from the **most significant** bit down (for example 31 → 0). To maximise `x ^ y`, walk the trie choosing the **opposite** bit of `x` at each level whenever that child exists, because a 1 in a high bit beats anything in the lower bits.

### Memory and variants

- A trie can use **a lot of memory** (one node per character in the worst case).
- **Compressed trie / radix tree (Patricia tree):** merges chains of single-child nodes into one edge labelled with a whole string. Used in IP routing tables and some key-value stores.
- **Suffix tries and suffix trees:** a trie of every suffix of a text, for fast substring queries. Advanced.
- **Ternary search tree:** a memory-friendly middle ground between a BST and a trie.

## 4. Operations & Complexity

Let L be the length of the word or prefix, N the number of words, and Σ the alphabet size.

| Operation | Trie | Hash set of words | Sorted list + bisect |
|---|---|---|---|
| Insert a word | **O(L)** | O(L) average (hashing) | O(L log N + N) |
| Search an exact word | **O(L)** | O(L) average | O(L log N) |
| Prefix exists? | **O(L)** | ❌ O(N·L) scan | O(L log N) |
| All words with a prefix (k results, total length K) | **O(L + K)** | ❌ O(N·L) | O(L log N + K) |
| Count words with a prefix | **O(L)** with `count` | ❌ | O(L log N) |
| Delete | O(L) | O(L) | O(N) |
| Space | O(total characters × node overhead), and it can be large | O(total characters) | O(total characters) |

| Binary trie (numbers of B bits) | Time |
|---|---|
| Insert | O(B) |
| Max XOR with any stored number | O(B) |
| Max XOR of any pair among n numbers | O(n·B) |

## 5. When to use / When not to

**Use a trie when:**
- You do **prefix** queries: autocomplete, search suggestions, "starts with", type-ahead.
- You **match many words against text or a grid** at once (Word Search II, a stream of characters).
- You want the **shortest or longest prefix** of a word that's in a dictionary (Replace Words, IP routing's longest-prefix match).
- You **count by prefix**, or compute prefix scores.
- You need **maximum or minimum XOR** pairs (binary trie).
- Spell checkers, T9 predictive text, routing tables, DNA sequence lookups.

**Use something else when:**
- You only need **exact-match** lookups → a hash set is simpler and lighter.
- Memory is tight and the strings share few prefixes → a hash set or sorted list.
- You need **substring** queries (not prefixes) → suffix structures or KMP (topic 41).
- There are only a few strings → a sorted list with `bisect` is often enough for prefix queries.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Basic trie** | insert / search / startsWith | Implement Trie, Counting Words With a Given Prefix |
| **Wildcard DFS** | At `.`, try every child | Design Add and Search Words Data Structure |
| **Shortest matching prefix** | Stop at the first `is_end` while walking | Replace Words |
| **Build words incrementally** | A word is valid only if every prefix is a word | Longest Word in Dictionary |
| **Autocomplete** | Walk to the prefix, then DFS (or store the top suggestions per node) | Search Suggestions System |
| **Prefix counts / scores** | `count` on each node, summed along the path | Sum of Prefix Scores of Strings, Map Sum Pairs |
| **Trie + backtracking on a grid** | Walk the trie and the grid together, prune dead prefixes | Word Search II |
| **Reversed trie for suffixes** | Insert reversed words, match a stream backwards | Stream of Characters |
| **Binary trie** | Choose the opposite bit greedily | Maximum XOR of Two Numbers in an Array |

## 7. Code template (Python)

```python
class TrieNode:
    __slots__ = ("children", "is_end", "count")

    def __init__(self):
        self.children = {}
        self.is_end = False
        self.count = 0                           # words passing through this node


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for c in word:
            node = node.children.setdefault(c, TrieNode())
            node.count += 1
        node.is_end = True

    def _walk(self, s):
        node = self.root
        for c in s:
            node = node.children.get(c)
            if node is None:
                return None
        return node

    def search(self, word):
        node = self._walk(word)
        return node is not None and node.is_end

    def starts_with(self, prefix):
        return self._walk(prefix) is not None

    def count_prefix(self, prefix):
        node = self._walk(prefix)
        return node.count if node else 0

    def autocomplete(self, prefix, limit=None):
        node = self._walk(prefix)
        out = []

        def dfs(n, path):
            if limit is not None and len(out) >= limit:
                return
            if n.is_end:
                out.append(prefix + "".join(path))
            for c in sorted(n.children):         # alphabetical suggestions
                path.append(c)
                dfs(n.children[c], path)
                path.pop()

        if node:
            dfs(node, [])
        return out

    def delete(self, word):
        """Remove the word if present. Prunes nodes that become unused."""
        if not self.search(word):
            return False
        node = self.root
        for c in word:
            child = node.children[c]
            child.count -= 1
            if child.count == 0:                 # no other word uses this branch
                del node.children[c]
                return True
            node = child
        node.is_end = False
        return True


# ---------- Wildcard search ('.' matches any character) ----------
class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def add(self, word):
        node = self.root
        for c in word:
            node = node.children.setdefault(c, TrieNode())
        node.is_end = True

    def search(self, word):
        def dfs(node, i):
            if i == len(word):
                return node.is_end
            c = word[i]
            if c == ".":
                return any(dfs(child, i + 1) for child in node.children.values())
            child = node.children.get(c)
            return child is not None and dfs(child, i + 1)
        return dfs(self.root, 0)


# ---------- Shortest matching prefix ----------
def replace_words(roots, sentence):
    t = Trie()
    for r in roots:
        t.insert(r)

    def shortest_root(word):
        node = t.root
        for i, c in enumerate(word):
            node = node.children.get(c)
            if node is None:
                return word
            if node.is_end:
                return word[:i + 1]
        return word

    return " ".join(shortest_root(w) for w in sentence.split())


# ---------- Binary trie: maximum XOR of any pair ----------
def find_maximum_xor(nums, bits=31):
    root = {}
    for x in nums:                               # insert bits, most significant first
        node = root
        for b in range(bits, -1, -1):
            node = node.setdefault((x >> b) & 1, {})
    best = 0
    for x in nums:
        node, cur = root, 0
        for b in range(bits, -1, -1):
            bit = (x >> b) & 1
            want = 1 - bit                       # the opposite bit gives a 1 in the XOR
            if want in node:
                cur |= 1 << b
                node = node[want]
            else:
                node = node[bit]
        best = max(best, cur)
    return best


if __name__ == "__main__":
    t = Trie()
    for w in ["car", "cat", "cart", "dog", "card"]:
        t.insert(w)
    assert t.search("car") and not t.search("ca") and t.starts_with("ca")
    assert not t.starts_with("cow")
    assert t.count_prefix("car") == 3 and t.count_prefix("d") == 1 and t.count_prefix("x") == 0
    assert t.autocomplete("car") == ["car", "card", "cart"]
    assert t.autocomplete("ca", limit=2) == ["car", "card"]
    assert t.delete("cart") and not t.search("cart") and t.search("car") and t.search("card")
    assert t.delete("dog") and not t.starts_with("d") and not t.delete("dog")

    wd = WordDictionary()
    for w in ["bad", "dad", "mad"]:
        wd.add(w)
    assert not wd.search("pad") and wd.search("bad") and wd.search(".ad") and wd.search("b..")
    assert not wd.search("b.")

    assert replace_words(["cat", "bat", "rat"], "the cattle was rattled by the battery") == \
        "the cat was rat by the bat"
    assert find_maximum_xor([3, 10, 5, 25, 2, 8]) == 28
    print("all trie examples passed")
```

## 8. Pitfalls & edge cases

- **Search vs starts_with.** Search must check `is_end`, otherwise "ca" would wrongly match because "car" exists.
- **Marking the end on the wrong node.** Set `is_end` on the node **after** the last character, not on its parent.
- **Empty strings.** Inserting `""` marks the **root** as an end. Decide whether that's allowed.
- **Delete must not break other words.** Only remove nodes that no other word uses (use a `count` or check `children` / `is_end`).
- **Memory blow-up** with `[None] * 26` arrays across many nodes. Prefer a `dict` for sparse alphabets.
- **Case and alphabet.** Normalise the case. Fixed 26-slot arrays break on uppercase letters, digits or Unicode.
- **Wildcard DFS can explode** with many `.`s and a large trie. Prune early.
- **Word Search II:** remove found words from the trie (or clear `is_end`) to avoid duplicates, and prune empty branches to speed things up.
- **Binary trie bit width.** Use enough bits for the maximum value (31 for 32-bit non-negative ints). Negative numbers need special handling.
- **Recursion depth** equals the word length, which is usually fine.

## 9. Quick revision (cheat sheet)

- A trie is a tree where **edges are characters** and **paths are prefixes**. Shared prefixes share nodes.
- Node = `children` (dict or 26-array) + `is_end` (+ an optional `count`).
- Insert, search and startsWith are **O(L)**, independent of the number of words.
- **Search checks `is_end`. startsWith doesn't.**
- Autocomplete: walk to the prefix → DFS below. Prefix counts: a `count` per node.
- Wildcards → DFS over all children at `.`.
- Word Search II → **trie + grid backtracking** with pruning.
- Binary trie → **maximum XOR**: greedily choose the opposite bit from the MSB down.
- Exact-match only → a hash set is simpler. Many shared prefixes or prefix queries → a trie.
