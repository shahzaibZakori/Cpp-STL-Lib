# List (Doubly Linked List)

## What is a List?

A `list` is a **doubly linked list**.

- Non-contiguous memory
- No random access
- Fast insertion & deletion anywhere

---

## List Node Structure

[ prev | data | next ]

Each element is a separate node.

---

## List Memory Layout

[ A ] ⇄ [ B ] ⇄ [ C ] ⇄ [ D ]

Each node:
- Allocated separately
- Connected via pointers

❌ No contiguous memory

---

## Insertion in Middle (O(1))

Before:
[ A ] ⇄ [ B ] ⇄ [ C ]

Insert X between B and C:

[ A ] ⇄ [ B ] ⇄ [ X ] ⇄ [ C ]

✔ No shifting  
✔ Just pointer updates  

---

## Deletion in Middle (O(1))

[ A ] ⇄ [ B ] ⇄ [ C ] ⇄ [ D ]

Erase C:

[ A ] ⇄ [ B ] ⇄ [ D ]

✔ Constant time (with iterator)

---

## Traversal Cost

To reach element at index i:

Start → move node by node

⚠️ O(n) traversal  
⚠️ No v[i] allowed  

---

## Common Operations & Complexity

| Operation | Complexity |
|---------|------------|
| push_front | O(1) |
| push_back | O(1) |
| insert (with iterator) | O(1) |
| erase (with iterator) | O(1) |
| access by index | O(n) |

---

## Iterator Stability (IMPORTANT)

✔ Inserting elements → iterators remain valid  
✔ Deleting other elements → iterators remain valid  

(list iterators are VERY stable)

---

## Cache Performance (Bad)

Memory:
[ node ]    [ node ]        [ node ]
   ↑            ↑              ↑
 scattered in heap

❌ Cache misses  
❌ Slower iteration  

---

## List vs Vector (Visual)

Vector:
[ A ][ B ][ C ][ D ]

List:
[ A ] ⇄ [ B ] ⇄ [ C ] ⇄ [ D ]

---

## When to Use List

Use when:
- Frequent insert/delete in middle
- Iterator stability is critical
- No need for random access

Avoid when:
- Fast traversal needed
- Memory efficiency matters
- Cache performance is important

---

## Mental Model

List = Nodes + Pointers + Flexibility

---

## Interview Traps

- list is NOT cache-friendly
- No random access
- Extra memory for pointers
- Slower than vector in most real cases

---

## One-Line Summary

List gives O(1) insertion anywhere, but pays heavily in speed and memory.
