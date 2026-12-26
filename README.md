# Data Structures Implementation Lab

Welcome to the Data Structures Implementation repository. This guide walks from foundational structures to senior, big-data, and system-design structures, with C++ and Java implementations.

## Table of Contents

### 1. Implementation Mindset
- 1.1 [Why implement data structures from scratch?](#11-why-implement-data-structures-from-scratch)
- 1.2 [What belongs in an interview implementation?](#12-what-belongs-in-an-interview-implementation)

### 2. Learning Levels
- 2.1 [Level 1: Foundations](#21-level-1-foundations)
- 2.2 [Level 2: Core interview pack](#22-level-2-core-interview-pack)
- 2.3 [Level 3: Advanced problem solving](#23-level-3-advanced-problem-solving)
- 2.4 [Level 4: Senior standards](#24-level-4-senior-standards)
- 2.5 [Level 5: Big data](#25-level-5-big-data)
- 2.6 [Level 6: Specialist](#26-level-6-specialist)
- 2.7 [Level 7: System design structures](#27-level-7-system-design-structures)

### 3. Complexity Reminders
- 3.1 [Array vs linked list](#31-array-vs-linked-list)
- 3.2 [Hash table vs balanced tree](#32-hash-table-vs-balanced-tree)
- 3.3 [Heap vs sorted structure](#33-heap-vs-sorted-structure)

### 4. Study Tracks in This Repo
- 4.1 [Topic index](#41-topic-index)

---

## 1. Implementation Mindset

### 1.1 Why implement data structures from scratch?
- Interviews test whether you understand invariants, not only library APIs.
- Writing insert, delete, resize, and rebalance makes complexity concrete.

### 1.2 What belongs in an interview implementation?
- Clear invariant, core operations, edge cases, and complexity.
- For caches and trees, mention eviction, rotation, or rehash policy.

[Back to Top](#table-of-contents)

---

## 2. Learning Levels

### 2.1 Level 1: Foundations
- Array, string, stack, queue, deque, linked list.
- Focus on memory layout, indexing, and pointer updates.

### 2.2 Level 2: Core interview pack
- Hashing, heap, tree.
- These appear in most coding rounds.

### 2.3 Level 3: Advanced problem solving
- BST, AVL, trie, graph, disjoint set, Fenwick tree, segment tree, suffix tree, treap, radix tree, Fibonacci heap.

### 2.4 Level 4: Senior standards
- B-Tree, B+Tree, red-black tree, interval tree, sparse table, LRU cache, LFU cache.
- These show up in database, cache, and systems interviews.

### 2.5 Level 5: Big data
- Bloom filter, count-min sketch, HyperLogLog, suffix array, Aho-Corasick, persistent segment tree.
- Approximate answers with bounded memory.

### 2.6 Level 6: Specialist
- Skip list, splay tree, cartesian tree, k-d tree, quad tree, R-tree, geohash, H3 hex grid.
- Used in search, geo, and ordered-set engines.

### 2.7 Level 7: System design structures
- Consistent hashing, LSM tree, Merkle tree, roaring bitmaps, t-digest, vector clocks, cuckoo filter.
- These connect data structures to distributed systems.

[Back to Top](#table-of-contents)

---

## 3. Complexity Reminders

### 3.1 Array vs linked list
- Array: O(1) access, O(n) insert in the middle.
- Linked list: O(1) insert at a known node, O(n) access.

### 3.2 Hash table vs balanced tree
- Hash table: average O(1), unordered.
- Balanced tree: O(log n), ordered traversal and range queries.

### 3.3 Heap vs sorted structure
- Heap: O(1) peek, O(log n) insert/extract.
- Sorted tree or skip list: ordered iteration and predecessor/successor queries.

[Back to Top](#table-of-contents)

---

## 4. Study Tracks in This Repo

### 4.1 Topic index
- [Level 1 - Foundations](./Level%201%20-%20Foundations/)
- [Level 2 - Core Interview Pack](./Level%202%20-%20Core%20Interview%20Pack/)
- [Level 3 - Advanced Problem Solving](./Level%203%20-%20Advanced%20Problem%20Solving/)
- [Level 4 - Senior Standards](./Level%204%20-%20Senior%20Standards/)
- [Level 5 - Big Data](./Level%205%20-%20Big%20Data/)
- [Level 6 - Specialist](./Level%206%20-%20Specialist/)
- [Level 7 - System Design & Probabilistic DS](./Level%207%20-%20System%20Design%20%26%20Probabilistic%20DS/)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
