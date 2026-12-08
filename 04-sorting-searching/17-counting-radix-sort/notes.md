# 17 · Counting / Radix Sort

> **Stage:** 04 Sorting & Searching · **Importance:** 🟡 Medium · **Prerequisites:** Arrays, Hash Maps
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

Every sort so far **compares** pairs of elements, and comparison sorts can never beat **Ω(n log n)** in the worst case.
**Non-comparison sorts** break that barrier by using the **structure of the keys** (small integers, digits, characters) instead of comparing them.

| Algorithm | Idea | Time | When it shines |
|---|---|---|---|
| **Counting sort** | Count how many times each value occurs, then write them out in order | **O(n + k)** (k = value range) | Small integer ranges: ages, grades, letters |
| **Radix sort** | Sort digit by digit using a stable counting sort for each digit | **O(d · (n + b))** (d digits, base b) | Fixed-length integers, strings, IDs, dates |
| **Bucket sort** | Spread the values into buckets by range, sort each bucket, concatenate | **O(n)** average for uniform data | Uniformly distributed floats in [0, 1) |

There's a related idea, **bucketing by count** (an array indexed by frequency), that solves "top k frequent" style problems in O(n).

## 2. Real-life example (daily things)

### 📮 Pigeonholes in a post office (counting sort)

Letters must go out sorted by house number from 1 to 100. Instead of comparing letters with each other, the postman has **100 pigeonholes**, one per house. Each letter drops straight into its hole. Then the postman walks along the holes from 1 to 100 and collects them in order.
- There's **no comparison** between letters at all.
- The work is "drop every letter" (n) plus "walk past every hole" (k). That's **O(n + k)**.
- With house numbers up to 1,000,000 and only 50 letters, walking a million holes would be silly. Counting sort needs a **small range**.

### 📝 Sorting exam papers by marks (counting sort)

The marks go from 0 to 100. Make **101 piles**, put each paper on the pile for its mark, then stack the piles from 0 to 100. Done in two passes.

### 📅 Sorting old letters by date (radix sort)

You have a box of letters dated DD/MM/YYYY.
1. First sort them into piles **by day** (1–31) and stack the piles in order.
2. Then re-sort that stack **by month** (1–12), keeping the existing order within each pile.
3. Finally re-sort **by year**.

Because each pass is **stable** (it keeps the order from the previous pass), the letters end up fully sorted by date. That's **LSD radix sort**: start from the least significant part and finish with the most significant.

### 🪙 Sorting coins (bucket sort)

Throw coins into jars by denomination: 1, 2, 5, 10. Each jar holds similar coins, so "sorting within a jar" is trivial. Then pour the jars out in order.

## 3. How it works (internals)

### Counting sort (simple version for plain integers)

```
nums = [4, 2, 2, 8, 3, 3, 1],  values in 0..8

count:  index 0 1 2 3 4 5 6 7 8
        value 0 1 2 2 1 0 0 0 1

output: 1, 2, 2, 3, 3, 4, 8
```

### Stable counting sort (for sorting records by a key)

To sort **objects** by an integer key while keeping the **stable** order (which radix sort requires):
1. Count each key.
2. Turn the counts into **starting positions** with a prefix sum (topic 11).
3. Walk the input **in order** and place each item at `pos[key]`, then increment `pos[key]`.

```
keys:   [2, 0, 2, 1]        count = [1, 1, 2]
start positions (prefix): [0, 1, 2]
place items in input order → keys 0 at 0, 1 at 1, 2s at 2 and 3 (in their original order)
```

### Radix sort (LSD)

Sort by the **ones digit**, then the **tens**, then the **hundreds**…, each time with a stable counting sort over 10 buckets.

```
[170, 45, 75, 90, 802, 24, 2, 66]
by 1s:   [170, 90, 802, 2, 24, 45, 75, 66]
by 10s:  [802, 2, 24, 45, 66, 170, 75, 90]
by 100s: [2, 24, 45, 66, 75, 90, 170, 802]  ✅
```

**Why stability matters:** in the 100s pass, the numbers 2, 24, 45, 66, 75 and 90 all have hundreds digit 0, so they tie. A stable pass keeps them in the order the 10s pass left them in, and that order is already sorted by their last two digits. So they come out correctly sorted. An unstable pass could shuffle tied numbers and undo the work of the earlier passes.

**Negative numbers:** sort the negatives and positives separately (reverse the negatives), or add an offset to make every value non-negative.

### Bucket sort

For n floats uniformly spread over [0, 1): create n buckets, put `x` in bucket `int(x * n)`, sort each bucket (each is tiny on average) with insertion sort, then concatenate. That's O(n) on average, but O(n²) if everything lands in one bucket.

### Why these beat O(n log n)

The Ω(n log n) lower bound applies to algorithms that only learn about the data through **comparisons**. Counting sort uses a value directly **as an array index**. That's extra information, which is how it escapes the bound. The price: it only works for keys that can be turned into **small integers**.

## 4. Operations & Complexity

| Algorithm | Time | Extra space | Stable | Requirement |
|---|---|---|---|---|
| Counting sort | O(n + k) | O(k) (+ O(n) output for the stable version) | ✅ (stable version) | Integer keys in a range of size k |
| Radix sort (LSD) | O(d · (n + b)) | O(n + b) | ✅ | Keys with d digits in base b |
| Bucket sort | O(n) average, O(n²) worst | O(n) | ✅ if the buckets use a stable sort | Roughly uniform distribution |
| Bucket by frequency | O(n) | O(n) | — | Counts are bounded by n |
| *Comparison sorts* | *Ω(n log n)* | — | — | *Any comparable keys* |

**Rule of thumb:** counting sort pays off when **k = O(n)**. If k is much bigger than n (say values up to 10⁹ with n = 1000), the count array is wasteful. Use radix sort or an ordinary sort instead.

## 5. When to use / When not to

**Use counting / radix / bucket sort when:**
- The keys are **small integers** in a known range: ages (0–150), grades (0–100), letters (26), bytes (0–255), months, ratings.
- You need **frequency information** anyway (top-k frequent, "how many are smaller than me").
- You're sorting **lots of fixed-length integers or strings** (phone numbers, IDs, IP addresses) → radix sort.
- A problem requires **linear time** and the values are bounded (e.g. "Maximum Gap must be O(n)").

**Don't use them when:**
- The keys are **arbitrary** (floats with any distribution, long strings, complex objects) → comparison sort.
- The **value range is huge** compared with n → the counting array wastes memory and time.
- You're writing ordinary Python. `sorted()` is highly optimised C. Hand-written counting sort only wins for very large n with tiny ranges, and mostly matters in interviews.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Count array over a small range** | `count[x] += 1`, then rebuild | Height Checker, Sort Colors, Array Partition |
| **Count + prefix sum = rank** | `prefix[x]` = how many values are < x | How Many Numbers Are Smaller Than the Current Number |
| **Custom order via counts** | Count, then emit in the required order | Relative Sort Array, Sort Vowels in a String |
| **Bucket by frequency** | `buckets[freq]` lists items with that frequency | Sort Characters By Frequency, Top K Frequent (topic 05) |
| **Bucket by count, capped at n** | Values above n go in bucket n | H-Index |
| **Pigeonhole buckets** | n − 1 gaps for n numbers → the max gap lies *between* buckets | Maximum Gap |
| **Radix sort** | Stable counting sort per digit | Maximum Gap (radix version), sorting big integer lists |
| **Bucket of width t** | Numbers within t of each other fall in the same or adjacent buckets | Contains Duplicate III |

## 7. Code template (Python)

```python
from collections import Counter


# ---------- Counting sort for integers in [lo, hi] ----------
def counting_sort(nums):
    if not nums:
        return []
    lo, hi = min(nums), max(nums)            # an offset supports negatives
    count = [0] * (hi - lo + 1)
    for x in nums:
        count[x - lo] += 1
    out = []
    for i, c in enumerate(count):
        out.extend([i + lo] * c)
    return out


# ---------- Stable counting sort of records by an integer key ----------
def counting_sort_by_key(items, key, k):
    """key(item) must be in 0..k-1. Stable."""
    count = [0] * k
    for it in items:
        count[key(it)] += 1
    pos, total = [0] * k, 0
    for v in range(k):                       # prefix sums → starting positions
        pos[v], total = total, total + count[v]
    out = [None] * len(items)
    for it in items:                         # input order → stable
        out[pos[key(it)]] = it
        pos[key(it)] += 1
    return out


# ---------- LSD radix sort for non-negative integers ----------
def radix_sort(nums, base=10):
    if not nums:
        return []
    out, exp = list(nums), 1
    while max(nums) // exp > 0:
        out = counting_sort_by_key(out, lambda x: (x // exp) % base, base)
        exp *= base
    return out


def radix_sort_signed(nums):
    neg = [-x for x in nums if x < 0]
    pos = [x for x in nums if x >= 0]
    return [-x for x in reversed(radix_sort(neg))] + radix_sort(pos)


# ---------- Bucket sort for floats in [0, 1) ----------
def bucket_sort(values):
    n = len(values)
    buckets = [[] for _ in range(n)]
    for v in values:
        buckets[int(v * n)].append(v)
    out = []
    for b in buckets:
        out.extend(sorted(b))                # each bucket is tiny on average
    return out


# ---------- Count + prefix = how many are smaller ----------
def smaller_numbers_than_current(nums):      # values in 0..100
    count = [0] * 102
    for x in nums:
        count[x + 1] += 1
    for i in range(1, 102):
        count[i] += count[i - 1]             # count[x] = how many values are < x
    return [count[x] for x in nums]


# ---------- Bucket by frequency ----------
def frequency_sort(s):
    freq = Counter(s)
    buckets = [[] for _ in range(len(s) + 1)]
    for ch, f in freq.items():
        buckets[f].append(ch)
    out = []
    for f in range(len(s), 0, -1):
        for ch in buckets[f]:
            out.append(ch * f)
    return "".join(out)


# ---------- Pigeonhole: maximum gap in O(n) ----------
def maximum_gap(nums):
    n = len(nums)
    if n < 2:
        return 0
    lo, hi = min(nums), max(nums)
    if lo == hi:
        return 0
    size = max(1, (hi - lo) // (n - 1))      # bucket width
    count = (hi - lo) // size + 1
    mins, maxs = [None] * count, [None] * count
    for x in nums:
        b = (x - lo) // size
        mins[b] = x if mins[b] is None else min(mins[b], x)
        maxs[b] = x if maxs[b] is None else max(maxs[b], x)
    best, prev_max = 0, lo
    for b in range(count):
        if mins[b] is not None:
            best = max(best, mins[b] - prev_max)   # the gap between buckets
            prev_max = maxs[b]
    return best


if __name__ == "__main__":
    import random
    for _ in range(200):
        data = [random.randint(-50, 50) for _ in range(random.randint(0, 40))]
        assert counting_sort(data) == sorted(data) == radix_sort_signed(data)
        pos = [abs(x) * 37 for x in data]
        assert radix_sort(pos) == sorted(pos)

    recs = [("b", 2), ("a", 0), ("c", 2), ("d", 1)]
    assert counting_sort_by_key(recs, lambda r: r[1], 3) == [("a", 0), ("d", 1), ("b", 2), ("c", 2)]
    assert radix_sort([170, 45, 75, 90, 802, 24, 2, 66]) == [2, 24, 45, 66, 75, 90, 170, 802]

    floats = [random.random() for _ in range(500)]
    assert bucket_sort(floats) == sorted(floats)

    assert smaller_numbers_than_current([8, 1, 2, 2, 3]) == [4, 0, 1, 1, 3]
    assert frequency_sort("tree") in ("eetr", "eert")
    assert maximum_gap([3, 6, 9, 1]) == 3 and maximum_gap([10]) == 0
    for _ in range(200):
        data = [random.randint(0, 1000) for _ in range(random.randint(2, 30))]
        s = sorted(data)
        assert maximum_gap(data) == max(b - a for a, b in zip(s, s[1:]))
    print("all counting/radix sort examples passed")
```

## 8. Pitfalls & edge cases

- **A huge value range.** `counting_sort([1, 10**9])` allocates a billion slots. Check that k is reasonable (around n or less).
- **Negative numbers.** Use an offset (`x - min`) for counting sort. For radix sort, handle the negatives separately.
- **Radix passes must be stable.** An unstable per-digit sort gives wrong results.
- **Radix digit loop.** Loop while `max // exp > 0`. Don't forget that 0 is a valid value.
- **Bucket sort on skewed data** degrades to the cost of whatever sorts the one big bucket.
- **Floats can't be counting-sorted directly.** Use bucket sort or `sorted()`.
- **Frequency buckets** need size `n + 1` (a frequency can be n).
- **The prefix-sum direction** in "smaller than" problems: shift by one (`count[x + 1]`) so that `count[x]` means strictly less than x.
- **Edge cases:** empty input, a single element, all equal (range 0), the min and max of the allowed range.

## 9. Quick revision (cheat sheet)

- Comparison sorts can't beat **Ω(n log n)**. Using keys as **indices** can.
- **Counting sort:** count, then emit → **O(n + k)**. Use the prefix-sum placement for **stability**.
- **Radix sort (LSD):** stable counting sort on each digit, least significant first → **O(d·(n + b))**.
- **Bucket sort:** uniform floats → O(n) average.
- Only worth it when **k is small** (k ≈ n or less) or keys have **few digits**.
- Common uses: frequency buckets (top k), "how many are smaller" via prefix counts, pigeonhole for max gap, H-Index.
- Negatives → offset or separate. Huge range → don't.
