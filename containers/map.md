# map (C++ STL)

## What is a map?

std::map stores elements as **key–value pairs** where:
- Keys are **unique**
- Elements are stored in **sorted order**
- Implemented using a **balanced binary search tree** (Red-Black Tree)

---

## Basic Structure

map<Key, Value>

Each element:

[ key | value ]

Example:

[ 3 | "C" ]
[ 1 | "A" ]
[ 2 | "B" ]

Stored internally as:

[ 1 | "A" ] → [ 2 | "B" ] → [ 3 | "C" ]

(sorted by key)

---

## Internal Data Structure (Red-Black Tree)

Visual:

          [ 2 | "B" ]
          /         \
     [ 1 | "A" ]   [ 3 | "C" ]

✔ Self-balancing  
✔ Height ≈ log(n)  

---

## Ordering Rule

- Elements are ordered by **key**
- Default: ascending order
- Comparison uses `<` on keys

Visual:

key1 < key2 < key3

Values do NOT affect ordering.

---

## Insertion

Insert (2, "B"):

Before:
[ 1 | "A" ]   [ 3 | "C" ]

After balancing:

          [ 2 | "B" ]
          /         \
     [ 1 | "A" ]   [ 3 | "C" ]

✔ O(log n)

---

## Accessing Elements

Using key:

m[key]

Visual:

key → tree search → value

⚠️ If key does NOT exist, a new entry is created.

---

## find() vs operator[]

find(key):

- Searches only
- Does NOT insert

operator[]:

- Inserts default value if key missing

---

## Iteration Order

Iteration always follows **sorted order of keys**.

Visual iteration:

[ 1 | "A" ] → [ 2 | "B" ] → [ 3 | "C" ]

---

## Deletion

erase(key):

Before:
[ 1 ] → [ 2 ] → [ 3 ]

After erase(2):
[ 1 ] → [ 3 ]

✔ Tree remains balanced  
✔ O(log n)

---

## Time Complexity

| Operation | Complexity |
|---------|------------|
| insert | O(log n) |
| erase | O(log n) |
| find | O(log n) |
| access | O(log n) |

---

## map vs unordered_map (Visual)

map (tree):
        2
       / \
      1   3

unordered_map (hash):
[  ] [ 3 ] [  ] [ 1 ] [ 2 ]

map:
✔ Sorted  
✔ Ordered iteration  

unordered_map:
✔ Faster average access  
❌ No order  

---

## Memory Model

Each node stores:

[ key | value | left | right | color ]

❌ Extra memory for pointers  
❌ Slower than unordered_map  

---

## When to Use map

Use when:
- Sorted keys required
- Ordered traversal needed
- Range queries (lower_bound, upper_bound)

Avoid when:
- Only fast lookup needed
- Ordering is irrelevant

---

## Mental Model

map = Sorted dictionary using a balanced tree

---

## Interview Traps

- map is NOT hash-based
- operator[] inserts if key missing
- Iteration is always sorted
- Slower than unordered_map for lookups

---

## One-Line Summary

map stores unique keys in sorted order using a self-balancing tree.
