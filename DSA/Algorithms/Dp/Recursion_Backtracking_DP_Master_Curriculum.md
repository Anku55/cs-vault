# Recursion, Backtracking & Dynamic Programming in C++
## A 26-week curriculum for independent problem solving and competitive programming

**Profile assumed:** C++ programmer with basic DSA, STL, arrays, strings, pointers and introductory contest experience.  
**Primary platforms:** LeetCode, CSES, AtCoder, Codeforces and CodeChef. USACO is an optional extension.  
**Workload:** 15–20 focused hours per week; compressed and extended variants are included.

> **Outcome:** derive solutions to unfamiliar recursion, backtracking and DP problems from first principles. Problem counts are a means of building evidence, not a definition of mastery.

---

## Contents

1. [Executive overview](#1-executive-overview)
2. [Complete prerequisite checklist](#2-complete-prerequisite-checklist)
3. [Master curriculum and topic dependency graph](#3-master-curriculum-and-topic-dependency-graph)
4. [Detailed recursion roadmap](#4-detailed-recursion-roadmap)
5. [Recursion problem-solving patterns](#5-recursion-problem-solving-patterns)
6. [Detailed backtracking roadmap](#6-detailed-backtracking-roadmap)
7. [Dynamic programming foundations](#7-dynamic-programming-foundations)
8. [Classical and intermediate DP patterns](#8-classical-and-intermediate-dp-patterns)
9. [Intermediate and advanced DP roadmap](#9-intermediate-and-advanced-dp-roadmap)
10. [DP optimization roadmap](#10-dp-optimization-roadmap)
11. [Platform-wise practice strategy](#11-platform-wise-practice-strategy)
12. [Best learning resources](#12-best-learning-resources-and-how-to-use-them)
13. [26-week study calendar](#13-the-26-week-study-calendar)
14. [Practice methodology](#14-daily-and-weekly-problem-solving-methodology)
15. [Revision and tracking system](#15-revision-and-tracking-system)
16. [Competitive programming integration](#16-competitive-programming-integration)
17. [Phase-wise tests](#17-phase-wise-tests-and-pass-criteria)
18. [Final mastery challenge](#18-final-mastery-challenge-set--36-problems)
19. [Repository layout](#19-repository-and-tracking-layout)
20. [Research notes and source quality](#20-research-notes-and-source-quality)
21. [Final operating principles](#21-final-operating-principles)

---

## 1. Executive overview

| Track | Target practice bank | Main outcome |
|---|---:|---|
| Recursion and recursive decomposition | 36 problems | Trace calls, derive recurrences, analyse the search tree |
| Backtracking and constraint search | 43 problems | Enumerate, prune, handle duplicates and prove completeness |
| Classical and intermediate DP | 124 problems | Design states/transitions and implement standard families |
| Advanced DP and optimization | 63 problems | Handle masks, trees, digits, DAGs, probability and optimized transitions |
| **Total curated bank** | **266 entries** | A selective curriculum, not a quota to finish blindly |

**Difficulty labels:** L1–L5 are curriculum levels, not platform ratings. Roughly, L1 = foundations, L2 = basic application, L3 = intermediate, L4 = challenging, L5 = advanced CP. Official ratings are included only where separately noted and may change.

### The problem-solving pipeline

```text
Read constraints and objective
          |
          v
Identify decisions and legal choices
          |
          v
Write a brute-force recursive definition
          |
          v
Ask what information determines the remaining problem
          |
          v
Define a state and prove it is sufficient
          |
          v
Derive transitions + base cases
          |
          v
Count states × work per transition
          |
          v
Choose top-down or bottom-up evaluation
          |
          v
Prove order, optimise memory / transitions, reconstruct
```

The critical skill is **state design**. A recurrence that is easy to code but omits information needed by future decisions is not a valid DP state.

### How to use this document

1. Follow the phases in order. Do not jump to advanced DP before being able to write a correct recursive state.
2. For each problem, first solve it without looking at an editorial. Record the state, transition, proof and complexity.
3. Use the `L1–L5` tags to choose the next task. They are sequencing labels, not difficulty claims made by the platforms.
4. Prefer completing a smaller set with independent re-solves over racing through all 262 entries.
5. Treat Codeforces and contest problems as transfer tests: they measure whether the ideas survive unfamiliar wording.

---

## 2. Complete prerequisite checklist

### Essential prerequisites

| Prerequisite | Required depth | Why it matters | Self-test |
|---|---|---|---|
| C++ functions and references | Pass values/references, `const`, function signatures | Recursive calls pass and update state | Implement recursive sum and backtracking with a reference accumulator |
| STL | `vector`, `string`, `array`, `pair`, `sort`, `set`, `map`, `unordered_map`, `queue`, `bitset` basics | Store states, memoize and represent choices | Choose the right container and justify its complexity |
| Call stack | Stack frame, local variables, return address, recursion depth | Understand what each recursive call remembers | Draw the stack for a 4-level recursive function |
| Asymptotic analysis | Big-O, nested loops, recursion trees | Estimate brute force and DP feasibility | Explain why `2^n`, `n·2^n`, `n^3` differ |
| Recurrence relations | Substitute, expand, identify repeated subproblems | Describe recursive running time and value recurrence | Solve `T(n)=2T(n/2)+n` and `T(n)=T(n-1)+n` |
| Induction | Base case, inductive hypothesis, inductive step | Prove recurrences and DP correctness | Prove a 1D recurrence by induction |
| Basic combinatorics | Sum/product rule, permutations, combinations, binomial coefficients | Count search spaces and transitions | Estimate subsets, permutations and combinations |
| Binary representation | Bitwise AND/OR/XOR, shifts, masks, `popcount` | Required for bitmask DP and SOS DP | Enumerate all submasks of a mask |
| Arrays and strings | Indexing, prefix/suffix scans, coordinate compression basics | Common DP dimensions and transitions | Implement prefix sums and a frequency table |
| Trees and graphs | Root, parent, child, subtree, DAG, topological order | Required for tree DP, rerooting and DAG DP | Topologically sort a DAG and root a tree |

### Useful but not required before Phase 1

| Topic | When to learn | Reason |
|---|---|---|
| Modular arithmetic and fast exponentiation | Before counting DP / AtCoder | Prevent overflow and handle modular counts |
| Fenwick tree and segment tree | Before optimized DP | Support fast predecessor/range transitions |
| Shortest paths and topological sorting | Before DAG DP | Establish evaluation order on graph states |
| Probability basics | Before expected-value DP | Interpret expected values and transition probabilities |
| Convexity / monotone functions | Before CHT and divide-and-conquer DP | Understand optimization preconditions |
| Generating functions | Specialist extension | Useful for counting recurrences, not an early prerequisite |

### Readiness gate

You are ready for recursion study when you can:
- Implement functions with clear input/output contracts.
- Analyse a loop or nested loop without guessing.
- Explain references, vector copying and mutation.
- Write a basic proof by induction.
- Estimate `2^n` and `n!` search spaces.

Do **not** delay recursion until you have mastered advanced mathematics. Learn the needed mathematics alongside the curriculum.

---

## 3. Master curriculum and topic dependency graph

```mermaid
flowchart TD
    A["C++ / STL / complexity"] --> B["Call stack and recurrence relations"]
    B --> C["Basic recursion"]
    C --> D["Subsets, subsequences and permutations"]
    D --> E["Decision trees and exhaustive search"]
    E --> F["Backtracking, pruning and constraints"]
    C --> G["Brute-force recurrence"]
    G --> H["Overlapping subproblems"]
    H --> I["Memoization and state design"]
    I --> J["Tabulation and evaluation order"]
    J --> K["Classical DP patterns"]
    K --> L["String, interval and stock DP"]
    K --> M["DAG and tree DP"]
    M --> N["Rerooting and digit DP"]
    K --> O["Bitmask and profile DP"]
    L --> P["Transition optimizations"]
    M --> P
    O --> P
    P --> Q["Contest-level mixed DP"]
```

**Dependency rule:** DP is not a separate trick that replaces recursion. It is often a way to evaluate a recursive state graph efficiently when many paths reach the same state. Backtracking instead explores candidate solutions while maintaining and restoring a mutable partial solution. The techniques overlap, but their objectives differ.

| Technique | What is being explored? | When it fits |
|---|---|---|
| Recursion | A smaller or simpler instance of the same problem | Natural decomposition or recursive definition |
| Backtracking | A space of candidate constructions | Need to enumerate/find feasible solutions under constraints |
| DP | A finite set of reusable states and dependencies | Many paths reach equivalent subproblems; state graph is manageable |
| Greedy | A sequence of locally selected irreversible decisions | A proof shows a local choice is globally safe |
| Divide and conquer | Independent subproblems, then combine | Subproblems can be solved separately; merge is efficient |

---

## 4. Detailed recursion roadmap

### 4.1 The recursive function contract

For every recursive function, state explicitly:

1. **Meaning:** what does `f(args...)` return or accomplish?
2. **Base case:** for which smallest states is the answer known directly?
3. **Progress:** which argument becomes strictly closer to a base case?
4. **Recursive step:** how are smaller calls combined?
5. **Return flow:** what value comes back from each child call?
6. **Complexity:** how many calls are made, and how much work occurs per call?

A recursive function must make measurable progress. If no argument approaches a base case, the function may recurse forever.

### 4.2 Concepts and sequence

| Order | Concept | What to understand | Typical failure |
|---:|---|---|---|
| 1 | Base and recursive cases | Smallest valid input and progress measure | Missing or incorrect base case |
| 2 | Call stack and stack frames | Each call owns parameters and local state | Assuming local variables are shared |
| 3 | Parameterized recursion | Pass state through arguments | Unnecessary global variables |
| 4 | Functional recursion | Return a computed answer | Printing instead of returning |
| 5 | Multiple recursive calls | Branching factor and recursion tree | Underestimating exponential growth |
| 6 | Recursion tree | Number of nodes per depth | Multiplying depth by branching factor incorrectly |
| 7 | Return flow | Calls finish in reverse stack order | Updating an answer at the wrong point |
| 8 | Tail vs non-tail recursion | Work after recursive call | Assuming C++ guarantees tail-call elimination |
| 9 | Recursion depth | Stack limits and maximum depth | Stack overflow on large `n` |
| 10 | Divide and conquer | Split, solve, combine | Overlapping subproblems mistaken for independent halves |
| 11 | Recurrence analysis | Derive time from the call tree | Analysing only the number of source-code lines |

### 4.3 Three recursion styles

**Parameterized / accumulator style**
```cpp
void printUpTo(int i, int n) {
    if (i > n) return;
    cout << i << '\n';
    printUpTo(i + 1, n);
}
```

**Functional / return style**
```cpp
long long sum(int n) {
    if (n == 0) return 0;
    return n + sum(n - 1);
}
```

**Multiple recursive calls**
```cpp
long long fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```
The third implementation is intentionally inefficient: it creates a branching tree and repeats the same arguments. It is a useful bridge to memoization.

### 4.4 Recursion tree, decision tree and state space

- A **recursion tree** records the actual function calls made by one execution.
- A **decision tree** represents the alternatives available at each decision point.
- A **state space** is the collection of distinct configurations or subproblems.
- Different paths in a decision tree can lead to the same state. That is the key opportunity for DP.
- Backtracking usually distinguishes paths because they may represent different partial solutions; DP merges them only when the future depends on exactly the same state information.

### 4.5 Recursion practice ladder — 36 problems

| No. | Problem | Platform | Level | Link | Concept tested | Why solve it |
|---:|---|---|:---:|---|---|---|
| 1 | Fibonacci Number (509) | LeetCode | L1 | [Open](https://leetcode.com/problems/fibonacci-number/) | two recursive calls | Trace repeated work in the call tree. |
| 2 | Climbing Stairs (70) | LeetCode | L1 | [Open](https://leetcode.com/problems/climbing-stairs/) | 1D recurrence | Derive from the final step. |
| 3 | N-th Tribonacci (1137) | LeetCode | L1 | [Open](https://leetcode.com/problems/n-th-tribonacci-number/) | multiple dependencies | Compare calls with unique argument states. |
| 4 | Pow(x,n) (50) | LeetCode | L2 | [Open](https://leetcode.com/problems/powx-n/) | divide and conquer | Halve the exponent; handle negatives. |
| 5 | K-th Symbol in Grammar (779) | LeetCode | L2 | [Open](https://leetcode.com/problems/k-th-symbol-in-grammar/) | recursive index mapping | Reason by position, not full construction. |
| 6 | Find Kth Bit in Nth Binary String (1545) | LeetCode | L2 | [Open](https://leetcode.com/problems/find-kth-bit-in-nth-binary-string/) | recursive symmetry | Use the recursive structure and mirror mapping. |
| 7 | Reverse String (344) | LeetCode | L1 | [Open](https://leetcode.com/problems/reverse-string/) | two-pointer recursion | Shrink the subproblem correctly. |
| 8 | Reverse Linked List (206) | LeetCode | L2 | [Open](https://leetcode.com/problems/reverse-linked-list/) | pointer recursion | Understand rewiring and return flow. |
| 9 | Merge Two Sorted Lists (21) | LeetCode | L2 | [Open](https://leetcode.com/problems/merge-two-sorted-lists/) | structural recursion | Solve the head decision, recurse on the suffix. |
| 10 | Swap Nodes in Pairs (24) | LeetCode | L2 | [Open](https://leetcode.com/problems/swap-nodes-in-pairs/) | linked-list recursion | Track local rewiring and returned suffix. |
| 11 | Same Tree (100) | LeetCode | L1 | [Open](https://leetcode.com/problems/same-tree/) | tree recursion | Combine corresponding subtree answers. |
| 12 | Symmetric Tree (101) | LeetCode | L2 | [Open](https://leetcode.com/problems/symmetric-tree/) | paired recursion | Design a helper with two node parameters. |
| 13 | Maximum Depth of Binary Tree (104) | LeetCode | L1 | [Open](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | tree height | Define exactly what the call returns. |
| 14 | Minimum Depth of Binary Tree (111) | LeetCode | L2 | [Open](https://leetcode.com/problems/minimum-depth-of-binary-tree/) | base-case correctness | Handle a missing child correctly. |
| 15 | Path Sum (112) | LeetCode | L2 | [Open](https://leetcode.com/problems/path-sum/) | root-to-leaf state | Pass remaining target down the tree. |
| 16 | Path Sum II (113) | LeetCode | L2 | [Open](https://leetcode.com/problems/path-sum-ii/) | path construction and undo | Restore mutable path after each branch. |
| 17 | Sum Root to Leaf Numbers (129) | LeetCode | L2 | [Open](https://leetcode.com/problems/sum-root-to-leaf-numbers/) | accumulated state | Carry the numeric prefix down the tree. |
| 18 | Preorder Traversal (144) | LeetCode | L1 | [Open](https://leetcode.com/problems/binary-tree-preorder-traversal/) | traversal order | Separate visit order from recursion structure. |
| 19 | Inorder Traversal (94) | LeetCode | L1 | [Open](https://leetcode.com/problems/binary-tree-inorder-traversal/) | traversal order | Understand left-root-right return flow. |
| 20 | Postorder Traversal (145) | LeetCode | L1 | [Open](https://leetcode.com/problems/binary-tree-postorder-traversal/) | postorder return flow | Process a node after its children. |
| 21 | Invert Binary Tree (226) | LeetCode | L1 | [Open](https://leetcode.com/problems/invert-binary-tree/) | recursive transformation | Transform a structure through child transforms. |
| 22 | Merge Two Binary Trees (617) | LeetCode | L2 | [Open](https://leetcode.com/problems/merge-two-binary-trees/) | structural recursion | Combine two recursive inputs and null cases. |
| 23 | Validate BST (98) | LeetCode | L3 | [Open](https://leetcode.com/problems/validate-binary-search-tree/) | range constraints | Propagate valid lower and upper bounds. |
| 24 | Search in a BST (700) | LeetCode | L1 | [Open](https://leetcode.com/problems/search-in-a-binary-search-tree/) | recursive invariant | Use ordering to eliminate a branch. |
| 25 | Kth Smallest in a BST (230) | LeetCode | L2 | [Open](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | inorder recursion | Exploit sorted inorder order and early termination. |
| 26 | Lowest Common Ancestor (236) | LeetCode | L3 | [Open](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | postorder aggregation | Define what each subtree reports to its parent. |
| 27 | Binary Tree Paths (257) | LeetCode | L2 | [Open](https://leetcode.com/problems/binary-tree-paths/) | path construction | Build and restore a root-to-leaf path. |
| 28 | Diameter of Binary Tree (543) | LeetCode | L3 | [Open](https://leetcode.com/problems/diameter-of-binary-tree/) | local return plus global optimum | Separate returned height from global answer. |
| 29 | Balanced Binary Tree (110) | LeetCode | L3 | [Open](https://leetcode.com/problems/balanced-binary-tree/) | height and validity | Avoid repeatedly recomputing subtree heights. |
| 30 | Subtree of Another Tree (572) | LeetCode | L2 | [Open](https://leetcode.com/problems/subtree-of-another-tree/) | recursive matching | Separate root search from structural equality. |
| 31 | Unique Binary Search Trees (96) | LeetCode | L3 | [Open](https://leetcode.com/problems/unique-binary-search-trees/) | Catalan recurrence | Count root choices and left/right ranges. |
| 32 | Unique BST II (95) | LeetCode | L4 | [Open](https://leetcode.com/problems/unique-binary-search-trees-ii/) | constructive recursion | Combine every left/right subtree pair. |
| 33 | Different Ways to Add Parentheses (241) | LeetCode | L4 | [Open](https://leetcode.com/problems/different-ways-to-add-parentheses/) | divide at operators | Use each operator as a possible split. |
| 34 | All Possible Full Binary Trees (894) | LeetCode | L4 | [Open](https://leetcode.com/problems/all-possible-full-binary-trees/) | recursive generation | Combine and cache subtree shapes. |
| 35 | Tower of Hanoi (2165) | CSES | L2 | [Open](https://cses.fi/problemset/task/2165/) | recursive decomposition | Derive the move sequence and output-size cost. |
| 36 | Weird Algorithm (1068) | CSES | L1 | [Open](https://cses.fi/problemset/task/1068/) | recursive process and termination | Model a changing argument and termination condition. |

### 4.6 Recursion mastery test

Pass only when you can do all of the following without hints:
- Define the function's meaning in one sentence.
- Identify base case and progress variable.
- Trace calls and returns for a small input.
- Draw the recursion tree for a branching example.
- Derive the call count / time complexity.
- Convert a simple recursive sequence into an iterative implementation.
- Explain when recursion depth is unsafe in C++.

---

## 5. Recursion problem-solving patterns

These are the recurring forms of recursive search. Their connection is the same: a state is expanded into smaller states, and a stopping condition makes the search finite.

| Pattern | State / decision | Recurrence idea | Typical complexity | First implementation exercise |
|---|---|---|---|---|
| Array traversal | Index `i` | Process `a[i]`, recurse to `i+1` | `O(n)` | Recursive sum / maximum |
| String recursion | Index or remaining substring | Match, skip, or choose character | Usually `O(n)` or branching | Reverse string / palindrome check |
| Include / exclude | `(i, current)` | Include item or skip item | `O(2^n)` | Generate all subsets |
| Subsequences | `(i, path)` | Choose or reject each element | `2^n` leaves; output cost additional | Print all subsequences |
| Subset sum | `(i, remaining)` | Include or exclude current item | `O(2^n)` brute force | Find any subset with target sum |
| Combinations | `(start, remaining, path)` | Choose next index greater than prior | `O(C(n,k))` output-sensitive | Choose `k` elements |
| Permutations | `(path, used)` | Choose any currently unused element | `O(n!)` leaves | Generate distinct permutations |
| Partitioning | `(start, path)` | Choose a valid next cut | Exponential in worst case | Palindrome partitioning |
| Recursive search | Search interval / tree node | Explore a smaller range or child | Often `O(log n)` or `O(n)` | Binary search / tree traversal |
| Constraint recursion | Partial assignment | Extend only if constraints remain satisfiable | Exponential, with pruning | N-Queens / Sudoku |
| Mathematical recursion | Integer / tuple | Reduce argument using a mathematical identity | Depends on recurrence | GCD, exponentiation |

### Include/exclude derivation

For an array of `n` elements, every element has two decisions: include or exclude.

\[
T(n)=2T(n-1)+O(1), \quad T(0)=O(1)
\]

Therefore the number of leaves is \(2^n\). If the algorithm copies or prints an `O(n)` subset at each leaf, account for the output cost as well.

```cpp
void subsets(int i, const vector<int>& a, vector<int>& path) {
    if (i == (int)a.size()) {
        // Process one subset represented by path.
        return;
    }

    path.push_back(a[i]);        // include
    subsets(i + 1, a, path);
    path.pop_back();             // undo

    subsets(i + 1, a, path);     // exclude
}
```

### Subsequence vs subset vs permutation

- **Subsequence:** relative order is preserved; elements need not be contiguous.
- **Subset:** order is irrelevant; each element is selected or not.
- **Permutation:** order matters; a selection is arranged.
- With distinct input values, there are `2^n` subsets, `2^n` subsequences by index, and `n!` permutations. Duplicate values can make multiple index choices produce identical value sequences.

---

## 6. Detailed backtracking roadmap

### 6.1 The choose–explore–undo invariant

A reliable backtracking frame has four parts:

1. Check whether the current partial construction is invalid.
2. If complete, record or evaluate the solution.
3. Iterate over legal next choices.
4. Apply a choice, recurse, then undo exactly that choice.

```cpp
void search(State& state) {
    if (!stillValid(state)) return;       // prune
    if (isComplete(state)) {
        saveAnswer(state);
        return;
    }

    for (Choice c : legalChoices(state)) {
        apply(state, c);                  // choose
        search(state);                    // explore
        undo(state, c);                   // undo
    }
}
```

**Invariant:** when a recursive call returns, the mutable state must be exactly as it was before that call. A missed undo is one of the most common backtracking bugs.

### 6.2 How to recognise backtracking

Backtracking is a reasonable candidate when:
- The problem asks to enumerate all valid constructions, find one feasible construction, or search a constrained configuration.
- The input size is small enough for exponential search, or there are strong pruning rules.
- A partial assignment can be rejected before it is complete.
- The order of choices matters or constraints depend on the chosen prefix.

It is usually insufficient when:
- `n` makes `2^n` or `n!` impossible and there is no strong pruning.
- Many different paths reach the same future-relevant state; consider memoization/DP.
- A greedy proof or polynomial graph algorithm exists.
- The task asks for a count or optimum and the state can be merged safely.

### 6.3 Backtracking topic order

| Order | Topic | What to master |
|---:|---|---|
| 1 | Basic template | Choose, explore, undo |
| 2 | Feasibility checks | Validate partial states early |
| 3 | Pruning | Stop branches that cannot lead to a solution |
| 4 | Duplicate handling | Sort, skip equal siblings, or use frequency counts |
| 5 | Combination generation | Enforce increasing indices to avoid reordered duplicates |
| 6 | Permutation generation | Track used positions or swap in-place |
| 7 | String partitioning | Choose the next cut and validate segment |
| 8 | Grid search | Track visited cells, boundaries and movement rules |
| 9 | Constraint satisfaction | Maintain row/column/box/diagonal availability |
| 10 | Graph search | Avoid repeated vertices; understand path constraints |
| 11 | Branch and bound | Use an optimistic bound to cut noncompetitive branches |
| 12 | Search + memoization | Cache repeated states when path history can be compressed |

### 6.4 Duplicate handling patterns

**Sorted siblings**
```cpp
sort(a.begin(), a.end());
for (int j = start; j < (int)a.size(); ++j) {
    if (j > start && a[j] == a[j - 1]) continue;
    // choose a[j]
}
```

**Frequency-based construction**
- Count each value.
- Choose a value only while its remaining frequency is positive.
- Decrement before recursion and restore afterward.

**Permutation with used indices**
- `used[i]` tracks whether a position is in the current permutation.
- When values are duplicated, skip a duplicate if its previous equal position has not been used in the current branch.

### 6.5 Backtracking problem ladder — 43 problems

| No. | Problem | Platform | Level | Link | Concept tested | Why solve it |
|---:|---|---|:---:|---|---|---|
| 1 | Letter Combinations of a Phone Number (17) | LeetCode | L2 | [Open](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | Cartesian-product search | Choose one character for each digit. |
| 2 | Generate Parentheses (22) | LeetCode | L3 | [Open](https://leetcode.com/problems/generate-parentheses/) | prefix constraints | Prune when closing brackets exceed opening. |
| 3 | Combination Sum (39) | LeetCode | L3 | [Open](https://leetcode.com/problems/combination-sum/) | unbounded choice | Model reuse without duplicate orderings. |
| 4 | Combination Sum II (40) | LeetCode | L3 | [Open](https://leetcode.com/problems/combination-sum-ii/) | duplicate skipping | Skip equal siblings, not all equal values. |
| 5 | Permutations (46) | LeetCode | L2 | [Open](https://leetcode.com/problems/permutations/) | used[] / swap generation | Understand state and restoration. |
| 6 | Permutations II (47) | LeetCode | L4 | [Open](https://leetcode.com/problems/permutations-ii/) | duplicate-aware permutations | Prevent equivalent choices at the same depth. |
| 7 | N-Queens (51) | LeetCode | L4 | [Open](https://leetcode.com/problems/n-queens/) | constraint propagation | Check columns and diagonals in O(1). |
| 8 | N-Queens II (52) | LeetCode | L4 | [Open](https://leetcode.com/problems/n-queens-ii/) | counting search | Count without materializing boards. |
| 9 | Combinations (77) | LeetCode | L2 | [Open](https://leetcode.com/problems/combinations/) | choose k from n | Prune using remaining slots. |
| 10 | Subsets (78) | LeetCode | L2 | [Open](https://leetcode.com/problems/subsets/) | include/exclude | Relate the tree to 2^n subsets. |
| 11 | Word Search (79) | LeetCode | L3 | [Open](https://leetcode.com/problems/word-search/) | grid DFS and restore | Prevent cell reuse and restore visited state. |
| 12 | Subsets II (90) | LeetCode | L3 | [Open](https://leetcode.com/problems/subsets-ii/) | duplicate subsets | Sort and skip equal candidates at one depth. |
| 13 | Restore IP Addresses (93) | LeetCode | L3 | [Open](https://leetcode.com/problems/restore-ip-addresses/) | bounded partitioning | Prune using remaining characters and parts. |
| 14 | Palindrome Partitioning (131) | LeetCode | L3 | [Open](https://leetcode.com/problems/palindrome-partitioning/) | string partition search | Enumerate cuts and validate segments. |
| 15 | Combination Sum III (216) | LeetCode | L3 | [Open](https://leetcode.com/problems/combination-sum-iii/) | fixed-size bounded choices | Use lower and upper possible-sum bounds. |
| 16 | Expression Add Operators (282) | LeetCode | L5 | [Open](https://leetcode.com/problems/expression-add-operators/) | operator insertion | Carry previous operand to handle precedence. |
| 17 | Sudoku Solver (37) | LeetCode | L5 | [Open](https://leetcode.com/problems/sudoku-solver/) | constraint satisfaction | Choose a constrained cell and propagate candidates. |
| 18 | Unique Paths III (980) | LeetCode | L5 | [Open](https://leetcode.com/problems/unique-paths-iii/) | Hamiltonian grid path | Track visited cells and required remaining steps. |
| 19 | Word Search II (212) | LeetCode | L5 | [Open](https://leetcode.com/problems/word-search-ii/) | backtracking plus trie | Share prefixes and avoid repeated string searches. |
| 20 | Word Ladder II (126) | LeetCode | L5 | [Open](https://leetcode.com/problems/word-ladder-ii/) | shortest-path DAG plus path enumeration | Separate distance discovery from path enumeration. |
| 21 | Partition to K Equal Sum Subsets (698) | LeetCode | L4 | [Open](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) | symmetry pruning | Break symmetry among interchangeable buckets. |
| 22 | Matchsticks to Square (473) | LeetCode | L4 | [Open](https://leetcode.com/problems/matchsticks-to-square/) | bin assignment | Sort large items first; prune equal side sums. |
| 23 | Maximum Length of a Concatenated String (1239) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/) | subset-compatible strings | Represent character usage as a bitmask. |
| 24 | Maximum Score Words (1255) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximum-score-words-formed-by-letters/) | resource-constrained include/exclude | Maintain letter frequencies as a budget. |
| 25 | Non-decreasing Subsequences (491) | LeetCode | L3 | [Open](https://leetcode.com/problems/non-decreasing-subsequences/) | duplicate-aware enumeration | Use per-depth deduplication. |
| 26 | Letter Tile Possibilities (1079) | LeetCode | L4 | [Open](https://leetcode.com/problems/letter-tile-possibilities/) | multiset generation | Avoid duplicate permutations with frequencies. |
| 27 | Lexicographically Largest Valid Sequence (1718) | LeetCode | L5 | [Open](https://leetcode.com/problems/construct-the-lexicographically-largest-valid-sequence/) | ordered constraint search | Try descending values and terminate at first valid result. |
| 28 | Beautiful Subsets (2597) | LeetCode | L4 | [Open](https://leetcode.com/problems/the-number-of-beautiful-subsets/) | constraint-aware subset count | Track conflicts while choosing or skipping. |
| 29 | Maximum OR Subsets (2044) | LeetCode | L3 | [Open](https://leetcode.com/problems/count-number-of-maximum-bitwise-or-subsets/) | subset enumeration | Compare DFS and bitmask enumeration. |
| 30 | Descending Consecutive Split (1849) | LeetCode | L4 | [Open](https://leetcode.com/problems/splitting-a-string-into-descending-consecutive-values/) | partition constraints | Handle leading zeroes and numeric overflow. |
| 31 | Word Break II (140) | LeetCode | L4 | [Open](https://leetcode.com/problems/word-break-ii/) | sentence enumeration | Memoize dead suffix states to avoid repeated work. |
| 32 | Binary Watch (401) | LeetCode | L2 | [Open](https://leetcode.com/problems/binary-watch/) | combination enumeration | Enumerate bit choices and validate ranges. |
| 33 | Distribute Repeating Integers (1655) | LeetCode | L5 | [Open](https://leetcode.com/problems/distribute-repeating-integers/) | frequency compression | Assign customer subsets after compressing equal values. |
| 34 | Creating Strings (1622) | CSES | L2 | [Open](https://cses.fi/problemset/task/1622/) | unique permutations | Use next_permutation or recursive multiset generation. |
| 35 | Apple Division (1623) | CSES | L2 | [Open](https://cses.fi/problemset/task/1623/) | subset enumeration | Build include/exclude tree; reason about 2^n. |
| 36 | Chessboard and Queens (1624) | CSES | L4 | [Open](https://cses.fi/problemset/task/1624/) | row-wise constraint search | Maintain column and diagonal occupancy. |
| 37 | Grid Paths (1625) | CSES | L5 | [Open](https://cses.fi/problemset/task/1625/) | grid search with pruning | Recognize split corridors and unreachable regions. |
| 38 | Rat in a Maze | GeeksforGeeks | L3 | [Open](https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1) | grid path enumeration | Practice mark-explore-unmark. |
| 39 | N-Queen Problem | GeeksforGeeks | L4 | [Open](https://www.geeksforgeeks.org/problems/n-queen-problem0315/1) | constraint-based placement | Compare arrays with bitmask checks. |
| 40 | Complete Search with Recursion | USACO Guide | L3 | [Open](https://usaco.guide/bronze/complete-rec) | permutations, subsets, pruning | Use a contest-oriented complete-search set. |
| 41 | Competitive Programmer's Handbook — Complete Search | CSES / CPH | L3 | [Open](https://cses.fi/book/book.pdf) | systematic exhaustive search | Treat brute force as a principled baseline. |
| 42 | Hamiltonian Path | GeeksforGeeks | L5 | [Open](https://www.geeksforgeeks.org/problems/hamiltonian-path2522/1) | graph backtracking / visited set | Try each unused adjacent vertex; understand factorial search and pruning. |
| 43 | The Knight's Tour Problem | GeeksforGeeks | L5 | [Open](https://www.geeksforgeeks.org/problems/the-knights-tour-problem/1) | grid backtracking / heuristic ordering | Visit every square once; compare plain backtracking with Warnsdorff-style ordering. |

### 6.6 Backtracking mastery test

You pass this phase when you can:
- State what each recursion frame represents.
- Explain why every valid solution is generated exactly once.
- Prove why a pruning rule cannot remove a valid solution.
- Avoid duplicate results.
- Restore all mutated state after a child call.
- Estimate the worst-case search tree.
- Explain when memoization is possible and what information belongs in the memoization key.

---

## 7. Dynamic programming foundations

### 7.1 What DP actually is

Dynamic programming is a method for solving a problem by defining a set of **states**, expressing each state using smaller or otherwise dependent states, and evaluating each distinct state once (or a bounded number of times).

Two common indicators:
- **Overlapping subproblems:** independent recursive paths repeatedly request the same state.
- **Optimal substructure:** an optimal solution can be expressed using optimal solutions to appropriately defined smaller states.

These are useful clues, not a substitute for defining a correct state.

### 7.2 The SRTBOT-style design checklist

For an unfamiliar DP problem, write these items before coding:

1. **Subproblem:** what does `dp[state]` mean?
2. **Relation:** which previous / child states can produce it?
3. **Topological order:** in what order can dependencies be evaluated?
4. **Base cases:** which states are known without transitions?
5. **Original problem:** which state / aggregate answers the statement?
6. **Time analysis:** number of states × transition work.
7. **Space analysis:** memory needed for stored states and reconstruction.

### 7.3 From brute-force recursion to DP

Use Fibonacci as the smallest example. It illustrates overlapping subproblems, not the full complexity of DP state design.

**Step 1 — brute force**
```cpp
long long fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```
Time is exponential, approximately \(O(\varphi^n)\), because the same arguments are computed many times. Maximum call depth is `O(n)`.

**Step 2 — identify the state**

The answer to a call depends only on `n`. Therefore `n` is a sufficient memoization key.

**Step 3 — memoization**
```cpp
long long fibMemo(int n, vector<long long>& memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}
```
There are `n+1` distinct states and constant work per state: `O(n)` time and `O(n)` memory, including recursion stack.

**Step 4 — tabulation**
```cpp
long long fibTab(int n) {
    if (n <= 1) return n;
    vector<long long> dp(n + 1, 0);
    dp[1] = 1;
    for (int i = 2; i <= n; ++i)
        dp[i] = dp[i - 1] + dp[i - 2];
    return dp[n];
}
```
Dependencies are smaller indices, so increasing order is valid. Time `O(n)`, memory `O(n)`.

**Step 5 — rolling memory**
```cpp
long long fibOptimized(int n) {
    if (n <= 1) return n;
    long long prev2 = 0, prev1 = 1;
    for (int i = 2; i <= n; ++i) {
        long long cur = prev1 + prev2;
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```
Only the previous two values are needed: `O(n)` time and `O(1)` auxiliary memory.

### 7.4 What must be true for a state to be correct?

A state must contain **all information from the history that can affect future legal choices or future cost**. It should not contain irrelevant history.

Examples:
- In 0/1 knapsack, `(index, remainingCapacity)` is enough because previous choices are encoded by the index and remaining capacity.
- In stock DP, whether a share is currently held and how many transactions remain affects future decisions.
- In digit DP, prefix position, tightness and any digit constraints (e.g. previous digit or used-digit mask) may be required.
- In tree DP, the state may need to encode whether the parent edge is used or what contribution is passed to the parent.

### 7.5 Top-down vs bottom-up

| Aspect | Top-down (memoization) | Bottom-up (tabulation) |
|---|---|---|
| Starting point | Original query state | Smallest / dependency-free states |
| Evaluation | Recursive, often only reachable states | Explicit order, often all states |
| Strength | Natural translation of recurrence | Predictable stack and iteration |
| Weakness | Recursion overhead / stack depth | Wrong order can read uncomputed states |
| Best use | State relation is easier to express recursively | Need speed, memory layout or iterative control |

### 7.6 State graph and evaluation order

View each DP state as a vertex. Draw an edge `u -> v` if `v` depends on `u`. If the dependency graph is acyclic, a topological ordering gives a valid evaluation order. A loop over indices is merely one common topological order.

If dependencies include cycles, ordinary DAG-style tabulation may not apply directly; the problem may require a fixed-point method, shortest-path algorithm, game-state reasoning or a different formulation.

### 7.7 Complexity and memory

\[
\text{DP time} = \#\text{reachable states}\times
\text{work per state's transitions}
\]

For a DP with `n × W` states and `O(W)` transitions per state, time may be `O(nW²)` rather than `O(nW)`. Count the transition loop, not just the table dimensions.

**Memory optimization is valid only when discarded states are never needed again.** Before using rolling arrays:
- Identify exactly which previous layers are read.
- Preserve the layer order.
- In 0/1 knapsack, iterate capacity downward so an item is not reused.
- In unbounded knapsack, iterate in the direction that permits reuse.
- Do not overwrite a value before all transitions that need its old value have executed.

### 7.8 Solution reconstruction

To recover an actual choice, not just its value:
- Store a predecessor / parent decision for each state; or
- Recompute which transition achieved the optimal value; or
- Maintain a compact choice bit when the state table permits it.

A space-optimized DP may lose the history required for reconstruction. If reconstruction is part of the output, design for it from the start.

---

### 7.9 Worked derivations: from statement to state

These examples demonstrate different routes to a DP formulation. Do not skip the brute-force definition just because the final code is iterative.

#### Example A — AtCoder Vacation: a choice today changes tomorrow's options

**Statement model:** There are `n` days and three activities. Each activity has a reward for each day. You cannot choose the same activity on two consecutive days. Maximise total reward.

**1. Decisions.** On day `i`, choose activity `0`, `1` or `2`, excluding yesterday's activity.

**2. Brute-force state.** `f(day, previous)` returns the maximum reward from `day` onward when yesterday's activity was `previous`. Use `previous = 3` as the initial sentinel.

\[
f(i,p)=\max_{a\in\{0,1,2\},\,a\ne p}
\left(reward[i][a]+f(i+1,a)\right)
\]
Base: \(f(n,p)=0\).

The raw search explores up to `3 × 2^(n-1)` schedules (after the first choice, at most two choices remain each day).

**3. Repeated states.** There are only `n × 4` pairs `(day, previous)`. Many different earlier schedules end at the same pair.

**4. Memoized DP.** Cache `f(day, previous)`. There are `O(n)` states and at most three choices per state: `O(n)` time and `O(n)` memo/stack space.

**5. Tabulation.** Let `dp[i][a]` be the maximum reward after completing day `i` with activity `a`. Then:
\[
dp[i][a]=reward[i][a]+\max_{b\ne a}dp[i-1][b]
\]
Initialise the first day with its three rewards. For each later day, calculate all three activity states from the previous row.

**6. Space optimisation.** Only the previous day's three values are needed, so two arrays of length three (or carefully updated scalars) are sufficient: `O(1)` space.

**7. What to notice.** The state is not just `day`: the previous activity is future-relevant. Omitting it makes the recurrence incorrectly allow consecutive identical activities.

Problem: [AtCoder DP C — Vacation](https://atcoder.jp/contests/dp/tasks/dp_c).

#### Example B — CSES Book Shop: 0/1 knapsack and loop direction

**Statement model:** Each book has a price and a page count. You have a budget `x`, and each book can be bought at most once. Maximise total pages.

**1. Decisions.** For each book, skip it or take it if its price fits.

**2. Brute-force recurrence.** `f(i, budget)` is the maximum pages obtainable from books `i...n-1` with remaining budget:
\[
f(i,b)=\max\left(f(i+1,b),\ pages_i+f(i+1,b-price_i)\right)
\]
The take branch is allowed only when `price_i ≤ b`. Base: `f(n,b)=0`.

**3. State count.** There are `n(x+1)` possible `(i,b)` states. Each has at most two transitions. Memoization gives `O(nx)` time and `O(nx)` memory.

**4. Bottom-up.** `dp[i][b]` means maximum pages using the first `i` books with budget at most `b`. Each row depends only on the previous row.

**5. One-dimensional compression.** Because each book is usable once, process budget from `x` down to `price_i`:
```cpp
vector<int> dp(x + 1, 0);
for (int i = 0; i < n; ++i) {
    for (int b = x; b >= price[i]; --b) {
        dp[b] = max(dp[b], dp[b - price[i]] + pages[i]);
    }
}
```
Descending order ensures the source `dp[b-price[i]]` still represents the previous book layer. Ascending order could reuse the same book repeatedly and would change the problem into unbounded knapsack.

Problem: [CSES Book Shop](https://cses.fi/problemset/task/1158).

#### Example C — CSES Projects: scheduling story, binary search + DP

**Statement model:** Each project has a start day, end day and reward. Select a compatible subset of projects with maximum total reward. Projects cannot overlap.

**1. Sort.** Sort projects by ending day. Let `dp[i]` be the maximum reward using the first `i` projects in this order.

**2. Decisions.** For project `i`, either skip it or take it. If taken, add its reward to the best compatible prefix.

**3. Find predecessor.** Let `p(i)` be the number of earlier projects whose end day is strictly less than the current project's start day. Since end days are sorted, find `p(i)` with binary search.

**4. Transition.**
\[
dp[i]=\max(dp[i-1], reward_i+dp[p(i)])
\]
Base: `dp[0]=0`.

**5. Complexity.** Sorting is `O(n log n)`. Each predecessor search costs `O(log n)`, each DP transition is `O(1)`: total `O(n log n)` time and `O(n)` memory.

**6. What to notice.** The problem is phrased as project scheduling, but after sorting, the state is a prefix. Binary search finds the only earlier state needed by the take transition.

Problem: [CSES Projects](https://cses.fi/problemset/task/1140).

#### Example D — CSES Counting Numbers: digit DP from a range-counting statement

**Statement model:** Count integers in `[L,R]` whose adjacent decimal digits are different.

**1. Convert range counting.** Define `F(N)` = number of valid integers from `0` through `N`. The requested answer is `F(R)-F(L-1)`.

**2. State.** A left-to-right digit DP needs:
- `pos`: digit index;
- `tight`: whether the chosen prefix is still equal to the bound prefix;
- `started`: whether a non-leading-zero digit has appeared;
- `last`: previous real digit, or a sentinel when no digit has started.

**3. Transition.** Choose each digit from `0` to the allowed upper bound. If the number has started and the new digit equals `last`, reject that choice. If it is still a leading zero, do not treat it as an adjacent real digit.

**4. Base.** When `pos` reaches the number of digits, return one for the constructed number (including zero under the chosen representation convention).

**5. Complexity.** There are at most `digits × 2 × 2 × 11` states and at most 10 digit choices per state: linear in the number of digits with a small constant.

**6. Common error.** Treating leading zeroes as actual digits incorrectly rejects or accepts numbers. The `started` state exists to separate padding from the represented number.

Problem: [CSES Counting Numbers](https://cses.fi/problemset/task/2220).

#### Example E — Tree rerooting: one postorder DP is not enough

Suppose the goal is the sum of distances from every vertex to all other vertices.

**1. First root the tree arbitrarily.** Compute `size[u]`, the size of each subtree, and `dp[u]`, the sum of distances from `u` to nodes in its subtree.

**2. Postorder transition.** For each child `v` of `u`, every node in `v`'s subtree is one edge farther from `u` than from `v`, so its contribution is `dp[v] + size[v]`.

**3. Compute the answer for the initial root.** Add contributions from its children.

**4. Reroot across an edge `u -> v`.** When moving root from `u` to `v`, the `size[v]` vertices in `v`'s side become one step closer, while the other `n-size[v]` vertices become one step farther:
\[
ans[v]=ans[u]-size[v]+(n-size[v])
       =ans[u]+n-2\,size[v]
\]

**5. Complexity.** One postorder traversal and one reroot traversal: `O(n)` time and `O(n)` memory.

**6. What to notice.** The second traversal is not a fresh DP from scratch. It reuses the parent answer and the child subtree size to transfer the root.

Problem: [CSES Tree Distances II](https://cses.fi/problemset/task/1133).

## 8. Classical and intermediate DP patterns

For every pattern below, practise defining the state, deriving transitions, proving base cases, deciding the traversal order, counting transition work and identifying implementation hazards.

| Pattern | Typical state | Typical transition | Evaluation order | Common mistake |
|---|---|---|---|---|
| Fibonacci / linear DP | `dp[i]` | Combine a fixed number of prior states | Increasing `i` | Forgetting the smallest `n` cases |
| Climbing stairs | `dp[i]` = ways to reach step `i` | Sum ways from allowed previous steps | Increasing `i` | Treating ways and minimum cost as same DP |
| House Robber | `dp[i]` or `(i, canTake)` | Take current + `i-2`, or skip to `i-1` | Increasing `i` | Taking adjacent elements |
| Min/max cost | `dp[i]` = best cost to reach position | Min/max over predecessor positions | Dependency order | Confusing cost paid on entry vs exit |
| Grid paths | `dp[r][c]` | Sum / min from legal predecessor cells | Row/column topological order | Reading obstacle states or invalid boundaries |
| Triangle / falling path | `dp[r][c]` | Best of allowed parent cells | Top to bottom or bottom-up | Wrong column bounds |
| Multi-direction grid | State includes position + extra resource | Transitions across directions / remaining resource | Often layered by resource or DAG | Assuming simple row-major order is valid |
| 0/1 knapsack | `dp[i][w]` or `dp[w]` | Skip item / take once | Items, capacity descending when compressed | Ascending capacity accidentally allows reuse |
| Unbounded knapsack | `dp[w]` | Reuse current item | Capacity ascending in common 1D form | Using 0/1 iteration direction |
| Subset sum / partition | `dp[i][sum]` or `dp[sum]` | Reachability after choosing/skipping values | Descending sum for 0/1 compression | Incorrectly reusing an item |
| Count subsets / target sum | Count per sum | Add counts from valid predecessor sums | Depends on 0/1 semantics | Double-counting or mishandling zero |
| Coin change | Minimum coins / ways by amount | Min or sum over coin choices | Loop nesting defines combinations vs permutations | Swapping loops changes what is counted |
| Rod cutting | `dp[length]` | Try each first piece length | Increasing length | Missing piece price / invalid split |
| LIS | `dp[i]` ending at `i` | Extend earlier smaller elements | Increasing index | Confusing O(n²) DP with O(n log n) tails method |
| LCS | `dp[i][j]` for prefixes | Match endpoints or discard one endpoint | Increasing both prefixes | Mixing prefix indices and character indices |
| Longest common substring | `dp[i][j]` ending at both positions | If equal, `1 + diagonal`, otherwise zero | Increasing prefixes | Using LCS transition for substring |
| Edit distance | `dp[i][j]` prefixes | Insert, delete, replace, or match | Increasing prefixes | Incorrect empty-prefix bases |
| Palindromic subsequence | Interval / prefix-suffix state | Equal endpoints plus interior, else best side | By increasing interval length | Wrong interval boundaries |
| Stock state machine | `(day, holding, transactions, cooldown)` | Buy, sell, rest | Increasing day or reverse day | Allowing forbidden same-day transitions |
| Interval DP | `dp[l][r]` | Choose a split / first operation `k` | Increasing interval length | Starting loop in an order that lacks subintervals |
| Matrix chain | `dp[l][r]` | Try final split `k` | Short intervals to long intervals | Wrong multiplication dimension |
| Burst balloons | `dp[l][r]` | Choose the last balloon in interval | Increasing interval length | Choosing first instead of last without adapting boundaries |
| Boolean parenthesization | interval + truth value | Combine left/right truth counts for each operator | Increasing interval length | Forgetting operator truth table / modulo |
| Palindrome partitioning | `dp[i]` / prefix ending at `i` | Try each palindromic suffix | Increasing prefix length | Rechecking palindromes expensively |

### 8.1 Knapsack loop-direction proof

For 0/1 knapsack with one-dimensional capacity DP:

```cpp
for (int x : weights) {
    for (int cap = W; cap >= x; --cap) {
        dp[cap] = max(dp[cap], dp[cap - x] + value[x]);
    }
}
```
Descending capacity means `dp[cap-x]` still belongs to the previous item layer. Each item is used at most once.

For unbounded knapsack, an ascending capacity loop allows the current item to contribute multiple times:

```cpp
for (int x : weights) {
    for (int cap = x; cap <= W; ++cap) {
        dp[cap] = max(dp[cap], dp[cap - x] + value[x]);
    }
}
```

### 8.2 Important distinctions to internalise

- **Subsequence vs substring:** subsequence may skip characters; substring must be contiguous.
- **LCS vs longest common substring:** LCS uses max of top/left when characters differ; common substring resets to zero.
- **Minimum coins vs number of ways:** `min` and `sum` are different algebraic operations.
- **Combination count vs permutation count:** loop nesting determines whether order is counted.
- **0/1 vs unbounded:** one item may be selected once vs repeatedly.
- **Value DP vs weight DP:** when capacity is huge but total value is small, use `dp[value] = minimum weight`.
- **Interval DP:** define the meaning of both endpoints and whether they are included.
- **Stock DP:** encode holding status and transaction/cooldown constraints explicitly.

### 8.2A Base cases and complexity reference by DP family

Use this as a checklist, not a substitute for deriving the state from the problem statement. `n`, `W`, `S`, `V`, `E`, and `d` denote the relevant input dimensions.

| DP family | Typical base case(s) | Common transition / order | Typical time | Typical space |
|---|---|---|---:|---:|
| Fibonacci / linear | Smallest indices explicitly defined | Increasing index; use previous fixed states | `O(n)` | `O(n)` or `O(1)` |
| Climbing stairs | `ways[0]=1`; invalid negative positions contribute 0 | Increasing step | `O(n·k)` for `k` allowed jumps | `O(n)` or `O(k)` |
| House Robber / take-skip | Empty prefix = 0; one item handled directly | `max(skip previous, take + i-2)` | `O(n)` | `O(n)` or `O(1)` |
| Minimum / maximum cost | Start state's cost = 0; unreachable states = `INF` | Relax legal predecessor transitions | `O(n·k)` | `O(n)`; sometimes rolling |
| Grid paths / grid cost | Start cell initialised; out-of-grid / blocked states invalid | Row-major if dependencies are up/left; otherwise find a valid order | `O(RC)` for local moves | `O(RC)` or `O(C)` |
| Triangle / falling path | First row or last row initialised depending on direction | Process rows in dependency order | `O(RC)` | `O(RC)` or `O(C)` |
| Multi-agent / multi-direction grid | Starting positions and resource budget defined | State often includes two columns/positions; process rows | Usually `O(R·C²)` for two agents | `O(C²)` with rolling rows |
| 0/1 knapsack | Zero items gives value 0 for all capacities | Item layer; descending capacity if compressed | `O(nW)` | `O(nW)` or `O(W)` |
| Unbounded knapsack | Capacity 0 = 0 (or one way, by problem) | Increasing capacity permits reuse | `O(nW)` | `O(W)` |
| Subset sum / partition | Sum 0 reachable; no items only reach sum 0 | Items one by one; descending sum for 0/1 | `O(nS)` | `O(S)` |
| Count subsets / target sum | Empty subset count = 1; carefully handle zero-valued items | Add counts from both choices | `O(nS)` | `O(S)` |
| Coin change — minimum | Amount 0 uses zero coins; others start at `INF` | Relax each coin / amount | `O(nA)` | `O(A)` |
| Coin change — count | Amount 0 has one empty construction | Coin outer loop for combinations; amount outer loop for ordered sequences | `O(nA)` | `O(A)` |
| Rod cutting | Length 0 has value 0 | Try each first cut length | `O(n²)` | `O(n)` |
| LIS (quadratic) | Every element alone has length 1 | For each `i`, inspect earlier smaller elements | `O(n²)` | `O(n)` |
| LIS (tails) | Empty tails array | Binary-search insertion position | `O(n log n)` | `O(n)` |
| LCS | Empty prefix against any prefix has length 0 | Increase both prefix lengths | `O(nm)` | `O(nm)` or `O(min(n,m))` for length only |
| Longest common substring | Empty prefix rows/columns = 0 | Equal characters use diagonal + 1; otherwise 0 | `O(nm)` | `O(nm)` or `O(min(n,m))` |
| Edit distance | `dp[i][0]=i`, `dp[0][j]=j` | Insert/delete/replace or match, increasing prefixes | `O(nm)` | `O(nm)` or `O(min(n,m))` |
| Palindromic subsequence | Single-character interval has length 1 | Increasing interval length | `O(n²)` | `O(n²)`; sometimes `O(n)` |
| Stock state machine | No stock / no transaction state at day `n` has neutral value | Day order, each holding/transaction state from next day or prior day | `O(n·k)` for `k` transactions | `O(nk)` or `O(k)` |
| Interval DP | Empty interval = 0 (or singleton-specific base) | Increasing interval length; try split / first / last operation | Often `O(n³)` | `O(n²)` |
| Matrix chain multiplication | One matrix needs 0 multiplications | Increase interval length; try every split | `O(n³)` | `O(n²)` |
| Burst balloons | Empty interval padded by boundary 1s | Choose the last balloon in an interval | `O(n³)` | `O(n²)` |
| Boolean parenthesization | Single symbol has one true/false outcome | Split at each operator; combine truth counts | `O(n³)` | `O(n²)` |
| Palindrome partitioning | Empty prefix needs 0 cuts / 0 pieces | Precompute palindrome intervals, then extend prefix | `O(n²)` after preprocessing | `O(n²)` or `O(n)` plus palindrome table |

**Sentinel discipline:** use a value such as `INF` only when arithmetic with it is safe. Before adding a cost to `INF`, check reachability or choose a sufficiently bounded sentinel. For counts, initialise to zero and apply modulo at the required points.

### 8.3 Classical and intermediate DP practice bank — 124 problems

| No. | Problem | Platform | Level | Link | Concept tested | Why solve it |
|---:|---|---|:---:|---|---|---|
| 1 | Climbing Stairs (70) | LeetCode | L1 | [Open](https://leetcode.com/problems/climbing-stairs/) | Fibonacci recurrence | Derive state from the final step. |
| 2 | Fibonacci Number (509) | LeetCode | L1 | [Open](https://leetcode.com/problems/fibonacci-number/) | overlapping subproblems | Use as a minimal memoization example. |
| 3 | Tribonacci Number (1137) | LeetCode | L1 | [Open](https://leetcode.com/problems/n-th-tribonacci-number/) | 3-predecessor recurrence | Count dependencies and optimize memory. |
| 4 | Min Cost Climbing Stairs (746) | LeetCode | L2 | [Open](https://leetcode.com/problems/min-cost-climbing-stairs/) | minimum-cost linear DP | Choose the last one- or two-step move. |
| 5 | House Robber (198) | LeetCode | L2 | [Open](https://leetcode.com/problems/house-robber/) | take/skip DP | Translate adjacent conflicts into a recurrence. |
| 6 | House Robber II (213) | LeetCode | L3 | [Open](https://leetcode.com/problems/house-robber-ii/) | circular DP decomposition | Break the cycle into two linear cases. |
| 7 | Delete and Earn (740) | LeetCode | L3 | [Open](https://leetcode.com/problems/delete-and-earn/) | value compression and take/skip | Transform arbitrary values into neighboring conflicts. |
| 8 | Minimum Cost For Tickets (983) | LeetCode | L3 | [Open](https://leetcode.com/problems/minimum-cost-for-tickets/) | next-event DP | Jump to the next uncovered day. |
| 9 | Solving Questions With Brainpower (2140) | LeetCode | L3 | [Open](https://leetcode.com/problems/solving-questions-with-brainpower/) | take/skip with jump | Model decisions that skip future indices. |
| 10 | Decode Ways (91) | LeetCode | L3 | [Open](https://leetcode.com/problems/decode-ways/) | counting transitions | Handle invalid one- and two-character decodings. |
| 11 | Perfect Squares (279) | LeetCode | L3 | [Open](https://leetcode.com/problems/perfect-squares/) | unbounded minimum count | Relate coin change to number decomposition. |
| 12 | Integer Break (343) | LeetCode | L3 | [Open](https://leetcode.com/problems/integer-break/) | partition optimization | Try the first cut and solve the remainder. |
| 13 | Divisor Game (1025) | LeetCode | L2 | [Open](https://leetcode.com/problems/divisor-game/) | winning / losing states | Introduce game-state reachability. |
| 14 | Domino and Tromino Tiling (790) | LeetCode | L4 | [Open](https://leetcode.com/problems/domino-and-tromino-tiling/) | tiling recurrence | Derive states for a partial frontier. |
| 15 | Dice Combinations | CSES | L2 | [Open](https://cses.fi/problemset/task/1633/) | counting compositions | Count by the final die face. |
| 16 | Removing Digits | CSES | L2 | [Open](https://cses.fi/problemset/task/1637/) | digit-based shortest steps | Minimize reductions to zero. |
| 17 | Boredom (455A) | Codeforces | L3 | [Open](https://codeforces.com/problemset/problem/455/A) | frequency compression / take-skip | Recognize a disguised House Robber recurrence. |
| 18 | Flowers (474D) | Codeforces | L3 | [Open](https://codeforces.com/problemset/problem/474/D) | counting recurrence and prefix sums | Answer many interval queries over a linear DP. |
| 19 | Unique Paths (62) | LeetCode | L1 | [Open](https://leetcode.com/problems/unique-paths/) | 2D grid counting | Derive transitions from top and left. |
| 20 | Unique Paths II (63) | LeetCode | L2 | [Open](https://leetcode.com/problems/unique-paths-ii/) | obstacle grid DP | Handle blocked cells as impossible states. |
| 21 | Minimum Path Sum (64) | LeetCode | L2 | [Open](https://leetcode.com/problems/minimum-path-sum/) | grid minimization | Change counting into minimum-cost aggregation. |
| 22 | Triangle (120) | LeetCode | L3 | [Open](https://leetcode.com/problems/triangle/) | variable-width grid | Choose top-down or bottom-up orientation. |
| 23 | Minimum Falling Path Sum (931) | LeetCode | L3 | [Open](https://leetcode.com/problems/minimum-falling-path-sum/) | three-predecessor grid | Handle boundary transitions correctly. |
| 24 | Minimum Falling Path Sum II (1289) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-falling-path-sum-ii/) | exclude-same-column transition | Optimize a naive cubic transition. |
| 25 | Maximal Square (221) | LeetCode | L3 | [Open](https://leetcode.com/problems/maximal-square/) | 2D local geometry | Use three neighbors to grow a square. |
| 26 | Maximal Rectangle (85) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximal-rectangle/) | grid plus monotonic stack | Connect row processing to histogram optimization. |
| 27 | Out of Boundary Paths (576) | LeetCode | L4 | [Open](https://leetcode.com/problems/out-of-boundary-paths/) | move-count dimension | Add time/moves to the grid state. |
| 28 | Dungeon Game (174) | LeetCode | L4 | [Open](https://leetcode.com/problems/dungeon-game/) | reverse dependency | Compute minimum resource needed before entering a cell. |
| 29 | Grid Paths (CSES) | CSES | L2 | [Open](https://cses.fi/problemset/task/1638/) | obstacle grid counting | Practice tabulation and modulo. |
| 30 | Grid 1 (AtCoder DP H) | AtCoder | L2 | [Open](https://atcoder.jp/contests/dp/tasks/dp_h) | grid path counting | Compare recursive and iterative forms. |
| 31 | Vacation (AtCoder DP C) | AtCoder | L3 | [Open](https://atcoder.jp/contests/dp/tasks/dp_c) | multi-choice day state | Model forbidden consecutive choices. |
| 32 | Cherry Pickup II (1463) | LeetCode | L5 | [Open](https://leetcode.com/problems/cherry-pickup-ii/) | two-agent synchronized grid | Use both agents' columns as state dimensions. |
| 33 | Knapsack 1 (AtCoder DP D) | AtCoder | L3 | [Open](https://atcoder.jp/contests/dp/tasks/dp_d) | 0/1 knapsack | Derive take/skip and descending iteration. |
| 34 | Knapsack 2 (AtCoder DP E) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_e) | value-indexed knapsack | Change the DP dimension when capacity is too large. |
| 35 | Book Shop | CSES | L3 | [Open](https://cses.fi/problemset/task/1158/) | 0/1 knapsack | Implement capacity DP and reconstruct chosen books. |
| 36 | Money Sums | CSES | L3 | [Open](https://cses.fi/problemset/task/1745/) | subset sum reachability | Track reachable sums using boolean DP. |
| 37 | Two Sets II | CSES | L4 | [Open](https://cses.fi/problemset/task/1093/) | counting subsets and symmetry | Avoid double-counting complementary partitions. |
| 38 | Partition Equal Subset Sum (416) | LeetCode | L3 | [Open](https://leetcode.com/problems/partition-equal-subset-sum/) | subset sum decision | Reduce equal partition to a target sum. |
| 39 | Target Sum (494) | LeetCode | L4 | [Open](https://leetcode.com/problems/target-sum/) | sign assignment to subset sum | Derive the algebraic reduction. |
| 40 | Last Stone Weight II (1049) | LeetCode | L4 | [Open](https://leetcode.com/problems/last-stone-weight-ii/) | balanced subset partition | Minimize difference between two subset sums. |
| 41 | Ones and Zeroes (474) | LeetCode | L4 | [Open](https://leetcode.com/problems/ones-and-zeroes/) | two-capacity 0/1 knapsack | Use two resource dimensions and reverse iteration. |
| 42 | Number of Dice Rolls With Target Sum (1155) | LeetCode | L3 | [Open](https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/) | bounded choices and counting | Count ways over dice and remaining sum. |
| 43 | Profitable Schemes (879) | LeetCode | L5 | [Open](https://leetcode.com/problems/profitable-schemes/) | multi-dimensional count DP | Cap the profit dimension. |
| 44 | Tallest Billboard (956) | LeetCode | L5 | [Open](https://leetcode.com/problems/tallest-billboard/) | difference-state DP | Track difference between two subset sums. |
| 45 | Coin Combinations I | CSES | L3 | [Open](https://cses.fi/problemset/task/1635/) | ordered coin sequences | Understand why loop order counts permutations. |
| 46 | Coin Combinations II | CSES | L3 | [Open](https://cses.fi/problemset/task/1636/) | unordered coin combinations | Understand why coin-outer iteration removes order duplicates. |
| 47 | Minimizing Coins | CSES | L2 | [Open](https://cses.fi/problemset/task/1634/) | unbounded minimum count | Distinguish 0/1 from unlimited reuse. |
| 48 | Coin Change (322) | LeetCode | L3 | [Open](https://leetcode.com/problems/coin-change/) | unbounded minimum count | Minimize over the last coin choice. |
| 49 | Coin Change II (518) | LeetCode | L3 | [Open](https://leetcode.com/problems/coin-change-ii/) | unbounded counting | Separate combinations from permutations. |
| 50 | Combination Sum IV (377) | LeetCode | L4 | [Open](https://leetcode.com/problems/combination-sum-iv/) | ordered compositions | Compare transition order with Coin Change II. |
| 51 | Rod Cutting | GeeksforGeeks | L4 | [Open](https://www.geeksforgeeks.org/problems/rod-cutting0840/1) | unbounded value maximization | Choose a cut length that may be reused. |
| 52 | Number of Ways to Earn Points (2585) | LeetCode | L5 | [Open](https://leetcode.com/problems/number-of-ways-to-earn-points/) | bounded knapsack counting | Model a limited number of each question type. |
| 53 | Longest Increasing Subsequence (300) | LeetCode | L2 | [Open](https://leetcode.com/problems/longest-increasing-subsequence/) | O(n²) ending-at-i DP | Define the last element of the subsequence. |
| 54 | Number of LIS (673) | LeetCode | L4 | [Open](https://leetcode.com/problems/number-of-longest-increasing-subsequence/) | length and count | Maintain best length and number of ways. |
| 55 | Maximum Length of Pair Chain (646) | LeetCode | L3 | [Open](https://leetcode.com/problems/maximum-length-of-pair-chain/) | LIS-like DP / greedy contrast | Compare quadratic DP with sorting and greedy. |
| 56 | Longest Arithmetic Subsequence (1027) | LeetCode | L4 | [Open](https://leetcode.com/problems/longest-arithmetic-subsequence/) | difference-indexed state | Add a difference dimension. |
| 57 | Arithmetic Subsequence of Given Difference (1218) | LeetCode | L3 | [Open](https://leetcode.com/problems/longest-arithmetic-subsequence-of-given-difference/) | hash-map optimized DP | Use value-indexed state for expected linear time. |
| 58 | Russian Doll Envelopes (354) | LeetCode | L4 | [Open](https://leetcode.com/problems/russian-doll-envelopes/) | sorting plus LIS | Handle equal first dimensions carefully. |
| 59 | Minimum Removals to Make Mountain Array (1671) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-number-of-removals-to-make-mountain-array/) | LIS from both directions | Combine prefix and suffix sequence states. |
| 60 | Minimum Operations to Make a Subsequence (1713) | LeetCode | L5 | [Open](https://leetcode.com/problems/minimum-operations-to-make-a-subsequence/) | position map plus LIS | Reduce a constrained LCS to LIS. |
| 61 | Best Team With No Conflicts (1626) | LeetCode | L4 | [Open](https://leetcode.com/problems/best-team-with-no-conflicts/) | weighted LIS | Use a weighted subsequence state. |
| 62 | Longest String Chain (1048) | LeetCode | L3 | [Open](https://leetcode.com/problems/longest-string-chain/) | predecessor relation DP | Build transitions by one-character deletion. |
| 63 | Longest Increasing Path in a Matrix (329) | LeetCode | L5 | [Open](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | DAG DP on a grid | Recognize strictly increasing edges form a DAG. |
| 64 | Increasing Subsequence | CSES | L3 | [Open](https://cses.fi/problemset/task/1145/) | LIS with binary search | Move from O(n²) to O(n log n). |
| 65 | Longest Common Subsequence (1143) | LeetCode | L3 | [Open](https://leetcode.com/problems/longest-common-subsequence/) | 2D string DP | Define prefixes and match/mismatch transitions. |
| 66 | Edit Distance (72) | LeetCode | L3 | [Open](https://leetcode.com/problems/edit-distance/) | insert/delete/replace | Interpret each operation as a final transition. |
| 67 | Delete Operation for Two Strings (583) | LeetCode | L3 | [Open](https://leetcode.com/problems/delete-operation-for-two-strings/) | LCS transformation | Reduce deletions to LCS length. |
| 68 | Minimum ASCII Delete Sum (712) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/) | weighted LCS | Change objective from count to character cost. |
| 69 | Shortest Common Supersequence (1092) | LeetCode | L4 | [Open](https://leetcode.com/problems/shortest-common-supersequence/) | LCS reconstruction | Merge strings while preserving both subsequences. |
| 70 | Distinct Subsequences (115) | LeetCode | L4 | [Open](https://leetcode.com/problems/distinct-subsequences/) | counting subsequence embeddings | Distinguish choosing a source char from skipping. |
| 71 | Longest Palindromic Subsequence (516) | LeetCode | L3 | [Open](https://leetcode.com/problems/longest-palindromic-subsequence/) | interval/string DP | Match endpoints or discard one endpoint. |
| 72 | Interleaving String (97) | LeetCode | L4 | [Open](https://leetcode.com/problems/interleaving-string/) | two-source prefix DP | Track consumed prefixes of both sources. |
| 73 | Regular Expression Matching (10) | LeetCode | L5 | [Open](https://leetcode.com/problems/regular-expression-matching/) | pattern matching DP | Model star repetition as a state transition. |
| 74 | Wildcard Matching (44) | LeetCode | L4 | [Open](https://leetcode.com/problems/wildcard-matching/) | pattern matching DP | Handle '*' as zero or more characters. |
| 75 | Word Break (139) | LeetCode | L3 | [Open](https://leetcode.com/problems/word-break/) | prefix segmentation | Use reachable prefixes and dictionary transitions. |
| 76 | Palindrome Partitioning II (132) | LeetCode | L4 | [Open](https://leetcode.com/problems/palindrome-partitioning-ii/) | minimum cuts and palindrome precompute | Separate palindrome recognition from partition DP. |
| 77 | Minimum Insertions to Make Palindrome (1312) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) | LPS transformation | Relate insertions to longest palindromic subsequence. |
| 78 | Uncrossed Lines (1035) | LeetCode | L3 | [Open](https://leetcode.com/problems/uncrossed-lines/) | LCS interpretation | Recognize a sequence problem disguised as geometry. |
| 79 | Palindromic Substrings (647) | LeetCode | L2 | [Open](https://leetcode.com/problems/palindromic-substrings/) | center expansion / interval | Compare DP against a simpler two-pointer method. |
| 80 | Scramble String (87) | LeetCode | L5 | [Open](https://leetcode.com/problems/scramble-string/) | 3D interval DP | Use two string intervals and a split point. |
| 81 | Ways to Form a Target String (1639) | LeetCode | L5 | [Open](https://leetcode.com/problems/number-of-ways-to-form-a-target-string-given-a-dictionary/) | column-wise counting DP | Aggregate character frequencies before transition. |
| 82 | Best Time to Buy and Sell Stock (121) | LeetCode | L1 | [Open](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | one transaction and prefix minimum | Start with a one-pass baseline. |
| 83 | Stock II (122) | LeetCode | L2 | [Open](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | unlimited transactions | Track holding and not-holding states. |
| 84 | Stock III (123) | LeetCode | L4 | [Open](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | at most two transactions | Add transaction count to the state. |
| 85 | Stock IV (188) | LeetCode | L5 | [Open](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) | k transaction DP | Generalize the transaction dimension. |
| 86 | Stock with Cooldown (309) | LeetCode | L4 | [Open](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | delayed state transition | Model cooldown explicitly. |
| 87 | Stock with Transaction Fee (714) | LeetCode | L3 | [Open](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) | holding state plus fee | Choose where the fee is charged consistently. |
| 88 | Maximum Alternating Subsequence Sum (1911) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximum-alternating-subsequence-sum/) | two-state subsequence DP | Maintain even/odd selection parity. |
| 89 | Maximum Subarray Sum with One Deletion (1186) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximum-subarray-sum-with-one-deletion/) | ending-here states | Separate zero-deletion and one-deletion cases. |
| 90 | Burst Balloons (312) | LeetCode | L5 | [Open](https://leetcode.com/problems/burst-balloons/) | interval DP; last action | Choose the last balloon burst in an interval. |
| 91 | Minimum Score Triangulation (1039) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-score-triangulation-of-polygon/) | interval splitting | Fix a triangle vertex and split the polygon. |
| 92 | Minimum Cost to Cut a Stick (1547) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/) | cut-order interval DP | Choose the first cut in an interval. |
| 93 | Minimum Cost to Merge Stones (1000) | LeetCode | L5 | [Open](https://leetcode.com/problems/minimum-cost-to-merge-stones/) | interval DP and feasibility | Include pile-count constraints in the state. |
| 94 | Strange Printer (664) | LeetCode | L5 | [Open](https://leetcode.com/problems/strange-printer/) | interval DP | Exploit matching endpoints to merge operations. |
| 95 | Guess Number Higher or Lower II (375) | LeetCode | L4 | [Open](https://leetcode.com/problems/guess-number-higher-or-lower-ii/) | minimax interval DP | Minimize worst-case cost over pivots. |
| 96 | Predict the Winner (486) | LeetCode | L3 | [Open](https://leetcode.com/problems/predict-the-winner/) | two-player interval DP | Use score difference rather than two scores. |
| 97 | Stone Game (877) | LeetCode | L3 | [Open](https://leetcode.com/problems/stone-game/) | optimal play on intervals | Derive minimax and compare with parity insight. |
| 98 | Maximum Score from Performing Multiplication (1770) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximum-score-from-performing-multiplication-operations/) | two-end choice DP | Infer consumed endpoints from the operation index. |
| 99 | Remove Boxes (546) | LeetCode | L5 | [Open](https://leetcode.com/problems/remove-boxes/) | 3D interval DP | Carry the count of matching boxes as extra state. |
| 100 | Minimum Cost Tree From Leaf Values (1130) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-cost-tree-from-leaf-values/) | interval DP vs greedy | Compare cubic DP with a monotonic stack. |
| 101 | Removal Game | CSES | L4 | [Open](https://cses.fi/problemset/task/1097/) | two-player interval DP | Use score differences for alternating turns. |
| 102 | Frog 1 (AtCoder DP A) | AtCoder | L1 | [Open](https://atcoder.jp/contests/dp/tasks/dp_a) | 1D min-cost | Write recursive, memoized and tabulated solutions. |
| 103 | Frog 2 (AtCoder DP B) | AtCoder | L2 | [Open](https://atcoder.jp/contests/dp/tasks/dp_b) | bounded jump transition | Generalize predecessor window and O(NK) work. |
| 104 | Longest Path (AtCoder DP G) | AtCoder | L3 | [Open](https://atcoder.jp/contests/dp/tasks/dp_g) | DAG longest path | Use topological order or memoized DFS. |
| 105 | Coins (AtCoder DP I) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_i) | probability DP | Combine independent outcomes. |
| 106 | Stones (AtCoder DP K) | AtCoder | L3 | [Open](https://atcoder.jp/contests/dp/tasks/dp_k) | win/lose game DP | Reach losing states from legal moves. |
| 107 | Deque (AtCoder DP L) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_l) | interval game DP | Use score difference under optimal play. |
| 108 | Candies (AtCoder DP M) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_m) | bounded knapsack counting | Use prefix sums or sliding window to speed transitions. |
| 109 | Array Description | CSES | L3 | [Open](https://cses.fi/problemset/task/1746/) | adjacent-value DP | Track previous values and fixed entries. |
| 110 | Counting Towers | CSES | L4 | [Open](https://cses.fi/problemset/task/2413/) | small-state recurrence; huge N | Precompute a finite-state recurrence for many queries. |
| 111 | Rectangle Cutting | CSES | L4 | [Open](https://cses.fi/problemset/task/1744/) | 2D partition DP | Try all horizontal and vertical first cuts. |
| 112 | Projects | CSES | L4 | [Open](https://cses.fi/problemset/task/1140/) | weighted interval scheduling | Combine sorting, binary search and 1D DP. |
| 113 | Elevator Rides | CSES | L5 | [Open](https://cses.fi/problemset/task/1653/) | bitmask DP | Store minimum rides and current load per subset. |
| 114 | Caesar's Legions (118D) | Codeforces | L4 | [Open](https://codeforces.com/problemset/problem/118/D) | bounded-run counting | Add last type and current run length to the state. |
| 115 | Hard Problem (706C) | Codeforces | L4 | [Open](https://codeforces.com/problemset/problem/706/C) | two-state string DP | Track whether each string is reversed. |
| 116 | Kefa and Dishes (580D) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/580/D) | subset plus last choice | Capture order-dependent adjacency bonuses. |
| 117 | Flood Fill (1114D) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/1114/D) | interval DP on compressed runs | Compress equal adjacent colors before interval DP. |
| 118 | Bag of Mice (148D) | Codeforces | L4 | [Open](https://codeforces.com/problemset/problem/148/D) | probability DP | Track remaining counts and turn order. |
| 119 | Number of Ways of Cutting a Pizza (1444) | LeetCode | L5 | [Open](https://leetcode.com/problems/number-of-ways-of-cutting-a-pizza/) | grid DP + prefix sums | Track remaining rectangle and required cuts; optimise apple-count queries. |
| 120 | Minimum Difficulty of a Job Schedule (1335) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-difficulty-of-a-job-schedule/) | partition DP | Partition jobs into days and minimise the daily maximum. |
| 121 | Student Attendance Record II (552) | LeetCode | L5 | [Open](https://leetcode.com/problems/student-attendance-record-ii/) | finite-state counting DP | Track absence count and trailing late streak; handle a large length. |
| 122 | Count Vowels Permutation (1220) | LeetCode | L4 | [Open](https://leetcode.com/problems/count-vowels-permutation/) | finite-state transition DP | Model valid previous-to-next character transitions. |
| 123 | Matrix Chain Multiplication | GeeksforGeeks | L4 | [Open](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1) | interval DP / split point | Derive the cost of choosing the final multiplication split. |
| 124 | Boolean Parenthesization | GeeksforGeeks | L5 | [Open](https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1) | interval DP with truth-value states | Count true/false outcomes by combining left and right truth states. |

### 8.4 Interview DP vs competitive-programming DP

| Interview-oriented emphasis | Competitive-programming emphasis |
|---|---|
| Explain a small number of common patterns clearly | Derive states under unfamiliar constraints |
| Climbing stairs, House Robber, grid paths | Digit DP, tree rerooting, bitmask and profile DP |
| LCS, edit distance, knapsack | Optimized transitions and state compression |
| Readable implementation and correctness | Constraint-driven complexity and low constant factors |
| Reconstruct a result when asked | Prove transition order, handle modulo/overflow and optimize |

The foundations are shared. The difference is the breadth of state spaces, mathematical constraints and optimization techniques expected.

---

## 9. Intermediate and advanced DP roadmap

Advanced does not mean “memorise a new template”. For each topic, identify the additional state dimension or the mathematical property that makes the problem manageable.

| Topic | Prerequisites | Core state / idea | Level |
|---|---|---|---|
| Bitmask DP | Bit operations, subsets, basic DP | `dp[mask]` or `dp[mask][last]`; one bit records chosen/visited items | Intermediate–advanced |
| Assignment DP | Bitmask DP | Assign next person to one unused task | Intermediate |
| TSP / Hamiltonian path | Bitmask DP, graph basics | `dp[mask][v]` = best path ending at `v` after visiting `mask` | Advanced |
| Tree DP | Recursion, rooted trees | State summarises each subtree and parent interaction | Intermediate |
| Rerooting DP | Tree DP, prefix/suffix aggregation | Pass contribution from parent side to each child | Advanced |
| Digit DP | Prefix counting, memoization | `(position, tight, leadingZero, extra constraints)` | Intermediate–advanced |
| DP on DAGs | Topological sort | Best/count over incoming predecessor states | Intermediate |
| Probability / expectation DP | Conditional probability and expected value | Expected result of transitions weighted by probability | Advanced |
| Game DP | Minimax / winning states | Winning state if some move reaches losing state | Intermediate |
| Sprague–Grundy | XOR, impartial games | Grundy number = mex of reachable Grundy values | Specialist |
| State-machine DP | Linear DP, stocks | Explicit modes such as holding/not holding | Intermediate |
| Advanced string DP | LCS, edit distance, interval DP | State over prefixes, suffixes, automaton or occurrences | Advanced |
| Profile / broken-profile DP | Bitmask DP, grid tilings | Mask encodes the frontier between processed/unprocessed cells | Advanced |
| SOS DP | Subsets, bit operations | Aggregate values over all submasks/supermasks | Specialist |
| DP with combinatorics | Binomial coefficients, modular arithmetic | Separate structural choices and count arrangements | Advanced |
| DP on general graphs | Graph theory, SCC / shortest path | Often condense cycles or use a graph algorithm rather than naive DP | Specialist |

### 9.1 Bitmask DP

Use a mask when the important part of history is a subset of a small universe (`n` often around 15–22, depending on transition cost and memory).

Common patterns:
- `dp[mask]`: best value after selecting exactly `mask`.
- `dp[mask][last]`: best path that visits `mask` and ends at `last`.
- `dp[mask]`: number of ways to assign the first `popcount(mask)` people to tasks in `mask`.
- `dp[mask]`: minimum cost after covering a set of skills.

Typical transition:
\[
dp[mask\cup\{j\}] = \min(dp[mask\cup\{j\}], dp[mask]+cost)
\]
where `j` must be an unused legal choice.

**Complexity warning:** `O(n·2^n)` and `O(n²·2^n)` have very different practical limits. Check memory as well as time.

### 9.2 Tree DP and rerooting

For a rooted tree, compute child contributions before the parent if a state depends on children (postorder). For rerooting, solve for one root and derive how the answer changes as the root crosses an edge.

A common distance-sum reroot transition is:
\[
ans[child] = ans[parent] + n - 2\cdot size[child]
\]
This applies to the sum of distances from a node to all nodes in an unweighted tree.

### 9.3 Digit DP

A standard count-up-to-`N` state may be:
`dfs(pos, tight, started, lastDigit, otherState)`.

- `pos`: next digit.
- `tight`: prefix still equals the bound prefix.
- `started`: a non-leading-zero digit has appeared.
- `lastDigit`: used for adjacent digit constraints.
- `otherState`: digit sum, remainder, used-digit mask, etc.

For a range `[L,R]`, calculate `F(R)-F(L-1)`. Handle zero and leading zeros deliberately.

### 9.4 DP on DAGs

If dependencies form a DAG, topologically sort and relax states in that order. Longest path and number-of-paths DP are common examples. If the graph has cycles, do not assume topological DP works; inspect SCCs, cycle constraints or whether a different algorithm is required.

### 9.5 Probability and expected-value DP

Define `dp[state]` as an expectation or probability, not an informal “chance”. For a random transition:

\[
E[state] = \sum_{next} P(next\mid state)\cdot
\left(cost(state,next)+E[next]\right)
\]

Check whether transitions move toward terminal states. If states depend cyclically on each other, solving a system of equations may be required.

### 9.6 Game theory DP and Grundy numbers

For normal-play impartial games:
- A terminal state with no legal move is losing.
- A state is winning if it can move to at least one losing state.
- A state is losing if all legal moves lead to winning states.
- For disjoint impartial games, Sprague–Grundy theory combines components using XOR of Grundy numbers.

Do not confuse a two-player minimax score problem with impartial-game Grundy DP; they use different state semantics.

### 9.7 Profile DP

For a grid processed cell by cell or row by row, a bitmask stores the occupancy/connection status crossing the current frontier. The state count is exponential in grid width, not total area. This is why profile DP typically requires a narrow dimension.

### 9.8 SOS DP

For each mask, aggregate values from its submasks or supermasks. A standard subset transform is `O(n·2^n)` instead of enumerating all `3^n` mask/submask pairs. Learn the transform invariant before copying the loops.

### 9.8A Advanced state-count and complexity guide

| Technique | State dimensions | Typical transition / cost | Typical complexity | Key constraint |
|---|---|---|---|---|
| Bitmask DP | `2^n`, sometimes `n·2^n` | Add an unused bit / inspect compatible endpoints | `O(n·2^n)` to `O(n²·2^n)` | `n` must be small |
| Assignment DP | `2^n` masks | Assign next worker to one available job | `O(n·2^n)` | Equal-sized assignment sets, small `n` |
| TSP / Hamiltonian subset DP | `2^n·n` | Extend path to a neighbour not in mask | `O(n²·2^n)` | Small vertex count |
| Tree DP | One or a few states per vertex | Merge child contributions | Often `O(n)` or `O(n·k)` | A tree has `n-1` edges; define parent interaction |
| Rerooting DP | Down / up contribution per vertex | Transfer answer across each edge | Often `O(n)` | Must compute child-excluding-parent contributions correctly |
| Digit DP | `digits × flags × extra states` | Try at most 10 digits per state | `O(d·S·10)` where `S` is product of auxiliary dimensions | Count leading zeros and bounds correctly |
| DAG DP | One state per vertex or vertex × resource | Relax outgoing/incoming edges in topological order | `O(V+E)` per scalar state | Dependency graph must be acyclic |
| Probability / expectation DP | Position / remaining resources / other variables | Weighted sum over next states | `O(states × choices)` | Probabilities must sum correctly and transitions terminate |
| Game DP | Game states | Mark win if any move reaches a losing state | `O(states × moves)` | State graph must be evaluated in a valid order |
| Profile DP | `rows × 2^width` | Enumerate legal frontier transitions | `O(rows·2^w·T)` | Exponential in the smaller grid dimension |
| SOS DP | All `2^n` masks | Aggregate over each bit dimension | `O(n·2^n)` | Define whether values aggregate over submasks or supermasks |
| Meet in the middle | Two halves of roughly `n/2` | Enumerate both halves, sort / hash and combine | `O(2^(n/2) poly(n))` | Combining half-results must be efficient |
| Matrix exponentiation | `d×d` transition matrix | Multiply matrices under the correct operation | `O(d³ log K)` naïvely | Dimension must be small; multiplication may be min-plus |
| Fenwick-assisted DP | Compressed value domain | Prefix query + point update | `O(n log n)` | Query operation must suit the Fenwick structure |
| Segment-tree DP | Index / coordinate domain | Range query + update | `O(n log n)` or `O((n+q)log n)` | Merge and update semantics must be valid |
| Divide-and-conquer DP | `k × n` table | Search monotone optimal split interval | Often `O(kn log n)` | Prove monotone optimal split |
| Convex Hull Trick | Previous states represented as lines | Insert line / query min or max | `O(n)` under monotone order; otherwise `O(n log X)` with Li Chao | Derive linear functions and line-order assumptions |
| Knuth optimization | Interval table `n²` | Restrict split search to neighbouring opt bounds | Typically `O(n²)` | Quadrangle inequality and monotone-opt conditions |

**General rule:** before choosing an advanced method, write the unoptimised recurrence, its exact number of states and its exact transition loop. Only then identify a proven property that reduces the search.

### 9.9 Advanced DP practice bank — 63 problems

| No. | Problem | Platform | Level | Link | Concept tested | Why solve it |
|---:|---|---|:---:|---|---|---|
| 1 | Matching (AtCoder DP O) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_o) | bitmask assignment DP | Model which columns are already used; O(n·2^n). |
| 2 | Independent Set (AtCoder DP P) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_p) | tree DP | Combine black/white states across child subtrees. |
| 3 | Flowers (AtCoder DP Q) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_q) | Fenwick tree / LIS-like DP | Optimize a predecessor maximum over heights. |
| 4 | Walk (AtCoder DP R) | AtCoder | L5 | [Open](https://atcoder.jp/contests/dp/tasks/dp_r) | matrix exponentiation | Count length-K walks through adjacency-matrix powers. |
| 5 | Digit Sum (AtCoder DP S) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_s) | digit DP | Introduce position, tightness and digit-sum states. |
| 6 | Permutation (AtCoder DP T) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_t) | prefix/rank DP | Use inequalities and prefix sums to compress transitions. |
| 7 | Grouping (AtCoder DP U) | AtCoder | L5 | [Open](https://atcoder.jp/contests/dp/tasks/dp_u) | subset partition DP | Precompute group scores and partition a bitmask. |
| 8 | Subtree (AtCoder DP V) | AtCoder | L5 | [Open](https://atcoder.jp/contests/dp/tasks/dp_v) | rerooting DP | Compute answers for every root using contribution messages. |
| 9 | Intervals (AtCoder DP W) | AtCoder | L5 | [Open](https://atcoder.jp/contests/dp/tasks/dp_w) | segment tree DP | Maintain range contributions while sweeping positions. |
| 10 | Tower (AtCoder DP X) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_x) | sorting + knapsack DP | Choose an ordering and track total weight constraints. |
| 11 | Grid 2 (AtCoder DP Y) | AtCoder | L4 | [Open](https://atcoder.jp/contests/dp/tasks/dp_y) | combinatorics + sparse obstacles | Count paths with obstacle inclusion-exclusion. |
| 12 | Frog 3 (AtCoder DP Z) | AtCoder | L5 | [Open](https://atcoder.jp/contests/dp/tasks/dp_z) | convex hull trick | Transform quadratic transitions into line queries. |
| 13 | Counting Tilings | CSES | L5 | [Open](https://cses.fi/problemset/task/2181) | broken-profile DP | Represent the current frontier as a bitmask. |
| 14 | Counting Numbers | CSES | L5 | [Open](https://cses.fi/problemset/task/2220) | digit DP with range bounds | Count numbers without equal adjacent digits. |
| 15 | Increasing Subsequence II | CSES | L5 | [Open](https://cses.fi/problemset/task/1748) | Fenwick tree + coordinate compression | Count increasing subsequences ending at each value. |
| 16 | Tree Matching | CSES | L4 | [Open](https://cses.fi/problemset/task/1130) | tree DP | Track whether the parent edge is used. |
| 17 | Tree Distances I | CSES | L4 | [Open](https://cses.fi/problemset/task/1132) | tree diameter / rerooting idea | Relate farthest distance to diameter endpoints. |
| 18 | Tree Distances II | CSES | L5 | [Open](https://cses.fi/problemset/task/1133) | rerooting DP | Propagate distance sums from one root to all nodes. |
| 19 | Longest Flight Route | CSES | L4 | [Open](https://cses.fi/problemset/task/1680) | DAG DP + reconstruction | Compute longest paths in topological order and rebuild path. |
| 20 | Game Routes | CSES | L4 | [Open](https://cses.fi/problemset/task/1681) | DAG path-counting DP | Count paths with modular arithmetic in DAG order. |
| 21 | Meet in the Middle | CSES | L4 | [Open](https://cses.fi/problemset/task/1628) | meet in the middle | Split 40 values into two halves and combine sums. |
| 22 | Graph Paths I | CSES | L5 | [Open](https://cses.fi/problemset/task/1723) | matrix exponentiation | Count walks of fixed length in a directed graph. |
| 23 | Graph Paths II | CSES | L5 | [Open](https://cses.fi/problemset/task/1724) | min-plus matrix exponentiation | Compute minimum-cost walks of fixed length. |
| 24 | Magic Numbers (628D) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/628/D) | digit DP | Count bounded numbers with positional digit constraints. |
| 25 | Compatible Numbers (165E) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/165/E) | SOS DP / subset transforms | Precompute a witness among all submasks. |
| 26 | Jzzhu and Numbers (449D) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/449/D) | SOS DP + inclusion-exclusion | Count subsets whose bitwise AND equals zero. |
| 27 | Maximum Subsequence (888E) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/888/E) | meet in the middle | Combine modular subset sums from two halves. |
| 28 | Yet Another Minimization Problem (868F) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/868/F) | divide-and-conquer DP optimization | Exploit monotone optimal split points. |
| 29 | Ciel and Gondolas (321E) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/321/E) | divide-and-conquer DP optimization | Partition into groups with a Monge-style cost. |
| 30 | Kalila and Dimna in the Logging Industry (319C) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/319/C) | convex hull trick | Optimize linear predecessor transitions. |
| 31 | The Fair Nut and Rectangles (1083E) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/1083/E) | sorting + convex hull trick | Derive lines from prior rectangle choices. |
| 32 | Numbers At Most N Given Digit Set (902) | LeetCode | L4 | [Open](https://leetcode.com/problems/numbers-at-most-n-given-digit-set/) | digit DP / combinatorics | Count shorter lengths separately from the tight prefix. |
| 33 | Numbers With Repeated Digits (1012) | LeetCode | L4 | [Open](https://leetcode.com/problems/numbers-with-repeated-digits/) | digit DP / combinatorics | Track used digits or count complement via unique digits. |
| 34 | Count Special Integers (2376) | LeetCode | L4 | [Open](https://leetcode.com/problems/count-special-integers/) | digit DP with bitmask | Combine position, tightness and used-digit mask. |
| 35 | Count of Integers (2719) | LeetCode | L5 | [Open](https://leetcode.com/problems/count-of-integers/) | digit DP with sum bounds | Handle two digit-sum constraints over a numeric range. |
| 36 | House Robber III (337) | LeetCode | L3 | [Open](https://leetcode.com/problems/house-robber-iii/) | tree DP | Return take/skip values for each subtree. |
| 37 | Binary Tree Cameras (968) | LeetCode | L5 | [Open](https://leetcode.com/problems/binary-tree-cameras/) | tree DP with states | Define subtree states by camera coverage status. |
| 38 | Sum of Distances in Tree (834) | LeetCode | L5 | [Open](https://leetcode.com/problems/sum-of-distances-in-tree/) | rerooting DP | Use subtree sizes and one reroot transition. |
| 39 | Count Number of Possible Root Nodes (2581) | LeetCode | L5 | [Open](https://leetcode.com/problems/count-number-of-possible-root-nodes/) | rerooting / tree DP | Transfer guess counts when moving the root across an edge. |
| 40 | Split Array With Same Average (805) | LeetCode | L5 | [Open](https://leetcode.com/problems/split-array-with-same-average/) | meet in the middle | Transform average equality into subset-sum constraints. |
| 41 | Closest Subsequence Sum (1755) | LeetCode | L5 | [Open](https://leetcode.com/problems/closest-subsequence-sum/) | meet in the middle | Enumerate half-sums and binary-search complementary values. |
| 42 | Parallel Courses II (1494) | LeetCode | L5 | [Open](https://leetcode.com/problems/parallel-courses-ii/) | bitmask DP with prerequisites | Generate available subsets and limit each semester. |
| 43 | Shortest Path Visiting All Nodes (847) | LeetCode | L5 | [Open](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) | bitmask + BFS | Use (node, visited-mask) as a shortest-path state. |
| 44 | Smallest Sufficient Team (1125) | LeetCode | L5 | [Open](https://leetcode.com/problems/smallest-sufficient-team/) | bitmask DP | Represent covered skills as a bitmask and reconstruct people. |
| 45 | Minimum XOR Sum of Two Arrays (1879) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays/) | assignment bitmask DP | Assign one unused element at each position. |
| 46 | Maximum Compatibility Score Sum (1947) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximum-compatibility-score-sum/) | assignment bitmask DP | Match people to mentors with subset states. |
| 47 | Maximum Students Taking Exam (1349) | LeetCode | L5 | [Open](https://leetcode.com/problems/maximum-students-taking-exam/) | profile DP | Use row masks and legal transitions between adjacent rows. |
| 48 | Soup Servings (808) | LeetCode | L4 | [Open](https://leetcode.com/problems/soup-servings/) | probability DP | Model remaining quantities and memoize expected probability. |
| 49 | New 21 Game (837) | LeetCode | L4 | [Open](https://leetcode.com/problems/new-21-game/) | probability DP + sliding window | Maintain a rolling probability sum. |
| 50 | Knight Probability in Chessboard (688) | LeetCode | L3 | [Open](https://leetcode.com/problems/knight-probability-in-chessboard/) | probability DP | Propagate probability mass over a fixed number of moves. |
| 51 | Stone Game III (1406) | LeetCode | L4 | [Open](https://leetcode.com/problems/stone-game-iii/) | game DP / minimax | Store the best score difference from each suffix. |
| 52 | Stone Game IV (1510) | LeetCode | L4 | [Open](https://leetcode.com/problems/stone-game-iv/) | winning/losing DP | Derive winning states from reachable smaller states. |
| 53 | Distinct Subsequences II (940) | LeetCode | L5 | [Open](https://leetcode.com/problems/distinct-subsequences-ii/) | string DP with last occurrence | Avoid double-counting subsequences by tracking last contribution. |
| 54 | Count Different Palindromic Subsequences (730) | LeetCode | L5 | [Open](https://leetcode.com/problems/count-different-palindromic-subsequences/) | interval string DP | Derive transitions based on equal endpoints and inner occurrences. |
| 55 | Number of Ways to Stay in the Same Place After Some Steps (1269) | LeetCode | L4 | [Open](https://leetcode.com/problems/number-of-ways-to-stay-in-the-same-place-after-some-steps/) | bounded 1D DP | Use only positions reachable within remaining steps. |
| 56 | Minimum Number of Refueling Stops (871) | LeetCode | L4 | [Open](https://leetcode.com/problems/minimum-number-of-refueling-stops/) | 1D knapsack-like DP | Maximize distance reachable with a fixed number of stops. |
| 57 | Maximum Number of Events That Can Be Attended II (1751) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended-ii/) | sorting + binary search + DP | Jump to the next compatible event after choosing one. |
| 58 | Maximum Profit in Job Scheduling (1235) | LeetCode | L4 | [Open](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) | weighted interval scheduling | Sort jobs and combine DP with binary search. |
| 59 | String Compression II (1531) | LeetCode | L5 | [Open](https://leetcode.com/problems/string-compression-ii/) | string DP with deletion budget | Model position, remaining deletions and compression-run decisions. |
| 60 | Number of Ways to Separate Numbers (1977) | LeetCode | L5 | [Open](https://leetcode.com/problems/number-of-ways-to-separate-numbers/) | string DP + LCP optimisation | Count nondecreasing numeric partitions without repeatedly comparing long substrings. |
| 61 | Maximum Number of Non-overlapping Palindrome Substrings (2472) | LeetCode | L5 | [Open](https://leetcode.com/problems/maximum-number-of-non-overlapping-palindrome-substrings/) | palindrome preprocessing + prefix DP | Combine palindromic interval detection with an optimal prefix recurrence. |
| 62 | Watching Fireworks is Fun (372C) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/372/C) | DP + monotonic queue / sliding-window maximum | Reduce each transition to a maximum over a moving interval. |
| 63 | Lena and Queries (678F) | Codeforces | L5 | [Open](https://codeforces.com/problemset/problem/678/F) | dynamic convex hull / Li Chao-style line queries | Handle line insertions, removals and maximum line queries. |

**Advanced bank note:** These are selected extensions, not a mandate to solve every task in one sitting. Several tasks are intentionally difficult. First solve the simpler version of the pattern, then return to the harder one after studying its editorial and re-deriving the transition.

---

## 10. DP optimization roadmap

Optimizations are valid only when their mathematical preconditions hold. Never apply an optimization merely because the transition “looks similar”.

| Technique | Typical original transition | Required property / condition | What improves |
|---|---|---|---|
| Prefix / suffix sums | Sum many preceding values | Contributions can be accumulated in an order-independent running aggregate | Often `O(n²)` to `O(n)` |
| Prefix / suffix maxima | `max(dp[j])` over a prefix | Query interval is a prefix; combine operation is max | Constant-time transition aggregate after scan |
| Binary search on transitions | Find first compatible next item | Candidate endpoints are sorted / monotonic | Search next valid state in `O(log n)` |
| Sliding window / monotonic queue | Min/max over a moving interval | Window endpoints move monotonically | `O(n)` total deque operations |
| Coordinate compression | State values are large but only relative order matters | Order comparisons are preserved by compression | Enables BIT/segment tree |
| Fenwick tree (BIT) | Prefix sum / prefix maximum query + update | Query/update structure is associative; for max, updates are monotone in common use | `O(log n)` per operation |
| Segment tree | Range query + point/range update | Operation supports a merge; lazy propagation needs a valid action | `O(log n)` per operation |
| Divide-and-conquer DP | `dp[g][i] = min_j(dp[g-1][j] + C(j,i))` | Optimal split index is monotone: `opt(g,i) ≤ opt(g,i+1)` | Often `O(kn log n)` or `O(kn)` candidate evaluations by divide/conquer |
| Convex Hull Trick | `dp[i] = min_j(m_j x_i+b_j)` | Transition can be represented as line evaluation; ordering assumptions depend on deque version | Often linear or `O(n log n)` |
| Li Chao tree | Dynamic min/max of lines at query x | Lines are linear; coordinate domain is known or can be handled dynamically | `O(log X)` insert/query |
| Knuth optimization | Interval split recurrence | Quadrangle inequality / monotone opt bounds (`opt[l][r-1] ≤ opt[l][r] ≤ opt[l+1][r]`) | Often `O(n³)` to `O(n²)` |
| Monge / monotone optimization | Matrix-like cost minimization | Monge or total monotonicity property as required by the chosen algorithm | Reduces candidate search |
| Matrix exponentiation | Linear recurrence / adjacency walk count | Fixed linear transition matrix; exponent is large | `O(d³ log n)` naïvely, or better with structure |
| Generating functions | Count combinatorial objects by size | Coefficients encode counts and algebraic operations match the problem | Derive recurrences / accelerate convolutions |
| Meet in the middle | Exponential subset search | Split the decisions into two halves and combine efficiently | From `O(2^n)` time to around `O(2^(n/2) poly(n))` |

### 10.1 Learn optimizations in this order

1. Prefix/suffix aggregates, sorting and binary search.
2. Sliding window / monotonic queue.
3. Coordinate compression and Fenwick tree.
4. Segment tree.
5. Meet in the middle.
6. Matrix exponentiation.
7. Divide-and-conquer DP optimization.
8. Convex Hull Trick and Li Chao tree.
9. Knuth optimization and Monge methods.
10. Generating functions and other specialist counting methods.

### 10.2 Deriving Convex Hull Trick from a recurrence

Suppose a transition can be rearranged to:

\[
dp[i]=a_i+\min_{j<i}(m_jx_i+b_j)
\]

Each prior state `j` contributes a line `y=m_jx+b_j`. The current state asks for the minimum line value at `x_i`.

Before choosing a data structure, establish:
- Are query `x` values monotonic?
- Are inserted slopes monotonic?
- Is the query minimum or maximum?
- Can a line be removed because it is never optimal?
- Is the x-coordinate domain bounded?

Use a monotonic deque only when the required insertion/query order supports it. Use a Li Chao tree when lines arrive in arbitrary order or x queries are not monotonic.

### 10.3 Divide-and-conquer DP condition

For partition DP of the form:

\[
dp[g][i]=\min_{j<i}\{dp[g-1][j]+C(j,i)\}
\]

The optimization relies on the optimal index being monotone across `i`. A common sufficient structure is a quadrangle inequality / Monge cost, but the exact proof depends on `C`. If monotonicity has not been proven, the optimization is not justified.

### 10.4 Knuth optimization condition

For interval DP:
\[
dp[l][r]=\min_{l\le k<r}(dp[l][k]+dp[k+1][r]+C(l,r))
\]
Knuth optimization needs specific monotonicity and quadrangle-inequality properties. Verify the condition for the actual recurrence; not every interval DP can use it.

### 10.5 Optimization practice sequence

- AtCoder DP Q — Fenwick / prefix maximum.
- CSES Increasing Subsequence II — coordinate compression + Fenwick.
- AtCoder DP W — segment tree.
- AtCoder DP Z — Convex Hull Trick.
- Codeforces 319C and 1083E — line optimization.
- Codeforces 868F and 321E — divide-and-conquer DP.
- AtCoder DP R / CSES Graph Paths I — matrix exponentiation.
- CSES Counting Tilings / LeetCode Maximum Students Taking Exam — profile DP.
- CSES Meet in the Middle / Codeforces 888E — meet in the middle.



## 11. Platform-wise practice strategy

### 11.1 CSES — structured core practice

**Use for:** building a reliable classical DP base and practising algorithmic formulations with clear constraints.

Recommended progression:
1. Start with the DP tasks: Dice Combinations, Removing Digits, Minimizing Coins, Coin Combinations I/II.
2. Move to Book Shop, Array Description, Money Sums and Two Sets II.
3. Study Edit Distance, Increasing Subsequence and Projects.
4. Finish with Removal Game, Elevator Rides, Counting Tilings, Counting Numbers and Increasing Subsequence II.

Official set: [CSES Problem Set](https://cses.fi/problemset/). Use the DP section as the central classical track; use Introductory Problems such as Tower of Hanoi and Apple Division as recursion/search warm-ups.

### 11.2 AtCoder Educational DP Contest — the DP spine

The official contest consists of tasks A through Z. Do it in order unless a task is clearly beyond your current phase. It moves from Frog 1 / Frog 2 to knapsack, LCS, DAG paths, grids, probability, games, bitmask, trees, digit DP, interval DP and optimized transitions.

[Official AtCoder Educational DP Contest](https://atcoder.jp/contests/dp/tasks)

| Task | Main learning objective |
|---|---|
| A Frog 1 | Basic 1D DP |
| B Frog 2 | Multiple predecessor transitions |
| C Vacation | State dimension for previous choice |
| D Knapsack 1 | Weight-based 0/1 knapsack |
| E Knapsack 2 | Value-based knapsack |
| F LCS | 2D sequence DP + reconstruction |
| G Longest Path | DAG DP |
| H Grid 1 | Grid DP with obstacles |
| I Coins | Probability DP |
| J Sushi | Expected-value DP |
| K Stones | Winning/losing game DP |
| L Deque | Interval game DP |
| M Candies | Bounded counting + prefix sums |
| N Slimes | Interval DP |
| O Matching | Bitmask assignment DP |
| P Independent Set | Tree DP |
| Q Flowers | Fenwick tree optimization |
| R Walk | Matrix exponentiation |
| S Digit Sum | Digit DP |
| T Permutation | Prefix-sum optimization |
| U Grouping | Subset partition DP |
| V Subtree | Rerooting DP |
| W Intervals | Segment-tree-assisted DP |
| X Tower | Sorting and subset DP |
| Y Grid 2 | Combinatorics and sparse-obstacle DP |
| Z Frog 3 | Convex Hull Trick |

### 11.3 Codeforces — transfer to unfamiliar formulations

Start with tagged DP problems in the approximate rating bands:
- **1200–1400:** straightforward recurrences and 1D state modelling.
- **1400–1600:** state transitions, counting, grid and sequence DP.
- **1600–1800:** multidimensional states, bitmasks and interval DP.
- **1800–2000:** tree/digit DP and less obvious state design.
- **2000+:** specialized optimizations and proof-heavy transitions.

This is a suggested progression, not an official classification of all DP problems. Ratings change, and DP is often mixed with greedy, binary search, graphs or data structures.

Start with the official [Codeforces DP tag filter](https://codeforces.com/problemset?tags=dp). Verified examples from the official problem pages include:
- [455A — Boredom](https://codeforces.com/problemset/problem/455/A), historically rated 1500: frequency compression into a House-Robber-style recurrence.
- [474D — Flowers](https://codeforces.com/problemset/problem/474/D), historically rated 1700: counting DP with a reusable transition.
- [118D — Caesar's Legions](https://codeforces.com/problemset/problem/118/D), historically rated 1700: two-dimensional count/state constraints.
- [580D — Kefa and Dishes](https://codeforces.com/problemset/problem/580/D), historically rated 1800: bitmask DP with last choice.
- [1114D — Flood Fill](https://codeforces.com/problemset/problem/1114/D): interval DP on compressed runs.
- [628D — Magic Numbers](https://codeforces.com/problemset/problem/628/D): digit DP with positional constraints.
- [868F — Yet Another Minimization Problem](https://codeforces.com/problemset/problem/868/F): divide-and-conquer DP optimization.
- [319C — Kalila and Dimna in the Logging Industry](https://codeforces.com/problemset/problem/319/C): Convex Hull Trick.

Do not use a rating as a proxy for learning value. After solving a problem, record which new state or transition it taught.

### 11.4 LeetCode — interview pattern fluency

Use LeetCode for standard pattern recognition and clean implementation:
- The [Dynamic Programming Study Plan](https://leetcode.com/studyplan/dynamic-programming/) is a useful curated starting point.
- Use the curated problem bank in this document to cover 1D, grid, knapsack, LIS, LCS, interval and stock DP.
- Revisit selected problems and explain why the state is sufficient; do not only reproduce a known solution.

LeetCode is not a substitute for CP practice: use CSES, AtCoder and Codeforces to become comfortable with stronger constraints, modular counting and less familiar state formulations.

### 11.5 CodeChef

Use CodeChef's [Dynamic Programming practice path](https://www.codechef.com/practice/dynamic-programming) after the CSES / AtCoder base. Its topic path is useful for additional DP variants, including iterative and recursive formulations, multidimensional DP and digit DP. Do not solve it as a checklist; choose problems that cover a missing pattern.

### 11.6 USACO and SPOJ — optional extensions

- [USACO Guide — Introduction to DP](https://usaco.guide/gold/intro-dp) and [Complete Search](https://usaco.guide/bronze/intro-complete) are particularly useful for the transition from brute force to memoization and for learning how to prune search.
- Use USACO Silver/Gold DP material after classical CSES and AtCoder tasks. Gold topics are particularly helpful for tree DP, optimization and contest implementation.
- [SPOJ](https://www.spoj.com/problems/classical/) is an optional archive. Problem statements and judging conventions may be older; verify that a selected task adds a distinct concept before including it.

### 11.7 LeetCode Weekly / CodeChef / AtCoder contests

A contest is not a topic lecture. Use contests to practise:
- Reading constraints before choosing an algorithm.
- Identifying whether a problem is a recurrence, graph, greedy or data-structure problem.
- Deciding when to abandon an unproductive approach.
- Writing a correct implementation under time pressure.
- Upsolving after the contest and extracting the missing idea.

---

## 12. Best learning resources and how to use them

### 12.1 Recommended learning stack

| Resource | Link | Best for | Strength | Limitation / role |
|---|---|---|---|---|
| MIT 6.006 | [Dynamic Programming I lecture](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-19-dynamic-programming-i-fibonacci-shortest-paths/) | Foundations and recurrence reasoning | Mathematical depth and clear algorithm analysis | Not a complete CP problem ladder |
| CSES | [Problem Set](https://cses.fi/problemset/) | Classical problem practice | Carefully chosen core problems with increasing complexity | Less guided exposition |
| AtCoder | [Educational DP Contest](https://atcoder.jp/contests/dp/tasks) | DP pattern breadth | Compact A–Z curriculum spanning many important DP families | Some later tasks are advanced and need external study |
| USACO Guide | [Intro to DP](https://usaco.guide/gold/intro-dp) | Brute force → memoization → tabulation | CP-focused explanations and curated practice | Follow the prerequisites; do not jump to Gold |
| CP-Algorithms | [Intro to DP](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html) | Revision and technical reference | Concise mathematical descriptions and complexity | Usually better after a first explanation |
| CP-Algorithms | [LIS](https://cp-algorithms.com/dynamic_programming/longest_increasing_subsequence.html) | O(n²) and O(n log n) LIS | Explains alternative formulations | Not a full problem course |
| CP-Algorithms | [Divide and Conquer DP](https://cp-algorithms.com/dynamic_programming/divide-and-conquer-dp.html) | Optimization preconditions | Formal recurrence and monotone-opt discussion | Requires comfort with ordinary DP |
| CP-Algorithms | [Knuth Optimization](https://cp-algorithms.com/dynamic_programming/knuth-optimization.html) | Interval optimization | Conditions and proof structure | Specialist material |
| CP-Algorithms | [Convex Hull Trick](https://cp-algorithms.com/geometry/convex_hull_trick.html) | Linear transition optimization | Derivation and data-structure variants | Geometry terminology can be unfamiliar |
| CP-Algorithms | [Broken Profile DP](https://cp-algorithms.com/dynamic_programming/profile-dynamics.html) | Grid profile DP | Explains frontier masks | Narrow-grid use cases |
| LeetCode | [DP Study Plan](https://leetcode.com/studyplan/dynamic-programming/) | Interview-oriented patterns | Accessible practice sequencing | Less focused on high-end CP optimizations |
| Take U Forward / Striver | [A2Z DSA Sheet](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2) | Recursion/backtracking and standard DP implementation | Structured video explanations and practice | Use as a guided companion, not the only source |
| Errichto | [YouTube channel](https://www.youtube.com/@Errichto) | Competitive problem solving | Contest-oriented reasoning and implementation | Videos may assume existing CP knowledge |
| William Fiset | [YouTube channel](https://www.youtube.com/@WilliamFiset-videos) | Algorithm explanations and visual intuition | Clear visual treatment of algorithms | Supplement with formal proofs and problem practice |
| CP Handbook | [Competitive Programmer's Handbook (PDF)](https://cses.fi/book/book.pdf) | Reference and CP fundamentals | Concise, implementation-focused coverage | Read selectively alongside practice |

### 12.2 Which resource should be followed first?

**Primary sequence**
1. Learn the concept from MIT 6.006 or the relevant USACO Guide chapter.
2. Implement the simplest version yourself.
3. Solve the corresponding CSES or AtCoder tasks.
4. Use CP-Algorithms when you need precise details or an optimization proof.
5. Use LeetCode to reinforce interview variants.
6. Use Codeforces to test transfer to unfamiliar statements.

**For recursion/backtracking:** use the Take U Forward sequence for guided implementation, then USACO Complete Search for search-space reasoning and pruning, then solve the curated problem bank.

**For advanced DP:** use AtCoder DP tasks as the spine, CP-Algorithms for the mathematical conditions, and Codeforces for variations.

### 12.3 Books and lecture material

- **Competitive Programmer's Handbook — Antti Laaksonen:** practical reference for recursion, dynamic programming, graph algorithms and contest techniques.
- **Introduction to Algorithms (CLRS):** use selected chapters for rigorous treatment of recurrences, dynamic programming, greedy methods and graph algorithms. It is a reference, not a prerequisite to finish cover-to-cover.
- **MIT 6.006 lecture notes/videos:** use the DP lectures for the conceptual transition from recursive definitions to memoization and DAG evaluation.

Avoid collecting too many playlists. Pick one primary explanation per topic and spend more time deriving and solving.

---

## 13. The 26-week study calendar

**Assumed workload:** 15–20 focused hours/week. The schedule introduces approximately 4–6 new problems per week in most weeks, with revision and assessment time. Some advanced weeks have fewer new problems because the proof/implementation burden is higher.

| Week | Topics and concepts | Exact core problems | New problems | Revision / assessment |
|---:|---|---|---:|---|
| 1 | Call stack, base case, progress, parameterized vs functional recursion | [Fibonacci 509](https://leetcode.com/problems/fibonacci-number/), [Climbing Stairs 70](https://leetcode.com/problems/climbing-stairs/), [Tribonacci 1137](https://leetcode.com/problems/n-th-tribonacci-number/), [CSES Weird Algorithm](https://cses.fi/problemset/task/1068/) | 4 | Trace every call for small inputs; write function contracts |
| 2 | Return flow, multiple calls, tree recursion, recursion complexity | [Pow(x,n)](https://leetcode.com/problems/powx-n/), [K-th Symbol in Grammar](https://leetcode.com/problems/k-th-symbol-in-grammar/), [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/), [Same Tree](https://leetcode.com/problems/same-tree/), [Tower of Hanoi](https://cses.fi/problemset/task/2165/) | 5 | Draw recursion trees and derive time/stack complexity |
| 3 | Arrays/strings, recursive pointer movement, linked structures | [Reverse String](https://leetcode.com/problems/reverse-string/), [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/), [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/), [Symmetric Tree](https://leetcode.com/problems/symmetric-tree/) | 4 | Re-implement one without looking; compare recursive and iterative |
| 4 | Include/exclude, subsets, subsequences, target constraints | [Subsets](https://leetcode.com/problems/subsets/), [Subsets II](https://leetcode.com/problems/subsets-ii/), [Subsequence Sum](https://www.geeksforgeeks.org/problems/subset-sums2234/1), [Combination Sum](https://leetcode.com/problems/combination-sum/), [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) | 5 | Explain why each index is selected at most once / may be reused |
| 5 | Combinations, permutations, duplicates and string partitioning | [Combinations](https://leetcode.com/problems/combinations/), [Permutations](https://leetcode.com/problems/permutations/), [Permutations II](https://leetcode.com/problems/permutations-ii/), [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/), [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | 5 | Prove no duplicate construction; implement two duplicate strategies |
| 6 | Grid and graph search, pruning, path constraints | [Word Search](https://leetcode.com/problems/word-search/), [N-Queens](https://leetcode.com/problems/n-queens/), [Sudoku Solver](https://leetcode.com/problems/sudoku-solver/), [CSES Apple Division](https://cses.fi/problemset/task/1623/) | 4 | Time-limit one search; explain every prune |
| 7 | Backtracking consolidation, branch and bound, search vs DP | [Rat in a Maze](https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1), [M-Coloring Problem](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1), [Word Search II](https://leetcode.com/problems/word-search-ii/) | 3 | **Phase test:** subsets, permutations, one constraint-search problem under a time limit |
| 8 | DP foundations: overlap, optimal substructure, memoization, tabulation | [Frog 1](https://atcoder.jp/contests/dp/tasks/dp_a), [Frog 2](https://atcoder.jp/contests/dp/tasks/dp_b), [Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/), [House Robber](https://leetcode.com/problems/house-robber/) | 4 | Implement brute force, memo, tabulation and rolling DP for one problem |
| 9 | Linear DP, state machines, variable predecessors | [House Robber II](https://leetcode.com/problems/house-robber-ii/), [Delete and Earn](https://leetcode.com/problems/delete-and-earn/), [Decode Ways](https://leetcode.com/problems/decode-ways/), [Solving Questions With Brainpower](https://leetcode.com/problems/solving-questions-with-brainpower/) | 4 | Compare state definitions; write recurrence before code |
| 10 | Grid DP, obstacles, minimum cost and path reconstruction | [Unique Paths](https://leetcode.com/problems/unique-paths/), [Unique Paths II](https://leetcode.com/problems/unique-paths-ii/), [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/), [CSES Grid Paths](https://cses.fi/problemset/task/1638/), [AtCoder Grid 1](https://atcoder.jp/contests/dp/tasks/dp_h) | 5 | Explain traversal order and boundary bases |
| 11 | Knapsack: 0/1, value-based and space compression | [CSES Book Shop](https://cses.fi/problemset/task/1158/), [AtCoder Knapsack 1](https://atcoder.jp/contests/dp/tasks/dp_d), [AtCoder Knapsack 2](https://atcoder.jp/contests/dp/tasks/dp_e), [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | 4 | Prove descending loop direction; calculate memory constraints |
| 12 | Unbounded knapsack, coin variants, counting | [CSES Minimizing Coins](https://cses.fi/problemset/task/1634/), [CSES Coin Combinations I](https://cses.fi/problemset/task/1635/), [CSES Coin Combinations II](https://cses.fi/problemset/task/1636/), [Coin Change](https://leetcode.com/problems/coin-change/), [Coin Change II](https://leetcode.com/problems/coin-change-ii/) | 5 | Explain why loop order distinguishes combinations and permutations |
| 13 | LIS, prefix maximum and value-based DP | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/), [Number of LIS](https://leetcode.com/problems/number-of-longest-increasing-subsequence/), [CSES Increasing Subsequence](https://cses.fi/problemset/task/1145/), [AtCoder Flowers](https://atcoder.jp/contests/dp/tasks/dp_q/) | 4 | Derive O(n²), then understand O(n log n) and BIT versions |
| 14 | LCS, edit distance, common substring and reconstruction | [LCS](https://leetcode.com/problems/longest-common-subsequence/), [Edit Distance](https://leetcode.com/problems/edit-distance/), [Longest Common Subsequence — AtCoder](https://atcoder.jp/contests/dp/tasks/dp_f), [Longest Common Substring](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1) | 4 | Reconstruct one LCS; distinguish substring from subsequence |
| 15 | Palindrome sequence DP, stock state machine | [Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/), [Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/), [Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/), [AtCoder Vacation](https://atcoder.jp/contests/dp/tasks/dp_c) | 4 | Define holding / transaction state explicitly |
| 16 | Interval DP and game DP | [CSES Removal Game](https://cses.fi/problemset/task/1097/), [AtCoder Slimes](https://atcoder.jp/contests/dp/tasks/dp_n), [Minimum Cost to Cut a Stick](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/), [Burst Balloons](https://leetcode.com/problems/burst-balloons/) | 4 | Derive interval length order; choose first vs last operation |
| 17 | DAG DP, longest path, path counting | [AtCoder Longest Path](https://atcoder.jp/contests/dp/tasks/dp_g), [CSES Longest Flight Route](https://cses.fi/problemset/task/1680), [CSES Game Routes](https://cses.fi/problemset/task/1681), [CSES Projects](https://cses.fi/problemset/task/1140) | 4 | Explain why topological order is valid; handle graph cycles |
| 18 | Probability DP, expected value and game states | [AtCoder Coins](https://atcoder.jp/contests/dp/tasks/dp_i), [AtCoder Sushi](https://atcoder.jp/contests/dp/tasks/dp_j), [AtCoder Stones](https://atcoder.jp/contests/dp/tasks/dp_k), [Knight Probability](https://leetcode.com/problems/knight-probability-in-chessboard/) | 4 | State what each value means (probability vs expectation vs win/lose) |
| 19 | Bitmask DP, assignment, subset transitions | [AtCoder Matching](https://atcoder.jp/contests/dp/tasks/dp_o), [Kefa and Dishes](https://codeforces.com/problemset/problem/580/D), [Minimum XOR Sum](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays/), [CSES Elevator Rides](https://cses.fi/problemset/task/1653/) | 4 | Count states and memory before implementation |
| 20 | Tree DP and rerooting | [AtCoder Independent Set](https://atcoder.jp/contests/dp/tasks/dp_p), [CSES Tree Matching](https://cses.fi/problemset/task/1130), [CSES Tree Distances II](https://cses.fi/problemset/task/1133), [House Robber III](https://leetcode.com/problems/house-robber-iii/), [Sum of Distances in Tree](https://leetcode.com/problems/sum-of-distances-in-tree/) | 5 | Prove postorder and reroot transitions |
| 21 | Digit DP | [AtCoder Digit Sum](https://atcoder.jp/contests/dp/tasks/dp_s), [CSES Counting Numbers](https://cses.fi/problemset/task/2220), [Magic Numbers](https://codeforces.com/problemset/problem/628/D), [Numbers With Repeated Digits](https://leetcode.com/problems/numbers-with-repeated-digits/) | 4 | Derive tight and leading-zero states; solve a range via F(R)-F(L-1) |
| 22 | Profile DP, subset transforms and meet in the middle | [CSES Counting Tilings](https://cses.fi/problemset/task/2181), [Maximum Students Taking Exam](https://leetcode.com/problems/maximum-students-taking-exam/), [Compatible Numbers](https://codeforces.com/problemset/problem/165/E), [CSES Meet in the Middle](https://cses.fi/problemset/task/1628) | 4 | Explain what the mask means at every step |
| 23 | Fenwick / segment tree DP and matrix exponentiation | [CSES Increasing Subsequence II](https://cses.fi/problemset/task/1748), [AtCoder Intervals](https://atcoder.jp/contests/dp/tasks/dp_w), [AtCoder Walk](https://atcoder.jp/contests/dp/tasks/dp_r), [CSES Graph Paths I](https://cses.fi/problemset/task/1723) | 4 | Derive the required query/update operation before selecting a DS |
| 24 | CHT and divide-and-conquer optimization | [AtCoder Frog 3](https://atcoder.jp/contests/dp/tasks/dp_z), [Codeforces 319C](https://codeforces.com/problemset/problem/319/C), [Codeforces 1083E](https://codeforces.com/problemset/problem/1083/E), [Codeforces 868F](https://codeforces.com/problemset/problem/868/F) | 4 | Prove line form / monotone optimum; compare optimized and brute force on small cases |
| 25 | Mixed contest DP and upsolving | [CSES Counting Towers](https://cses.fi/problemset/task/2413), [AtCoder Grouping](https://atcoder.jp/contests/dp/tasks/dp_u), [AtCoder Subtree](https://atcoder.jp/contests/dp/tasks/dp_v), [Codeforces 1114D](https://codeforces.com/problemset/problem/1114/D), [LeetCode Count Special Integers](https://leetcode.com/problems/count-special-integers/) | 5 | One virtual contest; upsolve every DP attempt and classify failure |
| 26 | Consolidation and independent derivation | [LeetCode Burst Balloons](https://leetcode.com/problems/burst-balloons/), [Codeforces 868F](https://codeforces.com/problemset/problem/868/F), [AtCoder Tower](https://atcoder.jp/contests/dp/tasks/dp_x), [CSES Graph Paths II](https://cses.fi/problemset/task/1724) plus 2 unseen problems at your current level | 4–6 | Final timed assessment and written post-mortem |

### 13.0A Weekly learning-resource assignments

Use these as the **primary explanation** for that week's new material. The problem set remains the practical assessment.

| Week | Resource to study alongside the problem set |
|---:|---|
| 1 | [Take U Forward A2Z DSA Sheet](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2) — recursion basics; supplement with [MIT 6.006 DP lecture](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-19-dynamic-programming-i-fibonacci-shortest-paths/) for the Fibonacci bridge. |
| 2 | [USACO Guide — Complete Search](https://usaco.guide/bronze/intro-complete) — call trees, exhaustive recursion and pruning intuition. |
| 3 | [Take U Forward A2Z](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2) — recursive array, string and tree walkthroughs. |
| 4 | [USACO Guide — Complete Search](https://usaco.guide/bronze/intro-complete) — subsets, permutations and search-space counting. |
| 5 | [Take U Forward A2Z](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2) — subsequences, combinations, permutations and partitioning. |
| 6 | [USACO Guide — Complete Search](https://usaco.guide/bronze/intro-complete) — constraint checking and pruning; then inspect the N-Queens / Sudoku patterns. |
| 7 | [Competitive Programmer's Handbook](https://cses.fi/book/book.pdf) — complete search and backtracking chapter; use it for a written phase review. |
| 8 | [MIT 6.006 — Dynamic Programming I](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-19-dynamic-programming-i-fibonacci-shortest-paths/) and [USACO Guide — Intro to DP](https://usaco.guide/gold/intro-dp). |
| 9 | [USACO Guide — Intro to DP](https://usaco.guide/gold/intro-dp) — memoization, state definition and bottom-up conversion. |
| 10 | [CSES Problem Set](https://cses.fi/problemset/) — read the grid DP statements; compare with [AtCoder DP H](https://atcoder.jp/contests/dp/tasks/dp_h). |
| 11 | [AtCoder DP D/E](https://atcoder.jp/contests/dp/tasks/dp_d) — 0/1 and value-based knapsack; use the USACO DP article for the derivation. |
| 12 | [CP-Algorithms — Intro to DP](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html) — review state × transition analysis; practise the CSES coin tasks. |
| 13 | [CP-Algorithms — LIS](https://cp-algorithms.com/dynamic_programming/longest_increasing_subsequence.html) — compare quadratic DP with the `O(n log n)` method. |
| 14 | [AtCoder DP F — LCS](https://atcoder.jp/contests/dp/tasks/dp_f) and the [LeetCode DP Study Plan](https://leetcode.com/studyplan/dynamic-programming/). |
| 15 | [AtCoder DP C — Vacation](https://atcoder.jp/contests/dp/tasks/dp_c) — state-machine thinking; use [MIT 6.006](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) for recurrence and DAG ideas. |
| 16 | [AtCoder DP L/N](https://atcoder.jp/contests/dp/tasks/dp_l) — interval/game DP; refer to [CP Handbook](https://cses.fi/book/book.pdf) for interval recurrences. |
| 17 | [AtCoder DP G — Longest Path](https://atcoder.jp/contests/dp/tasks/dp_g) — topological ordering and DAG DP. |
| 18 | [AtCoder DP I/J/K](https://atcoder.jp/contests/dp/tasks/dp_i) — probability, expectation and impartial game states. |
| 19 | [AtCoder DP O — Matching](https://atcoder.jp/contests/dp/tasks/dp_o) — subset-state transitions; pair it with the CSES Elevator Rides task. |
| 20 | [AtCoder DP P/V](https://atcoder.jp/contests/dp/tasks/dp_p) — tree DP and rerooting; supplement with the tree section of the CP Handbook. |
| 21 | [AtCoder DP S — Digit Sum](https://atcoder.jp/contests/dp/tasks/dp_s) and [CSES Counting Numbers](https://cses.fi/problemset/task/2220). |
| 22 | [CP-Algorithms — Profile DP](https://cp-algorithms.com/dynamic_programming/profile-dynamics.html) — frontier masks; use the CSES Counting Tilings task. |
| 23 | [CP-Algorithms — Convex Hull Trick](https://cp-algorithms.com/geometry/convex_hull_trick.html) as a preview; focus first on Fenwick and segment tree transitions. |
| 24 | [CP-Algorithms — Divide and Conquer DP](https://cp-algorithms.com/dynamic_programming/divide-and-conquer-dp.html), [Knuth Optimization](https://cp-algorithms.com/dynamic_programming/knuth-optimization.html), and [Convex Hull Trick](https://cp-algorithms.com/geometry/convex_hull_trick.html). |
| 25 | [Codeforces DP-tagged problemset](https://codeforces.com/problemset?tags=dp) — run a timed mixed set, then upsolve the editorial independently. |
| 26 | [Errichto](https://www.youtube.com/@Errichto) and [William Fiset](https://www.youtube.com/@WilliamFiset-videos) for selective revision; spend most of the week on unseen problems and the final test. |

### 13.1 Weekly time budget at 15–20 hours

| Activity | Hours/week | Rule |
|---|---:|---|
| Learn / read / watch | 3–4 | One primary explanation per topic |
| Independent problem attempts | 7–9 | Protect uninterrupted thinking time |
| Editorial study + reimplementation | 2–3 | Never stop at reading an editorial |
| Revision / re-solves | 2 | Revisit old states and proofs |
| Contest / timed set | 1–2 | From Week 7 onward |
| Notes and error analysis | 0.5–1 | Record why the approach failed |

### 13.2 Alternative weekly schedules

| Available time | Recommended changes | Expected timeline |
|---|---|---|
| **10 hours/week** | Reduce new problems to 2–4/week; use the same phase order; skip optional specialist items initially; retain all weekly revision | Approximately 36–42 weeks |
| **15 hours/week** | Follow the 26-week calendar at 4–5 new problems most weeks; reserve an extra session for difficult tasks | Approximately 26–30 weeks |
| **20 hours/week** | Follow the full calendar; add one contest or extra advanced problem weekly; use remaining time for editorials and re-solves | Approximately 24–26 weeks |

Do not compress by eliminating revision. Reduce the number of new problems first.

---

## 14. Daily and weekly problem-solving methodology

### 14.1 Attempt protocol

Use this protocol for each unfamiliar problem:

| Time spent | What to do |
|---:|---|
| First 5–10 min | Read constraints, input bounds, objective and edge cases. Write what must be returned. |
| Next 10–20 min | Try small examples and identify decisions / repeated subproblems. |
| Next 20–30 min | Write a brute-force recurrence or state definition. Estimate complexity. |
| Next 20–30 min | Improve the state or transition; test on hand-worked examples. |
| At 45–60 min total | Take a small hint if completely stuck. Do not immediately read the full editorial. |
| After a useful hint | Close it and continue deriving the transition yourself. |
| After 75–90 min (standard task) | Read the key editorial idea if still stuck; extend the cap for genuinely advanced tasks. |
| After editorial | Close it, re-derive the solution on paper, then implement from a blank file. |
| Next day | Re-solve without seeing code or notes. |

Time limits are guidelines, not laws. A difficult L5 problem may deserve multiple sessions. The key rule: **do not confuse time spent staring with productive reasoning.**

### 14.2 Editorial protocol

When reading an editorial:
1. Reveal only the first observation or hint.
2. Ask whether it changes your state or transition.
3. Close the editorial and continue.
4. If necessary, inspect the recurrence.
5. Do not copy the final code.
6. Reproduce the algorithm independently.
7. Explain why the recurrence covers every valid solution and why it does not count invalid solutions.
8. Re-solve later without notes.

### 14.3 Problem notebook template

Use one Markdown file per difficult problem or a single searchable notebook.

```text
Problem:
Platform / ID:
Date:
Difficulty at attempt:

1. What is given?
2. What exactly is asked?
3. Constraint-based complexity target:
4. Decisions available:
5. Brute-force recursive state:
6. Why brute force is too slow:
7. Final DP state meaning:
8. Transition derivation:
9. Base cases:
10. Evaluation order:
11. Number of states:
12. Work per transition:
13. Time / space complexity:
14. Correctness argument:
15. Edge cases:
16. Implementation bugs:
17. Hint level used:
18. Re-solve dates / result:
19. What pattern did I learn?
20. What would make this approach invalid in a different problem?
```

### 14.4 How to distinguish understanding from memorisation

You understand a DP problem when you can:
- Derive the state without looking at the solution.
- Explain why every variable in the state is needed.
- Remove any unnecessary state dimension.
- Derive transitions from the legal decisions.
- Explain why the evaluation order satisfies dependencies.
- Calculate state count and transition count.
- Identify an input constraint that would break the approach.
- Modify the recurrence when one rule changes.
- Reconstruct a solution if required.

If you can only reproduce the code after seeing a problem title, you have not mastered the underlying idea.

---

## 15. Revision and tracking system

### 15.1 Status labels

| Status | Meaning | Next action |
|---|---|---|
| `I` — Independent | Solved with no hints | Schedule spaced re-solves |
| `H` — Hint | Needed a small hint | Re-solve in 1–3 days |
| `E` — Editorial | Needed the main editorial idea | Re-derive and reimplement next day |
| `U` — Unsolved | Did not reach a working algorithm | Record exact blockage; return after prerequisite |
| `R` — Re-solved | Solved independently on a later attempt | Promote to mastered, but retain periodic review |

### 15.2 Spaced repetition schedule

After the first accepted solution:
- **Day 0:** write the recurrence and proof.
- **Day 1:** solve again without code.
- **Day 3:** derive the state from the statement.
- **Day 7:** implement under a time limit.
- **Day 14:** solve a related variant or explain the difference.
- **Day 30:** final retrieval test.

For an `E` or `U` problem, repeat the cycle after the first independent re-solve. For `I`, keep the Day 7 / Day 30 checks.

### 15.3 Tracker columns

Recommended CSV / spreadsheet columns:

`ID, Problem, Topic, Platform, Link, Level, FirstAttemptDate, Status, HintLevel, TimeSpentMin, State, Transition, Complexity, BugCategory, NextReviewDate, ResolvedIndependently, Notes`

Useful dashboard metrics:
- Independent solve rate by topic.
- Hint/editorial dependence by topic.
- Median time to first correct algorithm.
- Re-solve success rate.
- Number of problems that remain unsolved after two spaced attempts.
- Common implementation bug categories (bounds, overflow, loop order, state mutation, modulo).

Do not optimise the tracker instead of studying. Update it in under two minutes after a session.

---

## 16. Competitive programming integration

### 16.1 Contest progression

| Stage | Main contest routine | Goal |
|---|---|---|
| Weeks 1–6 | No need to force full DP contests; solve topic-matched practice | Build correct recursion and search habits |
| Weeks 7–10 | One Codeforces Div. 3 / AtCoder Beginner Contest per 1–2 weeks | Read unfamiliar statements and manage time |
| Weeks 11–16 | Weekly contest plus DP-tagged upsolving | Improve recurrence derivation under time pressure |
| Weeks 17–22 | AtCoder Beginner / Regular Contest and Codeforces Div. 2 selected problems | Combine DP with graph, tree and bitmask techniques |
| Weeks 23–26 | One timed contest each week plus deep upsolving | Optimized DP and mixed-pattern transfer |

### 16.2 Constraint-to-complexity guide

These are rough heuristics, not guarantees. Constants, memory limits, number of test cases and language overhead matter.

| Input size / structure | Candidate complexity to investigate |
|---|---|
| `n ≤ 20` | `O(2^n)`, `O(n·2^n)`, meet in the middle |
| `n ≤ 40` | Meet in the middle / `O(2^(n/2))` |
| `n ≤ 200` | `O(n³)` may be possible with care |
| `n ≤ 2,000` | `O(n²)` often the first target |
| `n ≤ 2e5` | `O(n log n)` or `O(n)` often expected |
| Large numeric bound (up to `10^18`) | Digit DP, logarithmic methods, math, matrix exponentiation |
| Small alphabet / small mask dimension | Bitmask DP may fit despite large total input |
| Tree with `n ≤ 2e5` | `O(n)` or `O(n log n)` expected; recursion depth may be unsafe |

Always calculate memory. For example, `2^20` states × 20 bytes is about 20 MiB before container overhead; a `2^20 × 20` table is much larger.

### 16.3 Recognising DP hidden in another story

Look for:
- A sequence of choices with a limited resource.
- A process moving through positions / days / stages.
- A shortest / longest / minimum-cost path in a DAG.
- Counting ways under local constraints.
- A decision that changes which future actions are legal.
- A problem where a prefix or interval can be summarised.
- Multiple histories that lead to the same remaining problem.
- A small set of objects whose chosen subset is the important history.

### 16.4 Combining DP with other techniques

| Combination | Example use |
|---|---|
| DP + binary search | Weighted interval scheduling / next compatible event |
| DP + greedy | Sort or choose a structural order, then optimise remaining choices |
| DP + graph | Shortest/longest paths in DAGs; SCC condensation when appropriate |
| DP + trees | Subtree states and rerooting |
| DP + Fenwick | Prefix maximum/sum transitions |
| DP + segment tree | Range transitions or active interval contributions |
| DP + CHT | Linear functions generated by previous states |
| DP + meet in the middle | Split an exponential choice set |
| DP + matrix exponentiation | Large number of repeated linear transitions |

### 16.5 Debugging a DP implementation

When an answer is wrong:
1. Print a tiny DP table and hand-calculate the corresponding states.
2. Verify `dp[state]` has exactly the intended meaning.
3. Check base cases for empty input, one element and impossible states.
4. Check transition bounds and loop directions.
5. Confirm in-place updates do not reuse an item accidentally.
6. Verify modulo and overflow types (`long long`, multiplication before modulo).
7. Check whether the state graph is acyclic in the order used.
8. Compare brute force and DP on random small inputs.
9. Test reconstruction independently from the optimal value.
10. Remove debug code and retest the final implementation.

**Differential testing** is especially valuable: write a slow exhaustive solver for `n ≤ 15`, generate random small cases, and compare it against the optimized DP.

---

## 17. Phase-wise tests and pass criteria

A phase is complete when the reasoning and implementation criteria pass—not merely when its listed problems are accepted.

| Checkpoint | Test | Pass criteria |
|---|---|---|
| After Phase 1: recursion | Explain call stack, trace functions, solve a tree recursion and derive complexity | Correct base/progress, return flow, complexity and stack analysis |
| After Phase 2: recursive patterns | Generate subsets, combinations and permutations; solve target-sum variant | No duplicates; correct search-space count; clean state handling |
| After Phase 3: backtracking | Timed grid / N-Queens / Sudoku-style task | Correct choose-explore-undo; valid pruning; complete search |
| After Phase 4: DP foundations | Convert a brute-force recurrence into memo and tabulation | State meaning and dependency order explained; complexity correct |
| After Phase 5: classical DP | Mixed 1D, grid, knapsack, sequence and interval set | Select state independently; handle loop directions and reconstruction |
| After Phase 6: advanced DP | One tree, digit, bitmask and profile / probability problem | State dimensions justified and state count within constraints |
| After Phase 7: optimization | One BIT/segment tree, CHT or divide-conquer problem | Prove the optimization condition; compare with brute force on small cases |
| Final assessment | Unseen mixed set under a time budget | Independently derive most solutions, explain all failures and re-solve |

### 17.1 Conceptual questions

1. What makes a recursive state a sufficient description of a subproblem?
2. Why can two different recursion paths be merged in DP?
3. When is a recursion tree exponential even if each call does constant work?
4. What is the difference between a subsequence and a substring?
5. Why does loop order change the answer in coin-change variants?
6. Why does descending capacity enforce 0/1 usage?
7. What is a valid topological order for a DP?
8. What makes a digit-DP state require `tight`?
9. Why can a tree DP be evaluated in postorder?
10. What must be proven before applying divide-and-conquer DP optimization?
11. What is the difference between an expected-value DP and a winning/losing game DP?
12. When does an interval DP need increasing interval length?
13. How can state compression destroy the ability to reconstruct a solution?
14. Why is `O(n·2^n)` not automatically feasible for every `n=25` problem?
15. How do you test whether a Fenwick tree can support a DP transition?

### 17.2 Implementation exercises

- Write subset generation with both include/exclude recursion and iterative masks.
- Write duplicate-free permutations using both `used[]` and frequency counts.
- Implement memoization and tabulation for the same recurrence.
- Implement 0/1 and unbounded knapsack with one-dimensional memory.
- Reconstruct an LIS and an LCS, not only their lengths.
- Implement tree DP with iterative postorder to avoid stack limits.
- Implement digit DP with and without leading zeros.
- Implement a bitmask assignment DP and estimate its memory before running it.
- Compare a `O(n²)` DP with a Fenwick-optimized version on random tests.

### 17.3 Timed assessment format

At each phase checkpoint:
- 10 minutes: explain the approach and constraints.
- 20 minutes: derive recurrence / state and prove it.
- 30–45 minutes: implement one problem.
- 15 minutes: test edge cases and explain complexity.
- 15 minutes: review the solution and list one alternative formulation.

For major checkpoints, add one unseen challenge from a platform not used in the learning week.

---

## 18. Final mastery challenge set — 36 problems

Do not open editorials before the first attempt. Use this as a final test after Week 26, not as a new learning sheet.

| No. | Problem | Platform | Concept tested | Suggested time |
|---:|---|---|---|---:|
| 1 | [Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/) | LeetCode | Divide-and-conquer recursion | 30 min |
| 2 | [Unique Binary Search Trees II](https://leetcode.com/problems/unique-binary-search-trees-ii/) | LeetCode | Recursive construction and shared substructure | 40 min |
| 3 | [Word Search II](https://leetcode.com/problems/word-search-ii/) | LeetCode | Grid backtracking + trie | 60 min |
| 4 | [N-Queens](https://leetcode.com/problems/n-queens/) | LeetCode | Constraint search and pruning | 45 min |
| 5 | [Sudoku Solver](https://leetcode.com/problems/sudoku-solver/) | LeetCode | Constraint propagation / backtracking | 60 min |
| 6 | [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) | LeetCode | Duplicate handling | 35 min |
| 7 | [House Robber III](https://leetcode.com/problems/house-robber-iii/) | LeetCode | Tree DP | 35 min |
| 8 | [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) | LeetCode | Grid state design | 25 min |
| 9 | [Target Sum](https://leetcode.com/problems/target-sum/) | LeetCode | Counting / subset-sum transformation | 40 min |
| 10 | [Coin Change II](https://leetcode.com/problems/coin-change-ii/) | LeetCode | Counting combinations and loop order | 35 min |
| 11 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | LeetCode | O(n²) vs O(n log n) | 40 min |
| 12 | [Edit Distance](https://leetcode.com/problems/edit-distance/) | LeetCode | Two-sequence DP | 40 min |
| 13 | [Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) | LeetCode | Interval / string DP | 40 min |
| 14 | [Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | LeetCode | State-machine DP | 45 min |
| 15 | [Burst Balloons](https://leetcode.com/problems/burst-balloons/) | LeetCode | Interval DP / choose-last reasoning | 60 min |
| 16 | [CSES Removal Game](https://cses.fi/problemset/task/1097/) | CSES | Game / interval DP | 40 min |
| 17 | [AtCoder Longest Path](https://atcoder.jp/contests/dp/tasks/dp_g) | AtCoder | DAG DP | 35 min |
| 18 | [AtCoder Sushi](https://atcoder.jp/contests/dp/tasks/dp_j) | AtCoder | Expected-value DP | 60 min |
| 19 | [AtCoder Matching](https://atcoder.jp/contests/dp/tasks/dp_o) | AtCoder | Bitmask assignment | 50 min |
| 20 | [AtCoder Independent Set](https://atcoder.jp/contests/dp/tasks/dp_p) | AtCoder | Tree DP | 45 min |
| 21 | [CSES Tree Distances II](https://cses.fi/problemset/task/1133) | CSES | Rerooting | 60 min |
| 22 | [AtCoder Digit Sum](https://atcoder.jp/contests/dp/tasks/dp_s) | AtCoder | Digit DP | 50 min |
| 23 | [CSES Counting Tilings](https://cses.fi/problemset/task/2181) | CSES | Profile DP | 60 min |
| 24 | [AtCoder Grouping](https://atcoder.jp/contests/dp/tasks/dp_u) | AtCoder | Subset partition DP | 60 min |
| 25 | [CSES Meet in the Middle](https://cses.fi/problemset/task/1628) | CSES | Meet in the middle | 40 min |
| 26 | [Codeforces 628D — Magic Numbers](https://codeforces.com/problemset/problem/628/D) | Codeforces | Digit DP with positional constraints | 60 min |
| 27 | [Codeforces 580D — Kefa and Dishes](https://codeforces.com/problemset/problem/580/D) | Codeforces | Bitmask + last-choice DP | 60 min |
| 28 | [Codeforces 1114D — Flood Fill](https://codeforces.com/problemset/problem/1114/D) | Codeforces | Interval DP on compressed states | 60 min |
| 29 | [Codeforces 868F — Yet Another Minimization Problem](https://codeforces.com/problemset/problem/868/F) | Codeforces | Divide-and-conquer DP optimization | 90 min |
| 30 | [Codeforces 319C — Kalila and Dimna](https://codeforces.com/problemset/problem/319/C) | Codeforces | Convex Hull Trick | 90 min |
| 31 | [AtCoder Frog 3](https://atcoder.jp/contests/dp/tasks/dp_z) | AtCoder | Derive CHT from recurrence | 75 min |
| 32 | [AtCoder Intervals](https://atcoder.jp/contests/dp/tasks/dp_w) | AtCoder | Segment tree DP | 90 min |
| 33 | [AtCoder Walk](https://atcoder.jp/contests/dp/tasks/dp_r) | AtCoder | Matrix exponentiation | 60 min |
| 34 | [CSES Graph Paths II](https://cses.fi/problemset/task/1724) | CSES | Min-plus matrix exponentiation | 75 min |
| 35 | [LeetCode Count Special Integers](https://leetcode.com/problems/count-special-integers/) | LeetCode | Digit DP + used-digit mask | 60 min |
| 36 | [LeetCode Sum of Distances in Tree](https://leetcode.com/problems/sum-of-distances-in-tree/) | LeetCode | Rerooting proof and implementation | 60 min |

### Final pass criteria

- Solve at least 24 of 36 independently or after only a non-spoiling hint.
- Correctly derive at least one unfamiliar problem in each major family: recursion, backtracking, linear/grid DP, knapsack, string/interval, bitmask, tree, digit, probability/game, profile and optimization.
- For every attempted problem, write state meaning, transition, base case, state count, transition work and proof.
- Re-solve every editorial-dependent problem independently within 7–14 days.
- Explain which problems do **not** fit DP and why.

A high acceptance count is not the criterion. Independent derivation and successful transfer to unfamiliar problems are the criteria.

---

## 19. Repository and tracking layout

A suggested GitHub repository structure:

```text
recursion-backtracking-dp/
├── README.md
├── recursion/
│   ├── basics/
│   ├── arrays-strings/
│   ├── subsequences-subsets/
│   ├── permutations-combinations/
│   └── trees/
├── backtracking/
│   ├── subsets-combinations/
│   ├── permutations/
│   ├── partitioning/
│   ├── grids/
│   ├── graphs/
│   └── constraint-satisfaction/
├── dp/
│   ├── foundations/
│   ├── one-dimensional/
│   ├── grid/
│   ├── knapsack/
│   ├── subsequence-string/
│   ├── stock-state-machine/
│   ├── interval/
│   ├── bitmask/
│   ├── tree/
│   ├── digit/
│   ├── probability-game/
│   └── profile/
├── dp-optimization/
│   ├── fenwick-segment-tree/
│   ├── divide-and-conquer/
│   ├── convex-hull-trick/
│   ├── knuth/
│   └── matrix-exponentiation/
├── notes/
│   ├── recurrence-derivations.md
│   ├── state-design.md
│   ├── common-mistakes.md
│   └── editorials-rewritten.md
├── contests/
│   ├── codeforces/
│   ├── atcoder/
│   └── codechef/
└── tracker.csv
```

For each solved problem, commit:
- A clean C++ solution.
- A short derivation in your own words.
- Complexity analysis.
- A few edge cases.
- Date and solve status.
- A link to the original problem.

Keep the `Arrays`, `Binary Search`, `Sliding Window` and other topic folders separate if those are already separate in your broader DSA repository. A DP solution may use those techniques without changing your folder taxonomy.

---

## 20. Research notes and source quality

This curriculum uses primary problem-set pages and established algorithm-learning resources as its backbone:

- [AtCoder Educational DP Contest — official task list](https://atcoder.jp/contests/dp/tasks): the A–Z progression and task identities.
- [CSES Problem Set — official problem pages](https://cses.fi/problemset/): classical DP and introductory recursion/search exercises.
- [Codeforces Problemset](https://codeforces.com/problemset?tags=dp): tag-based practice; individual problem pages are linked in the relevant tables.
- [LeetCode DP Study Plan](https://leetcode.com/studyplan/dynamic-programming/): interview-oriented DP practice.
- [USACO Guide — DP](https://usaco.guide/gold/intro-dp) and [Complete Search](https://usaco.guide/bronze/intro-complete): recursion, brute force, memoization and pruning.
- [CP-Algorithms — DP introduction](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html), [LIS](https://cp-algorithms.com/dynamic_programming/longest_increasing_subsequence.html), [Divide and Conquer DP](https://cp-algorithms.com/dynamic_programming/divide-and-conquer-dp.html), [Knuth optimization](https://cp-algorithms.com/dynamic_programming/knuth-optimization.html), [Convex Hull Trick](https://cp-algorithms.com/geometry/convex_hull_trick.html), [Profile DP](https://cp-algorithms.com/dynamic_programming/profile-dynamics.html).
- [MIT 6.006 — Dynamic Programming I](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-19-dynamic-programming-i-fibonacci-shortest-paths/): conceptual foundations.
- [Take U Forward — A2Z DSA Sheet](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2): guided recursion, backtracking and standard DP lessons.
- [Errichto](https://www.youtube.com/@Errichto) and [William Fiset](https://www.youtube.com/@WilliamFiset-videos): supplementary video explanations.

**Verification policy:** problem links point to the platform's problem page wherever possible. Platform availability, statement URLs and difficulty ratings can change. Recheck a link if a platform migrates its problem pages. The L1–L5 labels in this curriculum are learning-sequence labels; they are not claimed to be official ratings. Only the cited Codeforces examples in Section 11 are annotated with historically verified ratings.

---

## 21. Final operating principles

1. **Derive before you code.** Write the state meaning and transition first.
2. **Start with brute force when useful.** A correct exponential recurrence is often the shortest route to a valid DP.
3. **State sufficiency is non-negotiable.** If future decisions need information not represented by the state, the DP is wrong.
4. **Count transitions, not just states.** `n²` states with `n` transitions each is `O(n³)`.
5. **Prove optimizations.** Monotonicity, convexity and quadrangle conditions are mathematical requirements.
6. **Use brute force as a verifier.** Compare optimized solutions on small random tests.
7. **Re-solve after editorial exposure.** Recognition is not mastery.
8. **Do contests and upsolve.** The transfer from a clean study problem to an unfamiliar statement is part of the skill.
9. **Maintain a small, high-quality notebook.** Record state design, proof, failure and re-solve result.
10. **Prioritise independent reasoning over total solved count.**

> The target is not to finish a DP sheet. The target is to look at an unfamiliar problem, model its choices, define a sufficient state, derive valid transitions, prove the recurrence and implement it under the given constraints.
