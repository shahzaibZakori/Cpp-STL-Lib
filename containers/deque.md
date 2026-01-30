# Deque (Double Ended Queue)

## What is a Deque?

A `deque` allows insertion and deletion from **both ends** efficiently.

- Not stored contiguously
- Uses segmented memory (blocks)
- Random access supported (slower than vector)

---

## Deque Memory Layout (Segmented)

[ Block 1 ] → [ Block 2 ] → [ Block 3 ]

Block 1: [ 1 ][ 2 ][ 3 ]
Block 2: [ 4 ][ 5 ][ 6 ]
Block 3: [ 7 ][ 8 ][ 9 ]

✔ No full reallocation  
✔ Fast front & back operations  

---

## Why Deque Exists

Vector problem:
- push_front() → O(n)

Deque solution:
- push_front() → O(1)
- push_back() → O(1)

---

## push_front & push_back

push_front(0):

[ 0 ][ 1 ][ 2 ][ 3 ] | [ 4 ][ 5 ][ 6 ] | [ 7 ][ 8 ][ 9 ]

push_back(10):

[ 1 ][ 2 ][ 3 ] | [ 4 ][ 5 ][ 6 ] | [ 7 ][ 8 ][ 9 ][ 10 ]

✔ No shifting of all elements

---

## Random Access in Deque

v[i] internally does:

index → block → offset

⚠️ Slower than vector  
⚠️ Still O(1)

---

## Common Operations & Complexity

| Operation | Complexity |
|---------|------------|
| push_back | O(1) |
| push_front | O(1) |
| pop_back | O(1) |
| pop_front | O(1) |
| access (d[i]) | O(1) |
| insert middle | O(n) |

---

## Iterator Invalidation

- Insertion at ends → usually safe
- Insertion in middle → iterators may invalidate

Less dangerous than vector, but not free.

---

## Deque vs Vector (Visual)

Vector:
[ 1 ][ 2 ][ 3 ][ 4 ][ 5 ]

Deque:
[ 1 ][ 2 ] | [ 3 ][ 4 ] | [ 5 ]

---

## When to Use Deque

Use when:
- Frequent push/pop at both ends
- Need random access
- Want to avoid vector reallocation cost

Avoid when:
- Heavy middle insertions
- Cache locality is critical

---

## Mental Model

Deque = Multiple Small Arrays + Smart Indexing

---

## Interview Traps

- Deque is NOT contiguous
- Slower than vector for iteration
- Random access exists but costs more

---

## One-Line Summary

Deque trades cache-friendliness for flexibility at both ends.
