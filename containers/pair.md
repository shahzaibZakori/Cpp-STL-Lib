# pair (C++ STL)

## What is a pair?

std::pair is a simple STL utility that stores exactly two values together as one unit.

- The two values can be of different types
- Stored together in memory
- No dynamic allocation
- Very lightweight

---

## Basic Structure

pair<T1, T2>

[ first | second ]

Example:

pair<int, char>

[ 10 | 'A' ]

---

## Creating a Pair

pair<int, int> p1 = {1, 2};
pair<int, int> p2(3, 4);
auto p3 = make_pair(5, 6);

All produce:

[ x | y ]

---

## Accessing Elements

p.first  
p.second  

Visual:

[ first ] → left value  
[ second ] → right value  

---

## Memory Layout

pair<int, int>

[  int  ][  int  ]

✔ Stored together  
✔ No extra overhead  

---

## Copy and Assignment

pair<int, int> a = {1, 2};
pair<int, int> b = a;

Memory:

a → [ 1 | 2 ]  
b → [ 1 | 2 ]

✔ Value copy (deep copy for value types)

---

## Comparison Rule (IMPORTANT)

Pairs are compared lexicographically.

Order:
1. Compare first
2. If first equal → compare second

Examples:

(1, 5) < (2, 1)  → true  
(1, 5) < (1, 7)  → true  

Visual:

[ a | b ] < [ c | d ]

if a < c → true  
if a == c → b < d  

---

## Sorting Vector of Pairs

vector<pair<int,int>> v;
sort(v.begin(), v.end());

Sorting order:

[ (a1,b1) (a2,b2) (a3,b3) ]

sorted by:
1️⃣ first  
2️⃣ second (if first same)

---

## Nested Pairs

pair<int, pair<int,int>> p;

Visual:

[ first | second ]
          |
          ↓
       [ x | y ]

---

## Pair Inside STL Containers

Vector of pairs:

[ (1,2) ][ (3,4) ][ (5,6) ]

Map internal representation:

map<Key, Value>

[ key | value ]

---

## pair vs struct

struct:
[ a ][ b ]

pair:
[ first ][ second ]

pair:
✔ Quick and generic  
❌ Less readable for complex logic  

---

## Common Use-Cases

✔ Return two values from a function  
✔ Coordinate representation (x, y)  
✔ Key-value storage  
✔ Temporary grouping of values  

---

## Interview Traps

- pair compares lexicographically, not by sum
- Sorting vector<pair> sorts by first automatically
- pair carries no semantic meaning
- Overuse reduces code readability

---

## Mental Model

pair = two values glued together

[ left | right ]

---

## One-Line Summary

pair is a tiny, fast, ordered container for holding exactly two related values.
