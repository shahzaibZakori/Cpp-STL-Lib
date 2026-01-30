<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=26&duration=3000&color=0A0A0A&center=true&vCenter=true&width=900&height=60&lines=STL+Cheat+Sheet;C%2B%2B+STL+Made+Easy" alt="STL Typing" />
</p>

![STL Guide](https://img.shields.io/badge/guide-STL-blue?style=for-the-badge)
![C++ Version](https://img.shields.io/badge/C%2B%2B-17%2F20%2F23-orange?style=for-the-badge)
![Learning](https://img.shields.io/badge/learning-fast-green?style=for-the-badge)

> Concise, visual, and example-driven notes to learn the C++ Standard Template Library (STL).

---

## Contents

- [Quick Start](#quick-start)
- [Visual Index](#visual-index)
- [Common Patterns](#common-patterns)
- [Quick Reference Table](#quick-reference-table)
- [Learning Path](#learning-path)
- [Files & Deep Dives](#files--deep-dives)
- [Contributing](#contributing)

---

## Quick Start

1. Pick a container in the Visual Index below.
2. Read the short explanation and example.
3. Open the deep-dive note for that topic (linked).

If you know basic C++, dive into the examples and run them. The notes are structured from easy → advanced.

---

## Visual Index

Each card shows the container/algorithm, its purpose, and a tiny animated hint.

- **Vectors** — dynamic arrays, random access, end-efficient.

  ![typing](https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=14&duration=2000&color=444444&center=true&vCenter=true&width=420&height=30&lines=push_back();pop_back();at();size();)  
  File: [containers/vectors.md](containers/vectors.md)

- **Deque** — double-ended queue, fast push/pop at both ends.

  ![typing](https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=14&duration=2000&color=444444&center=true&vCenter=true&width=420&height=30&lines=push_front();push_back();pop_front();)  
  File: [containers/deque.md](containers/deque.md)

- **List** — doubly-linked list, stable iterators, cheap splices.

  ![typing](https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=14&duration=2000&color=444444&center=true&vCenter=true&width=420&height=30&lines=splice();remove();insert();)  
  File: [containers/list.md](containers/list.md)

- **Stack / Queue / Priority Queue** — LIFO, FIFO, and heap-based priority containers.

  File: [containers/stack.md](containers/stack.md) · [containers/queue.md](containers/queue.md) · [containers/priority_queue.md](containers/priority_queue.md)

- **Set / Map / Unordered_Map** — ordered and hash-based associative containers.

  File: [containers/set.md](containers/set.md) · [containers/map.md](containers/map.md) · [containers/unordered_map.md](containers/unordered_map.md)

---

## Common Patterns (with tiny examples)

- Vectors: accumulate, iterate, reserve

```cpp
#include <vector>
#include <algorithm>
#include <iostream>

int main() {
    std::vector<int> v;
    v.reserve(8);
    for (int i=1;i<=5;++i) v.push_back(i);
    std::for_each(v.begin(), v.end(), [](int x){ std::cout<<x<<' '; });
}
```

- Binary search (sorted sequences): use `std::binary_search`, `std::lower_bound` and `std::upper_bound`.

```cpp
#include <vector>
#include <algorithm>

bool contains(const std::vector<int>& a, int key){
    return std::binary_search(a.begin(), a.end(), key);
}
```

- Maps: lookup, insert-or-update

```cpp
#include <map>

std::map<std::string,int> cnt;
cnt["apple"]++; // insert or increment
```

---

## Quick Reference Table

| Container / Algorithm | Header | When to use | Complexity (typical) |
|---|---|---|---|
| `std::vector` | `<vector>` | Dynamic array, random access | O(1) push_back amortized, O(1) access |
| `std::deque` | `<deque>` | Double-ended queue | O(1) push/pop both ends |
| `std::list` | `<list>` | Stable iterators, frequent splices | O(1) insert/erase given iterator |
| `std::set` | `<set>` | Ordered unique keys | O(log n) insert/find |
| `std::unordered_map` | `<unordered_map>` | Hash-based lookup | O(1) average lookup |
| `std::priority_queue` | `<queue>` | Top-k / heap operations | O(log n) push/pop |
| `std::sort` (algo) | `<algorithm>` | General-purpose sort | O(n log n) |
| `std::binary_search` | `<algorithm>` | Search in sorted sequence | O(log n) |

---

## Learning Path

1. `std::vector` — arrays and iteration. See [containers/vectors.md](containers/vectors.md).
2. `std::map` / `std::unordered_map` — associative containers. See [containers/map.md](containers/map.md) and [containers/unordered_map.md](containers/unordered_map.md).
3. Sequence adapters: `stack`, `queue`, `priority_queue`.
4. Algorithms: `sort`, `partial_sort`, `nth_element`, `binary_search` (see [algorithms/sorting.md](algorithms/sorting.md) and [algorithms/searching.md](algorithms/searching.md)).
5. Iterators & ranges: read [iterators/iterators.md](iterators/iterators.md).

---

## Files & Deep Dives

- Algorithms: [algorithms/sorting.md](algorithms/sorting.md), [algorithms/searching.md](algorithms/searching.md), [algorithms/binary_search.md](algorithms/binary_search.md)
- Containers: [containers](containers)
- Iterators: [iterators/iterators.md](iterators/iterators.md)
- Extra tricks: [extras/common_tricks.md](extras/common_tricks.md)

---

## How to use this repo locally

- Open the note you want, e.g. `containers/vectors.md`.
- Run the example snippets (each note contains copyable minimal examples).

If you want I can add a tiny CMake or single-file runner to compile and run examples; tell me which folder to target.

---

## Contributing

- Keep notes concise and example-first.
- Add a short example, a complexity summary, and one visual hint to each file.

---
