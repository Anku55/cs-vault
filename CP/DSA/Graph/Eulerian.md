
# Eulerian Path and Eulerian Circuit

> Graph Theory | DSA | C++

## Table of Contents

1. [Introduction](#1-introduction)
2. [Degree of a Vertex](#2-degree-of-a-vertex)
3. [Eulerian Path](#3-eulerian-path)
4. [Eulerian Circuit](#4-eulerian-circuit)
5. [Eulerian Path vs Eulerian Circuit](#5-eulerian-path-vs-eulerian-circuit)
6. [Conditions for Eulerian Graphs](#6-conditions-for-eulerian-graphs)
7. [Connectivity Requirement](#7-connectivity-requirement)
8. [Handshaking Lemma](#8-handshaking-lemma)
9. [Algorithm to Detect Eulerian Graph](#9-algorithm-to-detect-eulerian-graph)
10. [C++ Implementation](#10-c-implementation)
11. [Complexity Analysis](#11-complexity-analysis)
12. [Eulerian vs Hamiltonian](#12-eulerian-vs-hamiltonian)
13. [Hierholzer's Algorithm](#13-hierholzers-algorithm)
14. [Common Mistakes](#14-common-mistakes)
15. [Interview Questions](#15-interview-questions)
16. [Practice Problems](#16-practice-problems)
17. [Quick Revision](#17-quick-revision)

---

# 1. Introduction

Eulerian Path and Eulerian Circuit are fundamental concepts
in Graph Theory.

The most important thing to understand:

**Eulerian problems focus on EDGES, not VERTICES.**

There are two important concepts:

1. Eulerian Path (Eulerian Trail)
2. Eulerian Circuit (Eulerian Cycle)

## 1.1 Eulerian Graph

An Eulerian graph is a connected graph that contains an
Eulerian Circuit.

A graph can contain:

- Eulerian Path
- Eulerian Circuit
- Neither

# 2. Degree of a Vertex

The degree of a vertex is the total number of edges connected
to that vertex.

Example:

```text
       A
      /|\
     B | C
      \|/
       D
```

The degree of a vertex is represented as:

```text
degree(vertex)
```

For example:

```text
degree(A) = 3
degree(B) = 2
```

## 2.1 Even Degree

A vertex has an even degree if its degree is divisible by 2.

Examples:

```text
Degree = 0, 2, 4, 6, 8 ...
```

## 2.2 Odd Degree

A vertex has an odd degree if its degree is not divisible by 2.

Examples:

```text
Degree = 1, 3, 5, 7 ...
```

## 2.3 Degree Calculation in C++

Using an adjacency list:

```cpp
vector<vector<int>> adj(n);
```

The degree of vertex `i` is:

```cpp
int degree = adj[i].size();
```

For an undirected graph, each edge is added to both
vertices' adjacency lists.

# 3. Eulerian Path

An Eulerian Path is a trail that visits every edge of a
graph exactly once.

### Important Properties

- Every edge must be visited exactly once.
- No edge can be repeated.
- Vertices can be visited multiple times.
- Starting and ending vertices can be different.

### Example

```text
    A
   / \
  B---C
       \
        D
```

Edges:

```text
A-B
A-C
B-C
C-D
```

One possible Eulerian Path:

```text
D -> C -> A -> B -> C
```

Notice:

- Every edge is visited exactly once.
- Vertex C is visited twice.
- Starting vertex = D.
- Ending vertex = C.

Therefore, this graph contains an Eulerian Path.

## 3.1 Condition for Eulerian Path

For a connected undirected graph:

**Exactly TWO vertices must have odd degree.**

These two vertices represent:

- Starting vertex
- Ending vertex

Mathematically:

```text
Number of odd-degree vertices = 2
```

# 4. Eulerian Circuit

An Eulerian Circuit is an Eulerian Path that starts and
ends at the same vertex.

### Important Properties

- Every edge must be visited exactly once.
- No edge can be repeated.
- Vertices can be visited multiple times.
- Starting and ending vertices must be the same.

### Example

```text
       A
      / \
     B---C
```

Edges:

```text
A-B
B-C
C-A
```

One possible Eulerian Circuit:

```text
A -> B -> C -> A
```

Degree calculation:

| Vertex | Degree |
|--------|--------|
| A      | 2      |
| B      | 2      |
| C      | 2      |

All vertices have even degrees.

Therefore, the graph contains an Eulerian Circuit.

## 4.1 Condition for Eulerian Circuit

For a connected undirected graph:

**Every vertex must have an even degree.**

Mathematically:

```text
Number of odd-degree vertices = 0
```

# 5. Eulerian Path vs Eulerian Circuit

| Property | Eulerian Path | Eulerian Circuit |
|----------|---------------|------------------|
| Every edge visited | Yes | Yes |
| Edge repeated | No | No |
| Vertex repeated | Allowed | Allowed |
| Starting and ending vertex | Different | Same |
| Odd-degree vertices | Exactly 2 | 0 |
| Closed traversal | No | Yes |

### Important Observation

Every Eulerian Circuit is an Eulerian Path, but every
Eulerian Path is not an Eulerian Circuit.

# 6. Conditions for Eulerian Graphs

For an undirected graph, we need to check TWO things:

1. Connectivity
2. Number of odd-degree vertices

## 6.1 Degree Condition

| Odd-degree vertices | Result |
|---------------------|--------|
| 0 | Eulerian Circuit |
| 2 | Eulerian Path |
| More than 2 | Neither |

Exactly one odd-degree vertex is impossible in an
undirected graph.

## 6.2 Complete Decision Table

| Connectivity | Odd Vertices | Result |
|--------------|--------------|--------|
| Connected | 0 | Eulerian Circuit |
| Connected | 2 | Eulerian Path |
| Connected | More than 2 | Neither |
| Disconnected with edges in multiple components | Any | Neither |

**Important:** Connectivity is checked only among vertices
having non-zero degree.

# 7. Connectivity Requirement

A graph must have all its non-zero-degree vertices in a
single connected component.

Why?

Because an Eulerian traversal must visit every edge.

If some edges belong to a disconnected component, it is
impossible to visit all edges in one continuous traversal.

### Example: Disconnected Graph

```text
A ----- B

C ----- D
```

There are two disconnected components.

An Eulerian traversal covering all edges is impossible.

## 7.1 Important Exception: Isolated Vertices

Vertices having degree zero are ignored during the
connectivity check.

Example:

```text
A ----- B ----- C

D
```

Here:

```text
degree(D) = 0
```

D is an isolated vertex.

It does not prevent an Eulerian traversal of the edges
in the other component.

## 7.2 Checking Connectivity Using DFS

Algorithm:

1. Find the first vertex having degree greater than zero.
2. Start DFS from that vertex.
3. Mark all reachable vertices as visited.
4. Check whether every non-zero-degree vertex was visited.
5. If any such vertex remains unvisited, the graph is
   disconnected for Eulerian traversal purposes.

# 8. Handshaking Lemma

For every undirected graph:

```text
Sum of degrees of all vertices = 2 * Number of edges
```

Mathematically:

\[
\sum_{v \in V} degree(v) = 2E
\]

Why?

Every undirected edge contributes 2 to the total degree:

- One contribution to its first endpoint.
- One contribution to its second endpoint.

### Important Consequence

The number of odd-degree vertices in an undirected graph
is always EVEN.

Therefore, an undirected graph cannot have exactly
one, three, five, etc. odd-degree vertices.

# 9. Algorithm to Detect Eulerian Graph

We need to perform two major operations:

1. Check connectivity using DFS.
2. Count odd-degree vertices.

## Step 1: Build Adjacency List

```cpp
vector<vector<int>> adj(n);

adj[u].push_back(v);
adj[v].push_back(u);
```

## Step 2: Count Odd-Degree Vertices

```cpp
int odd = 0;

for(int i = 0; i < n; i++) {

    if(adj[i].size() % 2 != 0) {
        odd++;
    }
}
```

## Step 3: Check Connectivity Using DFS

```cpp
void dfs(int node,
         vector<vector<int>>& adj,
         vector<bool>& visited) {

    visited[node] = true;

    for(int neighbour : adj[node]) {

        if(!visited[neighbour]) {
            dfs(neighbour, adj, visited);
        }
    }
}
```

## Step 4: Final Classification

```cpp
if(odd == 0) {
    // Eulerian Circuit
}
else if(odd == 2) {
    // Eulerian Path
}
else {
    // Neither
}
```

# 10. C++ Implementation

## 10.1 DFS Function

```cpp
void dfs(int node,
         vector<vector<int>>& adj,
         vector<bool>& visited) {

    visited[node] = true;

    for(int neighbour : adj[node]) {

        if(!visited[neighbour]) {
            dfs(neighbour, adj, visited);
        }
    }
}
```

## 10.2 Connectivity Check

```cpp
bool isConnected(int n, vector<vector<int>>& adj) {

    vector<bool> visited(n, false);

    int start = -1;

    // Find first vertex having non-zero degree
    for(int i = 0; i < n; i++) {

        if(!adj[i].empty()) {
            start = i;
            break;
        }
    }

    // Graph has no edges
    if(start == -1) {
        return true;
    }

    dfs(start, adj, visited);

    // Check all non-zero-degree vertices
    for(int i = 0; i < n; i++) {

        if(!adj[i].empty() && !visited[i]) {
            return false;
        }
    }

    return true;
}
```

## 10.3 Eulerian Graph Detection

Return convention:

```text
0 = Neither Eulerian Path nor Circuit
1 = Eulerian Path
2 = Eulerian Circuit
```

```cpp
int isEulerian(int n, vector<vector<int>>& adj) {

    // Step 1: Check connectivity
    if(!isConnected(n, adj)) {
        return 0;
    }

    // Step 2: Count odd-degree vertices
    int odd = 0;

    for(int i = 0; i < n; i++) {

        if(adj[i].size() % 2 != 0) {
            odd++;
        }
    }

    // Step 3: Classification
    if(odd == 0) {
        return 2;
    }

    if(odd == 2) {
        return 1;
    }

    return 0;
}
```

## 10.4 Complete Program

```cpp
#include <bits/stdc++.h>
using namespace std;

void dfs(int node,
         vector<vector<int>>& adj,
         vector<bool>& visited) {

    visited[node] = true;

    for(int neighbour : adj[node]) {

        if(!visited[neighbour]) {
            dfs(neighbour, adj, visited);
        }
    }
}

bool isConnected(int n, vector<vector<int>>& adj) {

    vector<bool> visited(n, false);

    int start = -1;

    for(int i = 0; i < n; i++) {

        if(!adj[i].empty()) {
            start = i;
            break;
        }
    }

    if(start == -1) {
        return true;
    }

    dfs(start, adj, visited);

    for(int i = 0; i < n; i++) {

        if(!adj[i].empty() && !visited[i]) {
            return false;
        }
    }

    return true;
}

int isEulerian(int n, vector<vector<int>>& adj) {

    if(!isConnected(n, adj)) {
        return 0;
    }

    int odd = 0;

    for(int i = 0; i < n; i++) {

        if(adj[i].size() % 2 != 0) {
            odd++;
        }
    }

    if(odd == 0) return 2;

    if(odd == 2) return 1;

    return 0;
}

int main() {

    int n = 4;

    vector<vector<int>> adj(n);

    vector<pair<int,int>> edges = {
        {0,1},
        {0,2},
        {1,2},
        {2,3}
    };

    for(auto [u,v] : edges) {

        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    cout << isEulerian(n, adj);

    return 0;
}
```

Output:

```text
1
```

The graph contains an Eulerian Path.

**Note:** This implementation follows the standard
undirected simple-graph adjacency-list representation.
For multigraphs, self-loops and parallel edges must be
handled carefully. Each self-loop contributes 2 to the
degree.

# 11. Complexity Analysis

Let:

- V = Number of vertices
- E = Number of edges

| Operation | Time Complexity |
|-----------|-----------------|
| Building adjacency list | O(V + E) |
| DFS connectivity | O(V + E) |
| Counting odd degrees | O(V) |
| Overall | O(V + E) |
| Space | O(V + E) |

The adjacency list requires O(V + E) space.

DFS requires O(V) auxiliary space, including the visited
array and recursion stack.

# 12. Eulerian vs Hamiltonian

Both are graph traversal concepts, but they focus on
different things.

## Eulerian

Focuses on EDGES.

Every edge must be visited exactly once.

## Hamiltonian

Focuses on VERTICES.

Every vertex must be visited exactly once.

| Eulerian | Hamiltonian |
|----------|-------------|
| Edge-focused | Vertex-focused |
| Every edge exactly once | Every vertex exactly once |
| Degree-based conditions exist | No similarly simple general degree criterion |
| Detection in O(V + E) | General Hamiltonian cycle decision is NP-complete |

# 13. Hierholzer's Algorithm

So far, we have learned how to DETECT whether an Eulerian
Path or Circuit exists.

But detection is different from actually finding the
traversal.

For constructing an Eulerian Path or Circuit, we use:

**Hierholzer's Algorithm**

## 13.1 Main Idea

1. Start from a valid starting vertex.
2. Follow unused edges.
3. Mark edges as used.
4. Continue until no unused edge remains.
5. Backtrack and add vertices to the answer.
6. Reverse the answer to obtain the traversal.

## 13.2 Complexity

```text
Time Complexity: O(V + E)
```

## 13.3 Important Problems

- Reconstruct Itinerary (LeetCode 332)
- Valid Arrangement of Pairs (LeetCode 2097)
- Cracking the Safe (LeetCode 753)

# 14. Common Mistakes

1. Confusing Eulerian Path with Hamiltonian Path.
2. Thinking vertices cannot repeat in an Eulerian Path.
3. Forgetting the connectivity condition.
4. Checking connectivity across isolated vertices.
5. Assuming two odd-degree vertices imply an Eulerian
   Path without checking connectivity.
6. Confusing detection with construction.
7. Forgetting that an undirected graph has an even number
   of odd-degree vertices.

# 15. Interview Questions

Try answering these without looking at the notes.

1. What is an Eulerian Path?
2. What is an Eulerian Circuit?
3. What is the difference between an Eulerian Path and
   an Eulerian Circuit?
4. What is the condition for an Eulerian Circuit?
5. What is the condition for an Eulerian Path?
6. Can an Eulerian Path contain repeated vertices?
7. Can an Eulerian Path contain repeated edges?
8. Can a graph have exactly one odd-degree vertex?
9. Explain the Handshaking Lemma.
10. Why do we ignore isolated vertices during connectivity
    checking?
11. Why is connectivity important in Eulerian graphs?
12. What happens when a graph has more than two odd-degree
    vertices?
13. How do you detect an Eulerian graph using DFS?
14. What is the time complexity of Eulerian graph detection?
15. What is Hierholzer's Algorithm?
16. What is the difference between Eulerian and Hamiltonian
    paths?
17. Can every Eulerian Circuit be considered an Eulerian
    Path?
18. Can a disconnected graph have an Eulerian Circuit?
19. How do self-loops affect the degree of a vertex?
20. How would you construct an actual Eulerian Path in C++?

# 16. Practice Problems

| Problem | Platform | Concept |
|---------|----------|---------|
| Eulerian Path | GeeksforGeeks | Detection |
| Euler Circuit | GeeksforGeeks | Degree + Connectivity |
| Reconstruct Itinerary | LeetCode 332 | Hierholzer |
| Valid Arrangement of Pairs | LeetCode 2097 | Eulerian Path |
| Cracking the Safe | LeetCode 753 | Eulerian Circuit / De Bruijn Sequence |

# 17. Quick Revision

## Eulerian Path

```text
Exactly 2 odd-degree vertices
```

## Eulerian Circuit

```text
0 odd-degree vertices
```

## Neither

```text
More than 2 odd-degree vertices
```

## Connectivity

```text
All non-zero-degree vertices must belong to
one connected component.
```

## Handshaking Lemma

```text
Sum of degrees = 2 * E
```

## Detection Algorithm

```text
1. Build adjacency list.
2. Find a non-zero-degree vertex.
3. Run DFS.
4. Check connectivity of non-zero-degree vertices.
5. Count odd-degree vertices.
6. Classify the graph.
```

## Complexity

```text
Time:  O(V + E)
Space: O(V + E)
```

## Construction Algorithm

```text
Hierholzer's Algorithm
```

---

**Final Takeaway:**

- Eulerian = Every EDGE exactly once.
- Hamiltonian = Every VERTEX exactly once.
- 0 odd vertices = Eulerian Circuit.
- 2 odd vertices = Eulerian Path.
- More than 2 odd vertices = Neither.
- Connectivity is mandatory when edges exist in multiple
  components.
- DFS is used for connectivity checking.
- Hierholzer's Algorithm is used to construct the actual
  Eulerian traversal.
