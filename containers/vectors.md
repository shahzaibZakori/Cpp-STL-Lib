# Vector (C++ STL)

## What is a Vector?

A `vector` is a dynamic array provided by the C++ STL.

- Stored in contiguous memory
- Supports random access
- Automatically manages memory growth

---

## Vector Memory Layout (Contiguous)

[ 10 ][ 20 ][ 30 ][ 40 ]
  ↑     ↑     ↑     ↑
 v[0]  v[1]  v[2]  v[3]

✔ Random access O(1)  
✔ Cache-friendly  

---

## Size vs Capacity

Capacity = 8  
Size     = 5  

[ 1 ][ 2 ][ 3 ][ 4 ][ 5 ][   ][   ][   ]
  ↑                                  ↑
 data start                      reserved space

size()     → number of elements  
capacity() → allocated storage  

---

## How Vector Grows (Reallocation)

Before push_back():

Capacity = 4  
[ A ][ B ][ C ][ D ]

push_back(E) → ❌ No space

----------------------------------

After reallocation (usually doubles):

Capacity = 8  
[ A ][ B ][ C ][ D ][ E ][   ][   ][   ]

⚠️ All elements copied  
⚠️ Old memory destroyed  

---

## Common Operations & Complexity

| Operation | Complexity |
|---------|------------|
| push_back | O(1) amortized |
| pop_back | O(1) |
| access (v[i]) | O(1) |
| insert middle | O(n) |
| erase middle | O(n) |

---

## push_back vs emplace_back

push_back:
Object → Copy/Move → Vector

emplace_back:
Constructed directly inside vector memory

✔ Prefer emplace_back for objects

---

## clear(), erase(), empty()

clear():
- Removes all elements
- Does NOT free memory

erase(it):
- Removes specific element
- Shifts elements left

empty():
- Returns true if size == 0

---

## Freeing Vector Memory

Method 1:
vector<int>().swap(v);

Method 2:
v.shrink_to_fit();  // non-binding

---

## Iterator Invalidation (IMPORTANT)

auto it = v.begin();

Before:
[ 1 ][ 2 ][ 3 ]

push_back(4) → reallocation

After:
[ 1 ][ 2 ][ 3 ][ 4 ]

❌ it now points to old memory

---

## When to Use Vector

Use when:
- Fast random access needed
- Mostly insertion at end
- Cache performance matters

Avoid when:
- Frequent middle insert/delete
- Large data with unpredictable growth

---

## Vector vs Array

| Feature | vector | array |
|------|--------|-------|
| Dynamic size | Yes | No |
| Contiguous | Yes | Yes |
| STL support | Yes | No |
| Memory overhead | Slight | None |

---

## Mental Model

Vector = Array + Automatic Memory Manager

Array:
[ fixed ][ fixed ][ fixed ]

Vector:
[ grow ][ copy ][ destroy ][ repeat ]

---

## Interview Traps

- clear() does NOT free memory
- Reallocation invalidates iterators
- push_back is amortized O(1), not always O(1)
- reserve() can prevent reallocations

---

## One-Line Summary

Vector is fast, cache-friendly, and powerful —  
but expensive when resized or modified in the middle.
