# 13 · Bit Manipulation

> **Stage:** 03 Core Techniques · **Importance:** 🟡 Medium · **Prerequisites:** Big-O
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

Computers store every integer in **binary**, as a sequence of **bits** (0s and 1s).
**Bit manipulation** means working directly on those bits with **bitwise operators**. Each one is a single, very fast CPU instruction.

```
13 in binary = 1101  = 1·8 + 1·4 + 0·2 + 1·1
bit position:  3210
```

| Operator | Name | Rule (bit by bit) | Example (`a = 1100`, `b = 1010`) |
|---|---|---|---|
| `a & b` | AND | 1 only if **both** are 1 | `1000` |
| `a \| b` | OR | 1 if **either** is 1 | `1110` |
| `a ^ b` | XOR | 1 if they're **different** | `0110` |
| `~a` | NOT | Flip every bit (in Python, `~a == -a - 1`) | `~12 == -13` |
| `a << k` | Left shift | Shift left, fill with 0s (= `a × 2ᵏ`) | `3 << 2 == 12` |
| `a >> k` | Right shift | Shift right (= `a // 2ᵏ`) | `12 >> 2 == 3` |

Uses: **compact storage of flags** (permissions, feature toggles), **sets as integers** (bitmasks), **tricks** that solve some problems in O(1) space, plus **hashing, cryptography, compression, graphics and networking** (IP subnet masks).

## 2. Real-life example (daily things)

### 💡 A row of light switches

Picture 8 light switches in a row, each **on (1)** or **off (0)**. The whole row is one number: `10110010`.
- **Turn switch 3 on:** OR with a mask that has only bit 3 set → `x | (1 << 3)`.
- **Turn switch 3 off:** AND with a mask that has every bit set *except* bit 3 → `x & ~(1 << 3)`.
- **Flip switch 3:** XOR → `x ^ (1 << 3)`.
- **Is switch 3 on?** AND with the mask and check whether the result is nonzero → `x & (1 << 3) != 0`.

### 💊 A weekly pill organiser

A box with 7 compartments, Mon to Sun. Each compartment is **taken (1)** or **not taken (0)**, so the whole week fits in **one 7-bit number**.
- "Did I take Wednesday's pill?" → check bit 2.
- "Which days did **both** my parents take their pills?" → `mom & dad`.
- "Which days did **at least one** of them?" → `mom | dad`.
- "Which days did **exactly one** of them?" → `mom ^ dad`.

### 🧦 Finding the unmatched sock (XOR)

You pull socks out of the laundry. Every sock has a pair **except one**. Imagine each matching pair **cancels out** as you lay them down. When you're done, only the odd sock is left. That's XOR: `x ^ x = 0` and `x ^ 0 = x`, so XOR-ing every number leaves the single unpaired one.

### 📄 Folding paper (shifts)

Each fold **doubles** the thickness, which is `<< 1`. Unfolding halves it: `>> 1`. Shifting left by k multiplies by 2ᵏ.

### 🍕 Choosing pizza toppings (bitmasks for subsets)

With 4 toppings, every possible pizza is a 4-bit number: `0000` (plain) up to `1111` (everything). Counting from 0 to 15 lists **all 16 possible pizzas**. That's how bitmasks enumerate every subset.

## 3. How it works (internals)

### Binary basics

- Bit `i` (counting from 0 on the right) is worth `2ⁱ`.
- An n-bit number holds values `0 .. 2ⁿ − 1`.
- Powers of two have **exactly one** bit set: `1, 10, 100, 1000…`.

### Negative numbers: two's complement

In fixed-width integers (C, Java, and on LeetCode in other languages), `-x` is stored as `~x + 1`:

```
 5 = 0000 0101
~5 = 1111 1010
-5 = 1111 1011     (~5 + 1)
```

The highest bit acts as the sign. A 32-bit signed int ranges over `−2³¹ .. 2³¹ − 1`.

### Python specifics ⚠️

- Python ints have **arbitrary precision**: no overflow, and no fixed 32 or 64 bits.
- Negative numbers behave as if they have **infinitely many leading 1s**. So `-1 >> 10 == -1`, and loops like `while n: n >>= 1` **never end** for negative `n`.
- To imitate 32-bit behaviour, **mask** with `& 0xFFFFFFFF`, and convert back to signed when bit 31 is set: `x if x < 2**31 else x - 2**32`.
- Helpers: `bin(x)` → `'0b1101'`, `int('1101', 2)` → 13, `x.bit_length()`, and `x.bit_count()` (Python 3.10+, counts the 1 bits).
- Python's `>>` on negative numbers is an **arithmetic** shift (it rounds toward −∞).

### The essential tricks

| Trick | Expression | Why it works |
|---|---|---|
| Is bit i set? | `(x >> i) & 1` | Move bit i to position 0 and mask it |
| Set bit i | `x \| (1 << i)` | OR with 1 forces it on |
| Clear bit i | `x & ~(1 << i)` | AND with 0 forces it off |
| Toggle bit i | `x ^ (1 << i)` | XOR with 1 flips it |
| Is x odd? | `x & 1` | The lowest bit |
| Clear the lowest set bit | `x & (x - 1)` | `x - 1` flips the lowest 1 and every 0 below it |
| Isolate the lowest set bit | `x & -x` | Two's complement keeps only that bit |
| Is x a power of two? | `x > 0 and x & (x - 1) == 0` | Exactly one bit is set |
| Count set bits | Loop `x &= x - 1` (Kernighan) or `x.bit_count()` | Each step removes one 1 |
| XOR cancellation | `a ^ a = 0`, `a ^ 0 = a` | Pairs cancel. XOR is commutative and associative |
| Swap without a temp variable | `a ^= b; b ^= a; a ^= b` | A party trick. Use `a, b = b, a` in Python |
| Multiply / divide by 2ᵏ | `x << k`, `x >> k` | Shifting binary digits |
| All subsets of n items | `for mask in range(1 << n)` | Each mask is one subset |
| Lowest k bits | `x & ((1 << k) - 1)` | A mask of k ones |

## 4. Operations & Complexity

| Operation | Time | Notes |
|---|---|---|
| `&`, `\|`, `^`, `~`, `<<`, `>>` on machine-size ints | **O(1)** | A single CPU instruction. In Python it's O(number of digits) for huge ints |
| Check / set / clear / toggle one bit | O(1) | |
| Count set bits (loop over all bits) | O(number of bits) | |
| Count set bits (Kernighan) | O(number of **set** bits) | |
| `bit_count()` | O(1) for word-size ints | Python 3.10+ |
| Enumerate all subsets of n items | O(2ⁿ · n) | |
| Enumerate the submasks of a mask | O(2^(popcount)) | `sub = (sub - 1) & mask` |
| Counting Bits for 0..n (DP) | O(n) | `bits[i] = bits[i >> 1] + (i & 1)` |

**Space:** a bitmask stores n booleans in **n bits** instead of n list slots. That's a huge saving for sets of small integers.

## 5. When to use / When not to

**Use bit manipulation when:**
- A problem mentions **"single number"**, **"appears twice except one"** or **"missing number"** → XOR cancellation.
- It asks for **O(1) extra space** where a hash set would otherwise be needed.
- You need to represent a **set of ≤ ~20 items** compactly, as a DP state or to enumerate subsets.
- Powers of two, binary representation, counting bits, reversing bits.
- You're storing **flags or permissions**: Unix file permissions (`rwx` = `111`), feature flags, game states.
- In low-level work: networking (subnet masks), graphics, hashing, compression, cryptography.

**Avoid it when:**
- It makes the code **cryptic** with no real benefit. Readability matters more than a micro-optimisation.
- The set can contain **large or unbounded values** → use a `set`.
- In Python, for pure speed tricks like `x << 1` instead of `x * 2`. The interpreter overhead dominates anyway.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **XOR cancellation** | XOR everything; the pairs vanish | Single Number, Missing Number, Find the Difference |
| **Split by a distinguishing bit** | The lowest set bit of `a ^ b` separates two unique numbers | Single Number III |
| **Count bits at each position** | Sum bit i across all numbers, mod 3 | Single Number II |
| **Clear the lowest bit** | `x & (x - 1)` | Number of 1 Bits, Power of Two |
| **Counting bits DP** | `bits[i] = bits[i >> 1] + (i & 1)` | Counting Bits |
| **Bit-by-bit construction** | Shift the result left, add the next bit | Reverse Bits |
| **Compare bit by bit** | XOR, then count the 1s | Hamming Distance, Minimum Flips |
| **Masks** | Build a mask of the right width | Number Complement |
| **Common prefix** | Shift right until equal, then shift back | Bitwise AND of Numbers Range |
| **Add without +** | XOR = sum without carry, `(a & b) << 1` = carry | Sum of Two Integers |
| **Bitmask subsets** | `for mask in range(1 << n)` | Subsets, bitmask DP |
| **Gray code** | `i ^ (i >> 1)` | Gray Code |

## 7. Code template (Python)

```python
# ---------- Single-bit operations ----------
def get_bit(x, i):    return (x >> i) & 1
def set_bit(x, i):    return x | (1 << i)
def clear_bit(x, i):  return x & ~(1 << i)
def toggle_bit(x, i): return x ^ (1 << i)


def is_power_of_two(x):
    return x > 0 and x & (x - 1) == 0


def count_ones(x):
    """Kernighan: one iteration per set bit. Assumes x >= 0."""
    count = 0
    while x:
        x &= x - 1          # clear the lowest set bit
        count += 1
    return count            # Python 3.10+: x.bit_count()


def lowest_set_bit(x):
    return x & -x


# ---------- XOR cancellation ----------
def single_number(nums):
    result = 0
    for x in nums:
        result ^= x         # pairs cancel, the single number remains
    return result


def missing_number(nums):
    """nums contains 0..n with one number missing."""
    result = len(nums)
    for i, x in enumerate(nums):
        result ^= i ^ x
    return result


# ---------- Split by a distinguishing bit: two single numbers ----------
def single_number_iii(nums):
    xor_all = 0
    for x in nums:
        xor_all ^= x                     # = a ^ b
    diff_bit = xor_all & -xor_all        # a and b differ at this bit
    a = 0
    for x in nums:
        if x & diff_bit:
            a ^= x
    return sorted([a, xor_all ^ a])


# ---------- Counting bits DP ----------
def counting_bits(n):
    bits = [0] * (n + 1)
    for i in range(1, n + 1):
        bits[i] = bits[i >> 1] + (i & 1)
    return bits


# ---------- Bit-by-bit construction ----------
def reverse_bits_32(n):
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result


def hamming_distance(a, b):
    return count_ones(a ^ b)


def number_complement(num):
    mask = (1 << num.bit_length()) - 1   # all ones, as wide as num
    return num ^ mask


# ---------- Add without + (32-bit simulation in Python) ----------
def add(a, b):
    MASK, MAX = 0xFFFFFFFF, 0x7FFFFFFF
    while b & MASK:
        a, b = (a ^ b) & MASK, ((a & b) << 1) & MASK
    return a if a <= MAX else ~(a ^ MASK)   # convert back to a signed Python int


# ---------- Bitmask subsets ----------
def all_subsets(items):
    n = len(items)
    return [[items[i] for i in range(n) if mask >> i & 1] for mask in range(1 << n)]


def gray_code(n):
    return [i ^ (i >> 1) for i in range(1 << n)]


if __name__ == "__main__":
    x = 0b1010
    assert get_bit(x, 1) == 1 and get_bit(x, 2) == 0
    assert set_bit(x, 0) == 0b1011 and clear_bit(x, 3) == 0b0010 and toggle_bit(x, 1) == 0b1000
    assert is_power_of_two(64) and not is_power_of_two(0) and not is_power_of_two(6)
    assert count_ones(0b1011) == 3 == (0b1011).bit_count()
    assert lowest_set_bit(0b10100) == 0b100

    assert single_number([4, 1, 2, 1, 2]) == 4
    assert missing_number([3, 0, 1]) == 2
    assert single_number_iii([1, 2, 1, 3, 2, 5]) == [3, 5]
    assert counting_bits(5) == [0, 1, 1, 2, 1, 2]
    assert reverse_bits_32(0b00000010100101000001111010011100) == 964176192
    assert hamming_distance(1, 4) == 2
    assert number_complement(5) == 2
    assert add(2, 3) == 5 and add(-2, 3) == 1 and add(-5, -7) == -12
    assert len(all_subsets(["a", "b", "c"])) == 8 and ["a", "c"] in all_subsets(["a", "b", "c"])
    g = gray_code(3)
    assert all(bin(g[i] ^ g[i + 1]).count("1") == 1 for i in range(len(g) - 1))
    print("all bit manipulation examples passed")
```

## 8. Pitfalls & edge cases

- **Operator precedence differs between languages.**
  - In **Python**, `&`, `|` and `^` bind *tighter* than `==`, so `x & 1 == 0` means `(x & 1) == 0`.
  - In **C, C++ and Java**, `==` binds tighter, so the same expression means `x & (1 == 0)`. That's a classic bug.
  - Arithmetic binds tighter than shifts in both: `1 << n - 1` means `1 << (n - 1)`.
  - **Use parentheses** every time, so you never have to remember.
- **Negative numbers in Python** have infinitely many leading 1s. `while n: n >>= 1` loops forever on `n < 0`. Mask with `& 0xFFFFFFFF` first when a problem assumes 32-bit integers.
- **`~x` in Python is `-x - 1`,** not "flip only the meaningful bits". To complement within k bits, XOR with `(1 << k) - 1`.
- **`x & (x - 1)` and `x & -x` with x = 0** both give 0. Handle 0 separately (for example, 0 is not a power of two).
- **Shift amounts.** `1 << 32` is fine in Python, but in C and Java shifting by ≥ the width is undefined or wraps.
- **Bit positions are 0-indexed from the right** (the least significant bit).
- **Bitmask size.** `range(1 << n)` grows exponentially. n = 20 is about a million (fine), n = 30 is about a billion (too slow).
- **Readability.** Name your masks (`READ = 1 << 2`) and comment the tricks.

## 9. Quick revision (cheat sheet)

- `&` both, `|` either, `^` different, `~x = -x - 1`, `<<` ×2, `>>` ÷2.
- **Get / set / clear / toggle bit i:** `(x>>i)&1`, `x|(1<<i)`, `x&~(1<<i)`, `x^(1<<i)`.
- `x & (x-1)` **clears the lowest set bit**. `x & -x` **isolates** it.
- **Power of two:** `x > 0 and x & (x-1) == 0`.
- **XOR:** `a^a = 0`, `a^0 = a` → find the single or missing number in O(1) space.
- **Counting bits DP:** `bits[i] = bits[i>>1] + (i&1)`.
- **Subsets:** `for mask in range(1 << n)`, and item i is included if `mask >> i & 1`.
- Python: unbounded ints. Mask with `0xFFFFFFFF` for 32-bit behaviour. Use `bin()`, `bit_length()`, `bit_count()`.
- Always **parenthesise** bit expressions.
