# queue (C++ STL)

## What is a Queue?

std::queue is a container adaptor that follows **FIFO** (First In, First Out).

- Insertion at back
- Removal from front
- No iterators
- No random access

---

## Queue Concept (FIFO)

Push order:
1 → 2 → 3 → 4

Pop order:
1 → 2 → 3 → 4

Visual:

front → [ 1 ][ 2 ][ 3 ][ 4 ] ← back

---

## Queue Interface

Available operations:

front()  
back()  
push()  
pop()  
empty()  
size()  

❌ No begin() / end()  
❌ No indexing  

---

## Underlying Container

Default:

std::queue<T> → uses std::deque<T>

Possible containers:
- deque (default)
- list

Visual:

queue
  ↓
[ container ]

---

## Memory Model (Using Deque)

[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ][ 6 ]

front() → 1  
back()  → 6  

✔ Efficient front & back operations  

---

## push() Operation

push(7):

Before:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ][ 6 ]

After:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ][ 6 ][ 7 ]

---

## pop() Operation

pop():

Before:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ][ 6 ]

After:
[ 2 ] | [ 3 ][ 4 ] | [ 5 ][ 6 ]

---

## Time Complexity

| Operation | Complexity |
|---------|------------|
| push | O(1) |
| pop | O(1) |
| front | O(1) |
| back | O(1) |
| size | O(1) |

---

## Queue vs Deque (Visual)

Deque:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ]

Queue:
front → [ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ] ← back

Queue restricts access.

---

## When to Use Queue

Use when:
- FIFO behavior required
- Task scheduling
- BFS traversal
- Producer-consumer pattern

Avoid when:
- Need iteration
- Need priority-based access

---

## Mental Model

Queue = Controlled FIFO pipe

Insert from back, remove from front.

---

## Interview Traps

- queue is a container adaptor
- No iteration allowed
- Underlying container affects behavior

---

## One-Line Summary

queue enforces FIFO by allowing access only at front and back.
