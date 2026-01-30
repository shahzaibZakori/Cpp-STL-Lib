# unordered_map (C++ STL)

## What is an unordered_map?

std::unordered_map stores **key–value pairs** using a **hash table**.

- Keys are unique
- No ordering of elements
- Average constant-time operations

---

## Basic Structure

unordered_map<Key, Value>

Each element:

[ key | value ]

Example (logical view):

[ 1 | "A" ]  [ 2 | "B" ]  [ 3 | "C" ]

Actual storage depends on hash function.

---

## Internal Data Structure (Hash Table)

Visual:

Index (Buckets):
0   1   2   3   4

Buckets:
[ ] [ 1 ] [ ] [ 3 ] [ 2 ]

hash(key) → bucket index

---

## Hashing Process

key → hash function → index

Example:

hash(1) → 1  
hash(2) → 4  
hash(3) → 3  

Elements placed into corresponding buckets.

---

## Collision Handling (Chaining)

When two keys map to same bucket:

Bucket 2:
[ (2,"B") ] → [ (7,"G") ]

Visual:

bucket
  ↓
[ key | value ] → [ key | value ]

✔ Linked list (or similar) used internally

---

## Insertion

Insert (4, "D"):

hash(4) → bucket 1

Bucket 1:
[ (1,"A") ] → [ (4,"D") ]

Average complexity: O(1)

---

## Accessing Elements

Using operator[]:

m[key]

Visual:

key → hash → bucket → search → value

⚠️ If key does NOT exist, a new entry is inserted.

---

## find() vs operator[]

find(key):
- Only searches
- Does NOT insert

operator[]:
- Inserts default value if key missing

---

## Rehashing (IMPORTANT)

When load factor increases:

load_factor = size / bucket_count

If too high:
- New buckets allocated
- All elements rehashed

Visual:

Before:
5 buckets → crowded

After rehash:
10 buckets → redistributed

⚠️ Rehashing is expensive  
⚠️ Iterators invalidated  

---

## Time Complexity

| Operation | Average | Worst |
|---------|--------|-------|
| insert | O(1) | O(n) |
| erase | O(1) | O(n) |
| find | O(1) | O(n) |

Worst case happens with poor hash function.

---

## unordered_map vs map (Visual)

unordered_map:
[ ] [ 3 ] [ ] [ 1 ] [ 2 ]

map:
        2
       / \
      1   3

unordered_map:
✔ Faster average access  
❌ No order  

map:
✔ Sorted  
✔ Ordered traversal  

---

## Memory Model

Each element stores:

[ key | value | next pointer ]

Plus:
- Bucket array
- Hash metadata

❌ Higher memory usage than map

---

## When to Use unordered_map

Use when:
- Fast lookup needed
- Order does not matter
- Keys are hashable

Avoid when:
- Sorted data required
- Deterministic iteration order needed

---

## Mental Model

unordered_map = Hash table based dictionary

---

## Interview Traps

- Iteration order is unpredictable
- operator[] inserts if key missing
- Rehashing invalidates iterators
- Worst-case complexity is O(n)

---

## One-Line Summary

unordered_map provides fast key-based access using hashing, without any ordering guarantees.
