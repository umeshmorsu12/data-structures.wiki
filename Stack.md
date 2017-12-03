Stacks are 
* Last In First Out data structure (LIFO)

## Big O performance

| Operation | Time Complexity | Space Complexity
| --- | :--- | --- |
| Add | **Average:** O(1);  **Worst:** O(1) | **Worst:** O(n) |
| Delete | **Average:** O(1);  **Worst:** O(1) | **Worst:** O(n) |
| Search | **Average:** O(n);  **Worst:** O(n) | **Worst:** O(n) |
| Access | **Average:** O(n);  **Worst:** O(n) | **Worst:** O(n) |

## Implementation

Java based implementations are found here
* [Array Based](https://github.com/umeshmorsu12/data-structures/blob/master/src/com/morsu/datastructures/StackArrayBased.java)
* [LinkedList Based](https://github.com/umeshmorsu12/data-structures/blob/master/src/com/morsu/datastructures/Stack.java)

## Psudocode
### Array Based

```
structure stack:
    maxsize : integer
    top : integer
    items : array of item

procedure initialize(stk : stack, size : integer):
    stk.items ← new array of size items, initially empty
    stk.maxsize ← size
    stk.top ← 0

procedure push(stk : stack, x : item):
    if stk.top = stk.maxsize:
        report overflow error
    else:
        stk.items[stk.top] ← x
        stk.top ← stk.top + 1

procedure pop(stk : stack):
    if stk.top = 0:
        report underflow error
    else:
        stk.top ← stk.top − 1
        r ← stk.items[stk.top]
```

### LinkedList Based

```
structure frame:
    data : item
    next : frame or nil

structure stack:
    head : frame or nil
    size : integer

procedure initialize(stk : stack):
    stk.head ← nil
    stk.size ← 0
Pushing and popping items happens at the head of the list; overflow is not possible in this implementation (unless memory is exhausted):

procedure push(stk : stack, x : item):
    newhead ← new frame
    newhead.data ← x
    newhead.next ← stk.head
    stk.head ← newhead
    stk.size ← stk.size + 1

procedure pop(stk : stack):
    if stk.head = nil:
        report underflow error
    r ← stk.head.data
    stk.head ← stk.head.next
    stk.size ← stk.size - 1
    return r
```
