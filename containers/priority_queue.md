# priority_queue (C++ STL)

## What is a Priority Queue?

std::priority_queue is a container adaptor where the **largest (by default) element**
is always accessible first.

- Based on heap data structure
- No iterators
- No random access

---

## Heap Concept (Max-Heap by Default)

Visual:

        50
       /  \
     30    40
    /  \
  10   20

top() → 50

---

## priority_queue Interface

Available operations:

top()  
push()  
pop()  
empty()  
size()  

❌ No iteration  
❌ No indexing  

---

## Underlying Container

Default:

std::priority_queue<T> → uses std::vector<T>

Visual:

priority_queue
      ↓
[ vector ]
      ↓
[ heap structure ]

---

## Memory Layout (Heap in Vector)

Vector representation:

Index:  0   1   2   3   4
Value: [50][30][40][10][20]

Heap relationships:
- parent(i) = (i-1)/2
- left(i)   = 2*i + 1
- right(i)  = 2*i + 2

---

## push() Operation

Insert 60:

Before:
[50][30][40][10][20]

After heapify:
[60][30][50][10][20][40]

✔ O(log n)

---

## pop() Operation

pop():

Before:
[60][30][50][10][20][40]

After:
[50][30][40][10][20]

✔ O(log n)

---

## Min-Heap (Custom Comparator)

Default:
top() → maximum element

Min-heap:

priority_queue<int, vector<int>, greater<int>> pq;

Visual:

top() → smallest element

---

## Time Complexity

| Operation | Complexity |
|---------|------------|
| push | O(log n) |
| pop | O(log n) |
| top | O(1) |
| size | O(1) |

---

## priority_queue vs Queue (Visual)

Queue:
[ 1 ][ 2 ][ 3 ][ 4 ]
front → 1

Priority Queue:
[ 4 ][ 3 ][ 2 ][ 1 ]
top → highest priority

---

## When to Use priority_queue

Use when:
- Always need max/min element
- Scheduling by priority
- Dijkstra / greedy algorithms
- Top-K problems

Avoid when:
- Need full sorting
- Need traversal

---

## Mental Model

priority_queue = Heap + Access Control

Only the most important element is visible.

---

## Interview Traps

- priority_queue is NOT sorted
- Only top element is guaranteed
- Uses heap, not BST
- Default is max-heap

---

## One-Line Summary

priority_queue gives fast access to the most important element using a heap.
