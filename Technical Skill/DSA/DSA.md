<!-- last_audit: 2026-12-22 | ttl: 365 -->

# Data Structures & Algorithms (DSA) Patterns

## Pattern Recognition Quick-Reference

| Pattern                        | Problem Clue / Trigger                                                             | Core Mental Model                                                            | Time / Space             | 2 Canonical Examples                                      |
| ------------------------------ | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------ | --------------------------------------------------------- |
| **Hash Map / Frequency**       | "Find pair / duplicate / count / group / O(1) lookup"                              | Trade extra memory for instant lookup instead of nested loops                | `O(n)` / `O(n)`          | Two Sum, Group Anagrams                                   |
| **Prefix Sum**                 | "Subarray sum = K" or many range-sum queries (with negatives)                      | Store running total so any range sum is `prefix[r] - prefix[l-1]`            | `O(n)` / `O(n)`          | Subarray Sum Equals K, Range Sum Query                    |
| **Two Pointers**               | Sorted array/string, "pair/triplet", palindrome, in-place dedup                    | Move `left` and `right` inward based on comparison to cut `O(n^2)` to `O(n)` | `O(n)` / `O(1)`          | 3Sum, Container With Most Water                           |
| **Fast & Slow Pointers**       | Linked list cycle, middle node, duplicate in `1..n` array                          | Move one pointer 2x speed; they meet iff a cycle exists                      | `O(n)` / `O(1)`          | Linked List Cycle II, Middle of Linked List               |
| **Sliding Window**             | "Longest / shortest / count contiguous subarray or substring" (positive/monotonic) | Expand `right` to grow, shrink `left` while constraint breaks                | `O(n)` / `O(1..k)`       | Longest Substring Without Repeating, Min Window Substring |
| **Intervals / Sweep Line**     | Overlapping meetings, ranges, merging schedules                                    | Sort by start time; merge when `next.start <= prev.end`                      | `O(n log n)` / `O(n)`    | Merge Intervals, Meeting Rooms II                         |
| **Binary Search (on Answer)**  | Sorted input OR "minimize the max / maximize the min" monotonic condition          | Halve the search space each step whenever `isValid(mid)` is monotonic        | `O(log n)` / `O(1)`      | Search in Rotated Sorted Array, Koko Eating Bananas       |
| **Monotonic Stack / Queue**    | "Next greater / smaller element", span, sliding window max                         | Keep stack strictly increasing/decreasing; pop when order breaks             | `O(n)` / `O(n)`          | Daily Temperatures, Sliding Window Maximum                |
| **Heap / Top K / K-Way Merge** | "Top K", "Kth largest", median stream, merge K sorted lists                        | Keep a min-heap of size `K` so root is always the boundary element           | `O(n log k)` / `O(k)`    | Top K Frequent Elements, Merge K Sorted Lists             |
| **Backtracking**               | "All subsets / permutations / combinations / valid boards" (small `n`)             | Choose → Explore (recurse) → Undo (pop state)                                | `O(2^n)` or `O(n!)`      | Subsets, N-Queens                                         |
| **BFS / DFS / Topo Sort**      | Shortest unweighted path (BFS), connected components (DFS), dependencies (Topo)    | Queue for level-by-level shortest path; recursion/stack for full exploration | `O(V + E)` / `O(V)`      | Number of Islands, Course Schedule                        |
| **Union Find (DSU)**           | Dynamic connectivity, "merge groups", detect cycle in undirected graph             | Track parent pointers with path compression + union by rank                  | `O(α(n))` amortized      | Redundant Connection, Accounts Merge                      |
| **Dynamic Programming (DP)**   | "Count ways / min cost / max profit" with overlapping subproblems & choices        | Define state (`dp[i]`), transition from smaller states, set base case        | Varies (`O(n)`–`O(n·m)`) | House Robber, Coin Change                                 |

### Inline Practice / SDLC-Cycle Questions
1. 🧠 **Mental Model:** Given a new array problem, what 3 clues immediately distinguish **Sliding Window** from **Prefix Sum + Hash Map**?
2. ⚙️ **Implementation:** When writing **Binary Search on Answer**, how do you avoid infinite loops (`mid`, `l = mid + 1`, `r = mid`) and integer overflow?
3. ⚖️ **Tradeoffs:** When is a **Greedy** choice safe vs. requiring **Dynamic Programming**, and what quick counterexample proves greedy fails (e.g., Coin Change)?
4. 📊 **Complexity Check:** How do you verify your **Backtracking** or **DP** solution fits within typical constraints (`n ≤ 20` vs `n ≤ 10^5`) before coding?
5. 🚨 **Edge-Case Debugging:** Which 4 boundary inputs break most array/pointer solutions (empty input, single element, all duplicates, negative numbers)?

| Pattern | Problem Clue / Trigger | Core Mental Model | Time / Space | 2 Canonical Examples |
| ------- | ---------------------- | ----------------- | ------------ | -------------------- |
| **Hash Map / Frequency** | "Find pair / duplicate / count / group / O(1) lookup" | Trade extra memory for instant lookup instead of nested loops | `O(n)` / `O(n)` | Two Sum, Group Anagrams |
| **Prefix Sum** | "Subarray sum = K" or many range-sum queries (with negatives) | Store running total so any range sum is `prefix[r] - prefix[l-1]` | `O(n)` / `O(n)` | Subarray Sum Equals K, Range Sum Query |
| **Two Pointers** | Sorted array/string, "pair/triplet", palindrome, in-place dedup | Move `left` and `right` inward based on comparison to cut `O(n^2)` to `O(n)` | `O(n)` / `O(1)` | 3Sum, Container With Most Water |
| **Fast & Slow Pointers** | Linked list cycle, middle node, duplicate in `1..n` array | Move one pointer 2x speed; they meet iff a cycle exists | `O(n)` / `O(1)` | Linked List Cycle II, Middle of Linked List |
| **Sliding Window** | "Longest / shortest / count contiguous subarray or substring" (positive/monotonic) | Expand `right` to grow, shrink `left` while constraint breaks | `O(n)` / `O(1..k)` | Longest Substring Without Repeating, Min Window Substring |
| **Intervals / Sweep Line** | Overlapping meetings, ranges, merging schedules | Sort by start time; merge when `next.start <= prev.end` | `O(n log n)` / `O(n)` | Merge Intervals, Meeting Rooms II |
| **Binary Search (on Answer)** | Sorted input OR "minimize the max / maximize the min" monotonic condition | Halve the search space each step whenever `isValid(mid)` is monotonic | `O(log n)` / `O(1)` | Search in Rotated Sorted Array, Koko Eating Bananas |
| **Monotonic Stack / Queue** | "Next greater / smaller element", span, sliding window max | Keep stack strictly increasing/decreasing; pop when order breaks | `O(n)` / `O(n)` | Daily Temperatures, Sliding Window Maximum |
| **Heap / Top K / K-Way Merge** | "Top K", "Kth largest", median stream, merge K sorted lists | Keep a min-heap of size `K` so root is always the boundary element | `O(n log k)` / `O(k)` | Top K Frequent Elements, Merge K Sorted Lists |
| **Backtracking** | "All subsets / permutations / combinations / valid boards" (small `n`) | Choose → Explore (recurse) → Undo (pop state) | `O(2^n)` or `O(n!)` | Subsets, N-Queens |
| **BFS / DFS / Topo Sort** | Shortest unweighted path (BFS), connected components (DFS), dependencies (Topo) | Queue for level-by-level shortest path; recursion/stack for full exploration | `O(V + E)` / `O(V)` | Number of Islands, Course Schedule |
| **Union Find (DSU)** | Dynamic connectivity, "merge groups", detect cycle in undirected graph | Track parent pointers with path compression + union by rank | `O(α(n))` amortized | Redundant Connection, Accounts Merge |
| **Dynamic Programming (DP)** | "Count ways / min cost / max profit" with overlapping subproblems & choices | Define state (`dp[i]`), transition from smaller states, set base case | Varies (`O(n)`–`O(n·m)`) | House Robber, Coin Change |

### Inline Practice / SDLC-Cycle Questions
1. 🧠 **Mental Model:** Given a new array problem, what 3 clues immediately distinguish **Sliding Window** from **Prefix Sum + Hash Map**?
2. ⚙️ **Implementation:** When writing **Binary Search on Answer**, how do you avoid infinite loops (`mid`, `l = mid + 1`, `r = mid`) and integer overflow?
3. ⚖️ **Tradeoffs:** When is a **Greedy** choice safe vs. requiring **Dynamic Programming**, and what quick counterexample proves greedy fails (e.g., Coin Change)?
4. 📊 **Complexity Check:** How do you verify your **Backtracking** or **DP** solution fits within typical constraints (`n ≤ 20` vs `n ≤ 10^5`) before coding?
5. 🚨 **Edge-Case Debugging:** Which 4 boundary inputs break most array/pointer solutions (empty input, single element, all duplicates, negative numbers)?

---

Phase 1: Primitives & State (The Building Blocks)
Time & Space Complexity (Big-O) [Core Concept]

Array [Data Structure - Linear]

Strings [Data Structure - Linear]

Hash Table / Hash Map [Data Structure - Linear]

Math & Number Theory (GCD, Primes, Modulo) [Algorithm]

Bit Manipulation [Algorithm]

Prefix Sum [Pattern]

Linear Search [Algorithm]

Basic Sorting (Bubble, Selection, Insertion) [Algorithm]

Phase 2: Iterative Linear Patterns
Two Pointers [Pattern]

Fast & Slow Pointers [Pattern]

Sliding Window [Pattern]

Intervals [Pattern]

Sweep Line (Line Sweep) [Pattern]

Cyclic Sort [Algorithm / Pattern]

Phase 3: The Divide (Recursion & Search)
Recursion [Pattern]

Binary Search [Algorithm]

Modified Binary Search [Algorithm]

Divide & Conquer [Pattern]

Merge Sort / Quick Sort [Algorithm]

Phase 4: State Tracking (Linear Data Structures)
Linked List [Data Structure - Linear]

Stack [Data Structure - Linear]

Queue [Data Structure - Linear]

Deque [Data Structure - Linear]

Monotonic Stack/Queue [Pattern]

Design Data Structures (LRU/LFU Cache, Rate Limiter) [Pattern / Architecture]

Phase 5: Hierarchical Structures (Trees & Priority)
Trees [Data Structure - Non-Linear]

Tree Traversals [Algorithm]

Lowest Common Ancestor (LCA) [Algorithm]

Binary Search Tree (BST) [Data Structure - Non-Linear]

Heaps / Priority Queue [Data Structure - Non-Linear]

Top K Elements [Pattern]

K-way Merge [Pattern]

Tries [Data Structure - Non-Linear]

Segment Tree / Fenwick Tree (BIT) [Data Structure - Non-Linear]

Phase 6: State Space Exploration (Graphs & Backtracking)
Backtracking [Pattern]

Graphs [Data Structure - Non-Linear]

Matrix Traversal [Pattern]

Graph Traversals [Algorithm]

Topological Sort [Algorithm]

Union Find (Disjoint Set) [Data Structure - Non-Linear]

Shortest Path (Dijkstra / Bellman-Ford / Floyd-Warshall) [Algorithm]

Minimum Spanning Tree (Kruskal's / Prim's) [Algorithm]

Phase 7: Optimization (The Hardest Part)
Greedy [Pattern]

Advanced String Matching (KMP / Rabin-Karp) [Algorithm]

Dynamic Programming [Pattern]

-----------------------------------------------------------

# Old version

==> Data Structures
=> Linear
. Array
. Strings
. Linked List
. Stack
. Queue
. Deque
. Hash Table / Hash Map

=> Non-Linear
. Trees
. Binary Search Tree (BST)
. Heaps / Priority Queue
. Segment Tree / Fenwick Tree (BIT)
. Graphs
. Tries
. Union Find (Disjoint Set)

==> Algorithms
. Linear Search
. Basic Sorting (Bubble, Selection, Insertion)
. Merge Sort / Quick Sort
. Cyclic Sort
. Binary Search
. Modified Binary Search
. Bit Manipulation
. Tree Traversals
. Graph Traversals
. Topological Sort
. Shortest Path (Dijkstra / Bellman-Ford / Floyd-Warshall)
. Minimum Spanning Tree (Kruskal's / Prim's)

==> Patterns
. Two Pointers
. Fast & Slow Pointers
. Sliding Window
. Prefix Sum
. Intervals
. Cyclic Sort ← borderline pattern/algorithm, fits both
. Matrix Traversal
. Monotonic Stack/Queue
. Divide & Conquer
. Greedy
. Recursion
. Backtracking
. Top K Elements (Heap)
. K-way Merge
. Dynamic Programming

================================================

====> order of learning
=> Phase 1: Basic Linear Structures & Their Patterns
. Time & Space Complexity (Big-O)
. array
. strings
. Recursion (pattern) [base case, recursive case, call stack visualization]
. searching (Algorithm) [Linear Search]
. Basic Sorting (Bubble, Selection, Insertion)
. two pointers (pattern)
. binary search (algorithm)
. Modified Binary Search
. sliding window (pattern)
. Cyclic Sort
. prefix sum (pattern) [(1D and 2D)]
. Intervals (Pattern)
. Matrix Traversal (Pattern) [indexing, 2D prefix sum]

=> Phase 2: The Power of Lookup (Hashing)
. hash table /hash map
. Greedy (Pattern)

=> Phase 3: Pointers & Recursion
. linked list
. Recursion (pattern) [multiple recursive calls, memoization prep, linked list recursion]
. sorting (Merge sort, Quick sort)
. Divide and Conquer (Pattern)
. stack
. queue
. Deque (Double-ended Queue)
. Monotonic Stack/Queue (pattern)
. fast and slow pointers (pattern)

=> Phase 4: Non-Linear Structures (Hierarchical)
. Trees and properties (height, depth, diameter)
. binary trees
. Tree Traversals (Algorithm) [(preorder, inorder, postorder, level-order)]
. Binary Search Tree (BST)
. Heaps / Priority Queue
. Segment Tree / Fenwick Tree (BIT)
. Top K Elements (Pattern)
. K-way Merge

=> Phase 5: Advanced Search & Backtracking
. Backtracking (Pattern)
. Tries

=> Phase 6: Connectivity (Graphs)
. Graphs and Graph representations (Adjacency List / Matrix)
. Matrix Traversal (Pattern) [(DFS/BFS on grids)]
. Graph Traversals (Algorithm)
. Topological Sort
. Union Find (Disjoint Set)
. Shortest Path (Algorithm) (Dijkstra / Bellman-Ford / Floyd-Warshall)
. Minimum Spanning Tree (Kruskal's / Prim's)

=> Phase 7: Optimization (The Hardest Part)
. Bit Manipulation (algorithm)
. Dynamic Programming  (pattern) [Recursion → Memoization. Tabulation. Space Optimization]