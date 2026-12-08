# 37 · Greedy Algorithms

> **Stage:** 07 Problem-Solving Paradigms · **Importance:** 🟠 High · **Prerequisites:** Sorting, Heaps
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **greedy algorithm** builds a solution step by step, always taking the choice that looks **best right now**, and **never reconsidering** it. No backtracking, no table of subproblems: just one pass of locally optimal decisions.

```
Greedy:        at each step, take the best-looking option → done
Backtracking:  try every option, undo the bad ones          (exponential)
DP:            solve every subproblem, combine the best      (polynomial, more work)
```

Greedy is **fast and simple**, but it only works when the problem has two properties:
1. **Greedy-choice property:** some optimal solution starts with the greedy choice.
2. **Optimal substructure:** after making that choice, what's left is a smaller instance of the same problem.

The hard part is never the code. It's **being sure greedy is correct**. Many problems look greedy and aren't (coin change with coins {1, 3, 4} for amount 6: greedy takes 4 + 1 + 1 = 3 coins, but 3 + 3 = 2 coins).

## 2. Real-life example (daily things)

**Giving change at a shop (Indian coins).** For ₹289, you hand over ₹200, then ₹50, ₹20, ₹10, ₹5, ₹2, ₹2: always the biggest note that still fits. With the Indian (or US) currency system this gives the fewest notes and coins. But it's not true for *every* coin system. With coins {1, 3, 4}, greedy fails for 6. Greedy depends on the structure of the problem.

**Fitting the most meetings into one conference room.** You have a list of meeting requests with start and end times. The winning strategy: always pick the meeting that **ends earliest**, then the next one that starts after it ends, and so on. Picking the shortest meeting or the earliest start doesn't always work, but "ends earliest" always leaves the most time for the rest. That's activity selection (Non-overlapping Intervals, 435).

**Filling your plate at a buffet when you can take fractions.** If you can take *part* of any dish, pick the tastiest-per-gram first until your plate is full. That's fractional knapsack: greedy by value/weight is optimal. But if each dish must be taken whole (0/1 knapsack), greedy fails, and you need DP (topic 39).

**Petrol stops on a highway trip.** Your tank lasts 300 km. Drive as far as you can, and fill up at the last pump before you'd run out. This "go as far as possible" rule minimises the number of stops (the same idea as Jump Game II, 45).

**Two-seater rescue boats: heaviest + lightest share.** Pairing people into two-seater boats with a weight limit: put the heaviest person with the lightest one if they fit, otherwise the heaviest goes alone (881 Boats to Save People).

## 3. How it works (internals)

**Typical shape:** sort (or use a heap) so the "best" candidate comes first, then make one pass.

```
sort items by the right key
for item in items:
    if item fits with what's chosen so far:
        take it
```

**Choosing the right key is everything.** For "maximum number of non-overlapping intervals":

| Greedy key | Counterexample | Correct? |
|---|---|---|
| Earliest **start** | `[1,10], [2,3], [4,5]` → picks [1,10] only | ❌ |
| **Shortest** length | `[1,5], [4,7], [6,10]` → picks [4,7] only | ❌ |
| Earliest **end** | – | ✅ |

**How to prove greedy is correct: the exchange argument.** Take any optimal solution O. If O doesn't make the greedy choice g, swap one of O's choices for g and show the result is still valid and no worse. Repeat, and O becomes the greedy solution without getting worse. So greedy is optimal.

Example (earliest end): let g be the interval that ends first overall. Let x be the first interval in O. Since g ends no later than x, replacing x with g can't overlap anything else in O. Same count, still valid.

**How to disprove greedy: find a small counterexample.** Try 2–4 items with awkward numbers. If greedy loses on any of them, it's DP (or something else).

**Common greedy strategies:**
- **Sort by end time** (interval scheduling).
- **Sort by ratio** (fractional knapsack).
- **Two pointers on sorted data** (pair biggest with smallest).
- **Track the farthest reach** (jump game).
- **Heap of the best current option** (task scheduling, "always pick the most frequent / cheapest").
- **Running balance that resets** (gas station, Kadane's algorithm).
- **Two passes, left-to-right then right-to-left** (candy distribution).

## 4. Operations & Complexity

| Problem | Greedy rule | Time |
|---|---|---|
| Interval scheduling (max non-overlapping) | Sort by end, take if start ≥ last end | O(n log n) |
| Minimum arrows / meeting rooms | Sort by end / heap of end times | O(n log n) |
| Jump Game I / II | Track the farthest reachable index | O(n) |
| Gas Station | Reset the start when the tank goes negative | O(n) |
| Fractional knapsack | Sort by value/weight | O(n log n) |
| Assign cookies / boats | Sort both, two pointers | O(n log n) |
| Task scheduler | Count the most frequent task | O(n) |
| Huffman coding | Heap: merge the two smallest | O(n log n) |
| Candy | Two passes | O(n) |

Greedy is almost always **O(n)** or **O(n log n)** (the sort dominates). That's the main attraction compared with DP.

## 5. When to use / When not to

✅ **Use greedy when:**
- A **local rule** obviously (or provably) never hurts: earliest finish, farthest reach, biggest fits.
- The problem involves **intervals**, **scheduling**, **assigning** resources, or **reaching** a goal.
- You can sketch an **exchange argument** in a minute.
- Constraints are large (n up to 10⁵–10⁶) and the problem asks for one optimum. That suggests O(n log n).
- Classic greedy-solvable problems: MST (Kruskal/Prim, topic 34), Dijkstra (topic 31), Huffman coding.

❌ **Don't use greedy when:**
- A small counterexample breaks it. **Always try one.**
- Choices interact in complex ways: 0/1 knapsack, coin change with arbitrary coins, longest increasing subsequence. Use DP.
- You need **all** solutions: backtracking.
- "Take whole items only" with weights and values: almost always DP.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Interval scheduling** | Sort by end, count non-overlapping | 435, 452 |
| **Merge / insert intervals** | Sort by start, extend the current one | 56, 57 |
| **Farthest reach** | Track the max index you can reach | 55, 45 |
| **Reset on failure** | Running sum, restart when it goes negative | 134 Gas Station, 53 Kadane |
| **Two pointers on sorted** | Match smallest with smallest / biggest with smallest | 455, 881 |
| **Two passes** | Satisfy left neighbours, then right neighbours | 135 Candy |
| **Frequency / heap** | Process the most frequent / largest first | 621, 767, 1405 |
| **Partition by last occurrence** | Extend the current part to the last index of each char | 763 |
| **Sort with a custom comparator** | Order by how pairs compare | 179 Largest Number, 406 |
| **Stack-based greedy** | Remove bigger digits while you can | 402 Remove K Digits |
| **Exchange argument on pairs** | Sort by a difference | 1029 Two City Scheduling |

## 7. Code template (Python)

```python
import heapq
from collections import Counter
from functools import cmp_to_key


# ---------- 1. Interval scheduling: min removals for no overlap (LC 435) ----------
def erase_overlap_intervals(intervals):
    intervals = sorted(intervals, key=lambda iv: iv[1])   # earliest END first
    kept, last_end = 0, float("-inf")
    for start, end in intervals:
        if start >= last_end:               # fits after the last chosen one
            kept += 1
            last_end = end
    return len(intervals) - kept


# ---------- 2. Jump Game I and II (LC 55, 45): farthest reach ----------
def can_jump(nums):
    reach = 0
    for i, step in enumerate(nums):
        if i > reach:
            return False                    # stuck before i
        reach = max(reach, i + step)
    return True


def jump(nums):
    jumps, cur_end, farthest = 0, 0, 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == cur_end:                    # must jump now; jump as far as possible
            jumps += 1
            cur_end = farthest
    return jumps


# ---------- 3. Gas Station (LC 134): reset on failure ----------
def can_complete_circuit(gas, cost):
    if sum(gas) < sum(cost):
        return -1
    start, tank = 0, 0
    for i in range(len(gas)):
        tank += gas[i] - cost[i]
        if tank < 0:                        # can't reach i+1 from start → nor from anything in between
            start, tank = i + 1, 0
    return start


# ---------- 4. Two pointers: Boats to Save People (LC 881) ----------
def num_rescue_boats(people, limit):
    people = sorted(people)
    lo, hi, boats = 0, len(people) - 1, 0
    while lo <= hi:
        if people[lo] + people[hi] <= limit:
            lo += 1                         # lightest rides with the heaviest
        hi -= 1                             # heaviest always leaves
        boats += 1
    return boats


# ---------- 5. Two passes: Candy (LC 135) ----------
def candy(ratings):
    n = len(ratings)
    give = [1] * n
    for i in range(1, n):                   # left neighbour rule
        if ratings[i] > ratings[i - 1]:
            give[i] = give[i - 1] + 1
    for i in range(n - 2, -1, -1):          # right neighbour rule
        if ratings[i] > ratings[i + 1]:
            give[i] = max(give[i], give[i + 1] + 1)
    return sum(give)


# ---------- 6. Partition Labels (LC 763) ----------
def partition_labels(s):
    last = {ch: i for i, ch in enumerate(s)}
    sizes, start, end = [], 0, 0
    for i, ch in enumerate(s):
        end = max(end, last[ch])            # this part must reach ch's last occurrence
        if i == end:
            sizes.append(end - start + 1)
            start = i + 1
    return sizes


# ---------- 7. Task Scheduler (LC 621): count the most frequent ----------
def least_interval(tasks, n):
    freq = Counter(tasks).values()
    max_f = max(freq)
    n_max = sum(1 for f in freq if f == max_f)
    return max(len(tasks), (max_f - 1) * (n + 1) + n_max)


# ---------- 8. Heap greedy: Reorganize String (LC 767) ----------
def reorganize_string(s):
    heap = [(-c, ch) for ch, c in Counter(s).items()]
    heapq.heapify(heap)
    out, prev = [], None                    # prev = (count, ch) waiting one turn
    while heap:
        c, ch = heapq.heappop(heap)         # most frequent char that isn't the last one used
        out.append(ch)
        if prev:
            heapq.heappush(heap, prev)
        prev = (c + 1, ch) if c + 1 < 0 else None
    return "".join(out) if len(out) == len(s) else ""


# ---------- 9. Custom comparator: Largest Number (LC 179) ----------
def largest_number(nums):
    strs = [str(x) for x in nums]
    strs.sort(key=cmp_to_key(lambda a, b: -1 if a + b > b + a else (1 if a + b < b + a else 0)))
    result = "".join(strs)
    return "0" if result[0] == "0" else result


# ---------- 10. Fractional knapsack ----------
def fractional_knapsack(items, capacity):
    """items: (value, weight). You may take any fraction of an item."""
    total = 0.0
    for value, weight in sorted(items, key=lambda it: it[0] / it[1], reverse=True):
        take = min(weight, capacity)
        total += value * take / weight
        capacity -= take
        if capacity == 0:
            break
    return total


if __name__ == "__main__":
    assert erase_overlap_intervals([[1, 2], [2, 3], [3, 4], [1, 3]]) == 1
    assert erase_overlap_intervals([[1, 2], [1, 2], [1, 2]]) == 2
    assert can_jump([2, 3, 1, 1, 4]) and not can_jump([3, 2, 1, 0, 4])
    assert jump([2, 3, 1, 1, 4]) == 2 and jump([0]) == 0
    assert can_complete_circuit([1, 2, 3, 4, 5], [3, 4, 5, 1, 2]) == 3
    assert can_complete_circuit([2, 3, 4], [3, 4, 3]) == -1
    assert num_rescue_boats([3, 2, 2, 1], 3) == 3 and num_rescue_boats([3, 5, 3, 4], 5) == 4
    assert candy([1, 0, 2]) == 5 and candy([1, 2, 2]) == 4
    assert partition_labels("ababcbacadefegdehijhklij") == [9, 7, 8]
    assert least_interval(["A", "A", "A", "B", "B", "B"], 2) == 8
    assert least_interval(["A", "C", "A", "B", "D", "B"], 1) == 6
    r = reorganize_string("aab")
    assert r == "aba"
    assert reorganize_string("aaab") == ""
    assert largest_number([3, 30, 34, 5, 9]) == "9534330" and largest_number([0, 0]) == "0"
    assert fractional_knapsack([(60, 10), (100, 20), (120, 30)], 50) == 240.0
    print("all greedy examples passed")
```

## 8. Pitfalls & edge cases

- **Assuming greedy works without checking.** The #1 mistake. Before coding, spend a minute trying to break your rule with 2–4 small items.
- **Sorting by the wrong key.** Interval scheduling needs **end** time. Merging intervals needs **start** time. Mixing them up gives wrong answers on some inputs only, which is hard to spot.
- **Touching intervals.** Is `[1, 2]` and `[2, 3]` an overlap? In 435 no (`start >= last_end`), but in 452 (arrows) touching balloons share a point (`start > last_end` to need a new arrow). Read the problem.
- **Coin change.** Greedy works for "canonical" systems like ₹/$, not in general. LeetCode 322 needs DP.
- **0/1 vs fractional knapsack.** Greedy by ratio is only correct when you can take fractions.
- **Jump Game II off-by-one.** Loop to `n - 2`: you don't need to jump from the last index.
- **Comparator sorts** (179): compare `a + b` vs `b + a`, not the numbers. Handle the all-zeros case (`"00"` → `"0"`).
- **Gas Station.** Check `sum(gas) >= sum(cost)` first. Then the single-pass reset trick finds the unique start.
- **Overflow / floats** in ratio sorts. Compare `v1 * w2` vs `v2 * w1` with integers when exactness matters.

## 9. Quick revision (cheat sheet)

```
Greedy = best local choice, never undo. Usually sort/heap + one pass. O(n log n).
Correct only with: greedy-choice property + optimal substructure.
Prove: exchange argument (swap optimal's choice for greedy's, no worse).
Disprove: tiny counterexample → use DP.

Intervals, max kept     → sort by END, take if start ≥ last_end
Merge intervals         → sort by START
Jump game               → track farthest reach (II: jump when i == cur_end)
Gas station / Kadane    → running sum, reset when negative
Pairs under a limit     → sort + two pointers (heaviest with lightest)
Neighbour constraints   → two passes (left→right, right→left)
Most frequent first     → heap / counting formula
Fractional knapsack ✅ greedy · 0/1 knapsack ❌ (DP) · coin change ❌ in general (DP)
```
