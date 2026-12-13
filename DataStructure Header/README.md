# DataStructure.h — Generic Data-Structure Library (C++)

Template-based header with: **Singly**, **Doubly**, **Singly Circular** and **Doubly Circular** linked lists (insert/delete first, last, at position; display; count), plus **Queue** and **Stack**.

```cpp
#include "DataStructure.h"
Singly<int> s;  s.InsertFirst(10);  s.InsertLast(20);  s.InsertAtPos(111, 2);  s.Display();
Stack<int> st;  st.Push(10);  st.Display();
```
`Test.cpp` shows usage. Build: `g++ Test.cpp -o test && ./test`

**Concepts:** templates, pointers, dynamic memory, class design.
> Note: the queue class is spelled `Queuee` in the source.
