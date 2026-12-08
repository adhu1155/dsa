# DSA Roadmap — Topics in Learning Order

Topics are listed in the order you should study them. Each stage builds on the ones before it.

**Importance legend**

| Rating | Meaning |
|---|---|
| 🔴 Critical | Used constantly in real work and interviews. Must master. |
| 🟠 High | Comes up often. Know it well. |
| 🟡 Medium | Know the concept and when to use it. |
| 🟢 Low / Niche | Good to know. Specialised or advanced. |

---

## Stage 1 — Foundations

| # | Topic | Importance | Why it matters |
|---|---|---|---|
| 1 | Time & Space Complexity (Big-O) | 🔴 Critical | Lets you compare solutions and reason about performance. Every other topic depends on it. |
| 2 | Amortized Analysis | 🟡 Medium | Explains why dynamic array appends and hash map inserts are O(1) "on average". |
| 3 | Arrays / Dynamic Arrays | 🔴 Critical | The default container. Cache-friendly with O(1) indexing. Most problems start here. |
| 4 | Strings | 🔴 Critical | Parsing, validation and text processing are everywhere in real code. |
| 5 | Hash Maps / Hash Sets | 🔴 Critical | O(1) lookup. Used for counting, deduplication, caching and turning O(n²) into O(n). |

## Stage 2 — Linear Data Structures

| # | Topic | Importance | Why it matters |
|---|---|---|---|
| 6 | Linked Lists | 🟠 High | Teaches pointer manipulation. Used in LRU caches and in queue implementations. |
| 7 | Stacks | 🟠 High | Undo/redo, expression parsing, bracket matching, call stack, iterative DFS. |
| 8 | Queues / Deques | 🟠 High | BFS, task scheduling, buffering, sliding-window maximum. |

## Stage 3 — Core Techniques

| # | Topic | Importance | Why it matters |
|---|---|---|---|
| 9 | Two Pointers | 🔴 Critical | Solves many array/string problems in O(n) with O(1) extra space. |
| 10 | Sliding Window | 🔴 Critical | Subarray and substring problems, rate limiters, streaming metrics. |
| 11 | Prefix Sums | 🟠 High | O(1) range-sum queries after O(n) preprocessing. |
| 12 | Recursion | 🔴 Critical | Needed for trees, backtracking, divide & conquer and DP. |
| 13 | Bit Manipulation | 🟡 Medium | Flags, masks, XOR tricks, low-level and performance-sensitive code. |

## Stage 4 — Sorting & Searching

| # | Topic | Importance | Why it matters |
|---|---|---|---|
| 14 | Basic Sorts (Bubble, Selection, Insertion) | 🟢 Low | Educational only. Insertion sort is still useful for small or nearly-sorted data. |
| 15 | Merge Sort | 🟠 High | Stable O(n log n). Introduces divide & conquer. Basis of external sorting. |
| 16 | Quick Sort | 🟠 High | Fast in practice, sorts in place. The partitioning idea is reused in Quickselect. |
| 17 | Counting / Radix Sort | 🟡 Medium | Linear-time sorting when the key range is bounded. |
| 18 | Binary Search | 🔴 Critical | O(log n) search. Also works over an "answer space" to solve optimization problems. |
| 19 | Divide & Conquer | 🟠 High | General strategy behind merge sort, quicksort and many efficient algorithms. |

## Stage 5 — Trees & Heaps

| # | Topic | Importance | Why it matters |
|---|---|---|---|
| 20 | Binary Trees & Traversals (Pre/In/Post/Level order) | 🔴 Critical | Hierarchical data such as the DOM, file systems, ASTs and org charts. |
| 21 | Binary Search Trees (BST) | 🟠 High | Ordered data with O(log n) operations. Basis of TreeMap/TreeSet. |
| 22 | Balanced Trees (AVL, Red-Black) | 🟡 Medium | Know the concept: they guarantee O(log n). Used inside language libraries. |
| 23 | Heaps / Priority Queues | 🔴 Critical | Top-K, scheduling, merging sorted streams, Dijkstra. |
| 24 | Tries | 🟡 Medium | Prefix search, autocomplete, spell checkers, IP routing. |

## Stage 6 — Graphs

| # | Topic | Importance | Why it matters |
|---|---|---|---|
| 25 | Graph Representation (Adjacency List / Matrix) | 🔴 Critical | Networks, dependencies, maps and social graphs are all graphs. |
| 26 | Breadth-First Search (BFS) | 🔴 Critical | Shortest path in unweighted graphs, level-order processing. |
| 27 | Depth-First Search (DFS) | 🔴 Critical | Connectivity, cycle detection, path finding. Basis of many graph algorithms. |
| 28 | Topological Sort | 🟠 High | Build systems, task scheduling, dependency resolution (package managers). |
| 29 | Cycle Detection & Connected Components | 🟠 High | Deadlock detection, clustering, validating DAGs. |
| 30 | Union-Find (Disjoint Set) | 🟡 Medium | Fast connectivity checks. Used in Kruskal's MST algorithm. |
| 31 | Dijkstra's Algorithm | 🟠 High | Shortest path with non-negative weights: maps, network routing. |
| 32 | Bellman-Ford | 🟢 Low | Shortest path with negative weights. Detects negative cycles. |
| 33 | Floyd-Warshall | 🟢 Low | All-pairs shortest path for small graphs. |
| 34 | Minimum Spanning Tree (Kruskal, Prim) | 🟡 Medium | Network design and clustering. |
| 35 | Bipartite Check | 🟢 Low | Matching and two-coloring problems. |

## Stage 7 — Problem-Solving Paradigms

| # | Topic | Importance | Why it matters |
|---|---|---|---|
| 36 | Backtracking | 🟠 High | Permutations, subsets, constraint solving (Sudoku, N-Queens). |
| 37 | Greedy Algorithms | 🟠 High | Interval scheduling, Huffman coding. Need to know when greedy is actually correct. |
| 38 | Dynamic Programming — Basics (Memoization, Tabulation) | 🔴 Critical | Turns exponential solutions into polynomial ones. Common in interviews. |
| 39 | DP — Classic Problems (Knapsack, LCS, Edit Distance, Coin Change, LIS) | 🟠 High | The recurring patterns behind most DP problems. Edit distance is used in diff tools. |

## Stage 8 — Advanced & Specialised

| # | Topic | Importance | Why it matters |
|---|---|---|---|
| 40 | Math Basics (GCD, Modular Arithmetic, Sieve of Eratosthenes) | 🟡 Medium | Hashing, cryptography basics, number problems. |
| 41 | String Matching (KMP, Rabin-Karp, Rolling Hash) | 🟡 Medium | Text search, plagiarism detection, deduplication. |
| 42 | Segment Tree / Fenwick Tree | 🟢 Low | Range queries with updates. Mostly competitive programming. |
| 43 | B-Trees / B+ Trees | 🟡 Medium | How database indexes and file systems work. Useful for system design. |
| 44 | Bloom Filters | 🟡 Medium | Space-efficient membership checks used in caches, databases and CDNs. |
| 45 | Skip Lists / LSM Trees | 🟢 Low | Used inside Redis, Cassandra and RocksDB. Comes up in system design. |
| 46 | Consistent Hashing | 🟡 Medium | Distributed caches and load balancing. Common in system design interviews. |

---

## Quick Summary — If Time Is Limited

Focus on the 🔴 Critical topics first:

> Big-O → Arrays → Strings → Hash Maps → Two Pointers → Sliding Window → Recursion → Binary Search → Binary Trees → Heaps → Graphs + BFS/DFS → Dynamic Programming

## Recommended Resources

- **Problem lists:** NeetCode 150, Blind 75 (grouped by pattern)
- **Books:** *Grokking Algorithms* (beginner), *Introduction to Algorithms* — CLRS (deep reference)
- **Visualizers:** VisuAlgo (visualgo.net)
