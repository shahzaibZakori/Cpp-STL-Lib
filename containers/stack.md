# stack (C++ STL)

## What is a Stack?

std::stack is a container adaptor that follows **LIFO** (Last In, First Out).

- Access only from the top
- No iterators
- No random access
- Built on top of another container

---

## Stack Concept (LIFO)

Push order:
1 → 2 → 3 → 4

Pop order:
4 → 3 → 2 → 1

Visual:

[ 4 ]  ← top
[ 3 ]
[ 2 ]
[ 1 ]

---

## Stack Interface

Available operations:

top()  
push()  
pop()  
empty()  
size()  

❌ No begin() / end()  
❌ No indexing  

---

## Underlying Container

Default:

std::stack<T>  → uses std::deque<T>

Possible containers:
- deque (default)
- vector
- list

Visual:

stack
  ↓
[ container ]

---

## Memory Model

Using deque internally:

[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ]

top() points to the last element

✔ Efficient push/pop  
✔ No full reallocation  

---

## push() Operation

push(6):

Before:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ]

After:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ][ 6 ]

---

## pop() Operation

pop():

Before:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ][ 6 ]

After:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ]

---

## Time Complexity

| Operation | Complexity |
|---------|------------|
| push | O(1) |
| pop | O(1) |
| top | O(1) |
| size | O(1) |

---

## Stack vs Vector (Visual)

Vector:
[ 1 ][ 2 ][ 3 ][ 4 ]
  ↑  ↑  ↑  ↑  (random access)

Stack:
[ 4 ]
[ 3 ]
[ 2 ]
[ 1 ]
  ↑
 only top accessible

---

## When to Use Stack

Use when:
- LIFO behavior needed
- Undo/redo operations
- Expression evaluation
- DFS traversal

Avoid when:
- Need iteration
- Need random access
- Need middle operations

---

## Stack Limitations

- Cannot traverse
- Cannot access bottom
- Strict access control

✔ Design-enforced discipline

---

## Mental Model

Stack = Controlled access container

Only touch the top.

---

## Interview Traps

- stack is NOT a container, it's a container adaptor
- No iterators allowed
- Underlying container matters
- vector-based stack may reallocate

---

## One-Line Summary

stack enforces LIFO by allowing access to only one end: the top.
