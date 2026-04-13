# Data Structures — Technical Documentation

Detailed documentation for each abstract data type implemented in this project.

---

## Array

An array is one of the most fundamental data structures. It stores elements at contiguous memory locations, each accessible via a unique index starting at zero.

**Time complexities:**

| Operation | Complexity | Reason |
|---|---|---|
| Access by index | O(1) | Direct memory address calculation |
| Insert | O(n) | All subsequent elements must shift right |
| Delete | O(n) | All subsequent elements must shift left |
| Search by index | O(1) | Direct access |
| Search by value | O(n) | Linear scan required |

**When to use:** When the size is known in advance and fast random access is required (matrices, sorting algorithms, other structure implementations).

---

## List (Linked List)

A dynamic sequence of nodes. Each node contains a value and a pointer to the next node. Unlike arrays, the size is not fixed — elements can be inserted or removed without pre-allocating memory.

**Structure:** Each element has an `address` (its own identifier) and stores the address of the next node (`null` for the last element).

**Key difference from array:** No index-based O(1) access — traversal from head is required to reach a specific position.

**When to use:** When the number of elements is unknown or frequently changes, and sequential access is acceptable.

---

## Stack

A LIFO (Last In, First Out) structure. All insertions and removals happen at the same end — the top.

**Analogy:** A stack of plates — you always add and remove from the top.

**Core operations:**

| Operation | Complexity | Description |
|---|---|---|
| Push | O(1) | Add element to top |
| Pop | O(1) | Remove element from top |
| Peek | O(1) | View top element without removing |

**Common applications:** Function call management (call stack), undo/redo history, expression evaluation, backtracking algorithms.

**Limitation:** If implemented with a fixed-size array, overflow can occur when the stack exceeds capacity.

---

## Queue

A FIFO (First In, First Out) structure. Elements enter at the rear and exit from the front.

**Analogy:** A queue of people — the first person in line is served first.

**Core operations:**

| Operation | Complexity | Description |
|---|---|---|
| Enqueue | O(1) | Add element to rear |
| Dequeue | O(1) | Remove element from front |
| Peek | O(1) | View front element without removing |

**Common applications:** Process scheduling in operating systems, print queues, BFS (Breadth-First Search) traversal, task management systems.

**Limitation:** FIFO constraint — no selective access to elements in the middle.

---

## Binary Tree

A hierarchical structure where each node has at most two children: a left child and a right child. This implementation uses **level-order (BFS) insertion** — nodes fill the tree top-to-bottom, left-to-right.

**Structure of a node:**
```
      [index]
    /  value  \
  left       right
```

**Deletion strategy:** When a node is deleted, its value is replaced with the value of the deepest rightmost node, which is then removed. The tree is reindexed after every deletion.

**Supported operations:**

| Operation | Description |
|---|---|
| Insert | Adds node at next BFS-available position |
| Delete | Replaces with deepest rightmost node, then removes |
| Change | Updates the value of a node by index |
| Clear | Removes all nodes, resets tree |

**Constraint:** Maximum of 5 levels (31 nodes total).

**Common applications:** Expression parsing, priority queues (as heaps), hierarchical data representation, decision trees.

---

## Visualization Architecture

Each data structure page follows the same layout:

```
┌──────────────┬────────────────────────────────────┐
│              │                                    │
│   SIDEBAR    │         VISUALIZATION AREA         │
│  (buttons)   │    (DOM elements = structure)      │
│              │                                    │
│   ← back     │                                    │
└──────────────┴────────────────────────────────────┘
```

The visualization area is updated by the `updateVisualization()` function after every operation. It reads the current state of the data structure and re-renders the appropriate HTML elements from scratch.

**DOM rendering approach:**
- Each element in the structure maps to one or more `<div>` elements
- CSS handles layout, colour, and animation
- JavaScript handles state and triggers re-render on every mutation
