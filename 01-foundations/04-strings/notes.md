# 04 · Strings

> **Stage:** 01 Foundations · **Importance:** 🔴 Critical · **Prerequisites:** Arrays
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **string** is a **sequence of characters**, like `"hello"`. Under the hood it behaves much like an **array of characters**: indexed from 0, with O(1) access by index.

In Python:
- `str` is a sequence of **Unicode code points**. It handles any language and emoji.
- Strings are **immutable**: once created, a string can never be changed. Every "modification" creates a **new string**.
- There's no separate `char` type. A single character is just a string of length 1.

Strings matter because nearly all real-world data passes through them: user input, file contents, JSON, URLs, logs, CSV, HTML.

## 2. Real-life example (daily things)

### 📿 A bead necklace with letters

A string is like a necklace of letter beads: **H-E-L-L-O**.
- **Look at bead #1 (O(1)):** you can point straight at the second bead, `"E"`.
- **Count the beads (O(1) in Python):** the length is stored.
- **Find a bead with "L" (O(n)):** slide your fingers along until you find one.

### 🖊️ Writing in ink (immutability)

A string is like a sentence **written in pen**. You can't erase one letter. To fix a typo you **rewrite the whole line** on a new page. That's what `s.replace(...)` or `s + "x"` does: it builds a brand-new string.

So if you add one word at a time by rewriting the whole sentence on a new page each time, a 100-word sentence means rewriting about 5,000 words. That's **O(n²)**.

### 🗒️ Sticky notes, then write once (`"".join`)

The smart approach: write each word on a **sticky note** (append to a list, cheap), then copy them all onto the final page **once** (`"".join(notes)`). That's **O(n)**.

### 🔤 Letter tiles in a word game

To check whether two words are **anagrams** ("listen" and "silent"), count each letter tile. If the counts match, they're anagrams. That's the **frequency counting** pattern.

## 3. How it works (internals)

### Memory representation

- Each character is stored as a number (its **code point**): `ord("A") == 65` and `chr(97) == "a"`.
- CPython uses a compact internal format (PEP 393). It stores 1, 2 or 4 bytes per character depending on the widest character in the string, so **indexing stays O(1)** even with Unicode.
- Strings are **hashable** because they're immutable. That's why they can be dict keys and set members.

### Immutability consequences

```python
s = "cat"
s[0] = "b"        # ❌ TypeError: 'str' object does not support item assignment
s = "b" + s[1:]   # ✅ creates a NEW string "bat"; the old "cat" is discarded
```

To edit a string many times, convert it to a **list of characters**, edit the list, and then `"".join()` it.

### Encoding vs characters

- `str` holds characters. `bytes` holds raw bytes.
- `"é".encode("utf-8")` → `b'\xc3\xa9'` (2 bytes). `len("é") == 1`, but `len("é".encode()) == 2`.
- Interview problems usually assume ASCII or lowercase English letters. **Read the constraints.**

### Comparison

- `==` compares character by character: O(n) in the worst case.
- `<` compares **lexicographically** (dictionary order, by code point): `"apple" < "banana"`, and `"Z" < "a"` because uppercase letters have smaller codes.

## 4. Operations & Complexity

Let `n = len(s)` and `m = len(t)`.

| Operation | Python | Time | Notes |
|---|---|---|---|
| Access char | `s[i]` | O(1) | |
| Length | `len(s)` | O(1) | |
| Slice | `s[i:j]` | O(j − i) | Creates a new string |
| Concatenate | `s + t` | O(n + m) | New string |
| Repeat | `s * k` | O(n · k) | |
| Build from parts | `"".join(parts)` | O(total length) | ✅ The right way to build strings |
| Substring search | `t in s`, `s.find(t)` | O(n · m) naive worst case | CPython 3.10+ uses a smarter algorithm for longer patterns, so it's close to linear in practice |
| Count | `s.count(t)` | O(n · m) naive worst case | Same as above |
| Replace | `s.replace(a, b)` | O(n) | New string |
| Split / strip | `s.split()`, `s.strip()` | O(n) | |
| Case change | `s.lower()`, `s.upper()` | O(n) | |
| Reverse | `s[::-1]` | O(n) | |
| Compare | `s == t`, `s < t` | O(min(n, m)) | |
| Sort characters | `"".join(sorted(s))` | O(n log n) | |
| Char checks | `c.isalnum()`, `c.isdigit()`, `c.isalpha()` | O(1) per char | |
| Char ↔ code | `ord(c)`, `chr(x)` | O(1) | |
| Hash | `hash(s)` | O(n) the first time, then cached | |

## 5. When to use / When not to

**Use plain `str` when:**
- You're storing or reading text, using it as a key, or comparing it.
- You only make a few modifications.

**Use something else when:**
- **Many edits or appends** → build a `list` of characters or parts, then `"".join()`. You can also use `io.StringIO`.
- **Counting characters** → `collections.Counter`, or a `[0] * 26` array for lowercase letters.
- **Prefix lookups across many words** (autocomplete) → a Trie (topic 24).
- **Repeated pattern searches in big text** → KMP / Rabin-Karp (topic 41), or the `re` module.
- **Raw binary data** → `bytes` / `bytearray` (`bytearray` is mutable).

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Frequency count** | Count chars with `Counter` or `[0] * 26` | Valid Anagram, Ransom Note, First Unique Character |
| **Build with a list + join** | Avoid O(n²) concatenation | Reverse Words, String Compression |
| **Reverse / palindrome** | Compare from both ends | Valid Palindrome, Reverse String |
| **Split → transform → join** | Process words | Reverse Words in a String, Length of Last Word |
| **Character arithmetic** | `ord(c) - ord('a')` maps a letter to 0..25 | Caesar cipher, counting arrays |
| **Vertical scanning** | Compare the same index across strings | Longest Common Prefix |
| **Run-length / group consecutive** | Walk while chars repeat | String Compression, Count and Say |
| **Parsing with a state machine** | Handle spaces, signs, digits and overflow step by step | String to Integer (atoi), Roman to Integer |
| **Sorted signature** | `sorted(s)` as a canonical form | Group Anagrams (with a hash map) |

Two pointers (topic 09) and sliding window (topic 10) are used heavily on strings too.

## 7. Code template (Python)

```python
from collections import Counter


# ---------- Building strings efficiently ----------
def build_csv_row(values):
    parts = []
    for v in values:
        parts.append(str(v))        # O(1) amortized each
    return ",".join(parts)          # O(total length) once


# ---------- Frequency counting ----------
def char_counts_az(s):
    """Lowercase a-z only: fixed array of 26 → O(1) extra space."""
    counts = [0] * 26
    for c in s:
        counts[ord(c) - ord("a")] += 1
    return counts


def is_anagram(s, t):
    return len(s) == len(t) and Counter(s) == Counter(t)   # O(n)


# ---------- Palindrome (ignoring non-alphanumerics and case) ----------
def is_palindrome(s):
    i, j = 0, len(s) - 1
    while i < j:
        if not s[i].isalnum():
            i += 1
        elif not s[j].isalnum():
            j -= 1
        elif s[i].lower() != s[j].lower():
            return False
        else:
            i, j = i + 1, j - 1
    return True


# ---------- Split → transform → join ----------
def reverse_words(s):
    """'  the sky  is blue ' → 'blue is sky the'"""
    return " ".join(reversed(s.split()))      # split() with no args drops extra spaces


# ---------- In-place edits: convert to a list ----------
def reverse_string_in_place(chars):
    """chars is a list of characters (strings are immutable)."""
    i, j = 0, len(chars) - 1
    while i < j:
        chars[i], chars[j] = chars[j], chars[i]
        i, j = i + 1, j - 1
    return chars


# ---------- Vertical scanning ----------
def longest_common_prefix(words):
    if not words:
        return ""
    for i, c in enumerate(words[0]):
        for w in words[1:]:
            if i >= len(w) or w[i] != c:
                return words[0][:i]
    return words[0]


# ---------- Run-length grouping ----------
def compress(s):
    """'aaabccdddd' → 'a3b1c2d4'"""
    out, i = [], 0
    while i < len(s):
        j = i
        while j < len(s) and s[j] == s[i]:
            j += 1
        out.append(f"{s[i]}{j - i}")
        i = j
    return "".join(out)


# ---------- Parsing with care ----------
def parse_int(s):
    """Simplified atoi: skip spaces, optional sign, digits until a non-digit, clamp to 32-bit."""
    INT_MAX, INT_MIN = 2**31 - 1, -(2**31)
    i, n = 0, len(s)
    while i < n and s[i] == " ":
        i += 1
    sign = 1
    if i < n and s[i] in "+-":
        sign = -1 if s[i] == "-" else 1
        i += 1
    num = 0
    while i < n and s[i].isdigit():
        num = num * 10 + (ord(s[i]) - ord("0"))
        i += 1
    return max(INT_MIN, min(INT_MAX, sign * num))


# ---------- Character arithmetic ----------
def caesar_shift(s, k):
    out = []
    for c in s:
        if c.islower():
            out.append(chr((ord(c) - ord("a") + k) % 26 + ord("a")))
        else:
            out.append(c)
    return "".join(out)


if __name__ == "__main__":
    assert build_csv_row([1, "a", 2.5]) == "1,a,2.5"
    assert char_counts_az("abca")[:3] == [2, 1, 1]
    assert is_anagram("listen", "silent") and not is_anagram("rat", "car")
    assert is_palindrome("A man, a plan, a canal: Panama")
    assert reverse_words("  the sky  is blue ") == "blue is sky the"
    assert reverse_string_in_place(list("hello")) == list("olleh")
    assert longest_common_prefix(["flower", "flow", "flight"]) == "fl"
    assert compress("aaabccdddd") == "a3b1c2d4"
    assert parse_int("   -42abc") == -42 and parse_int("99999999999") == 2**31 - 1
    assert caesar_shift("xyz", 3) == "abc"
    print("all string examples passed")
```

## 8. Pitfalls & edge cases

- **Concatenating with `+=` in a loop** → potentially O(n²). Use a list and `"".join()`.
- **Trying to mutate:** `s[i] = "x"` raises `TypeError`. Convert with `list(s)` first.
- **Empty string `""`.** `s[0]` fails. Note that `"" in s` is always `True`.
- **Case sensitivity.** `"A" != "a"`. Normalise with `.lower()` when the problem says "ignore case". (For real-world Unicode, `.casefold()` is more correct.)
- **Whitespace.** `split()` (no argument) collapses runs of spaces. `split(" ")` keeps empty strings: `"a  b".split(" ") == ["a", "", "b"]`.
- **Unicode surprises.** `len("👍🏽") == 2`, and accented characters can be composed in more than one way. Usually not relevant in interviews, but it matters in production.
- **Lexicographic order ≠ numeric order.** `"10" < "9"` is `True`. Convert to `int` when comparing numbers.
- **Building a 26-slot array** assumes lowercase a–z. Check the constraints for uppercase letters, digits or full ASCII (128 or 256).
- **Overflow in parsing.** In Python ints never overflow, but problems like atoi still expect you to **clamp to 32-bit**.
- **`s.find()` returns −1** when there's no match, but `s.index()` raises `ValueError`.

## 9. Quick revision (cheat sheet)

- A string is an **immutable array of characters**: O(1) index, and every change creates a new string.
- Build strings with **`list` + `"".join()`**, never `+=` in a loop.
- `ord(c) - ord("a")` → index 0..25. A `[0] * 26` count array uses O(1) space.
- `Counter(s)` for frequency. `sorted(s)` for a canonical anagram key.
- `split()` → transform → `join()` for word problems.
- Palindrome → compare from both ends and skip non-alphanumerics.
- Edge cases: empty string, single character, all spaces, mixed case, punctuation, Unicode, numbers stored as strings.
- Substring search: the naive algorithm is O(n·m) worst case. KMP (topic 41) guarantees O(n + m), and that's what interviews expect you to know.
