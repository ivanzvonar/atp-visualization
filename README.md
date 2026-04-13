# Abstract Data Types Visualization

An interactive web application for visualizing abstract data types (ADTs) and their operations, built with HTML, CSS, and JavaScript. Each data structure is presented with a dedicated page that allows real-time manipulation through built-in operations.

---

## Overview

The project covers the full pipeline from a static data structure concept to an interactive, animated web visualization. Users can insert, delete, search, and update elements across five different data structures and observe how each operation affects the structure in real time.

---

## Project Structure

```
atp-visualization/
│
├── index.html                  # Home page — navigation to all structures
│
├── data-structure/
│   ├── array.html              # Array visualization page
│   ├── list.html               # Linked list visualization page
│   ├── stack.html              # Stack visualization page
│   ├── queue.html              # Queue visualization page
│   └── bin-tree.html           # Binary tree visualization page
│
├── styles/
│   ├── index-style.css         # Home page styles
│   ├── array.css               # Array page styles
│   ├── list.css                # List page styles
│   ├── stack.css               # Stack page styles
│   ├── queue.css               # Queue page styles
│   └── bin-tree.css            # Binary tree page styles
│
├── js/
│   ├── array.js                # Array logic and visualization
│   ├── list.js                 # List logic and visualization
│   ├── stack.js                # Stack logic and visualization
│   ├── queue.js                # Queue logic and visualization
│   └── bin-tree.js             # Binary tree logic and visualization
│
├── docs/
│   └── data-structures.md      # Theoretical documentation for all ADTs
│
└── README.md
```

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and layout |
| CSS3 | Styling, animations, responsive design |
| JavaScript (ES6) | Data structure logic, DOM manipulation, real-time visualization |

No external libraries or frameworks — runs directly in any modern browser.

---

## Data Structures

### Array
A fixed-index collection stored at contiguous memory locations.

| Operation | Time Complexity | Description |
|---|---|---|
| Insert | O(n) | Inserts element at given index; shifts subsequent elements |
| Delete | O(n) | Removes element at given index; shifts subsequent elements |
| Search | O(1) / O(n) | O(1) by index, O(n) by value |
| Update | O(1) | Replaces value at given index |
| Print | O(n) | Lists all elements |

### List (Linked List)
A dynamic sequence of nodes where each node holds a value and a pointer to the next.

| Operation | Description |
|---|---|
| Append | Adds element to end of list |
| Insert | Inserts element at given position |
| Remove | Removes element by value |
| Search | Returns index and address of element by value |
| Count | Counts occurrences of a value |
| Update | Changes value at given index |

### Stack
LIFO (Last In, First Out) structure — all operations happen at the top.

| Operation | Time Complexity | Description |
|---|---|---|
| Push | O(1) | Adds element to the top |
| Pop | O(1) | Removes and returns top element |
| Peek | O(1) | Returns top element without removing it |
| Is Empty | O(1) | Checks whether the stack is empty |
| Size | O(1) | Returns number of elements |

### Queue
FIFO (First In, First Out) structure — elements enter at the rear and exit at the front.

| Operation | Time Complexity | Description |
|---|---|---|
| Enqueue | O(1) | Adds element to the rear (max 5 elements) |
| Dequeue | O(1) | Removes and returns front element |
| Peek | O(1) | Returns front element without removing it |
| Is Empty | O(1) | Checks whether the queue is empty |
| Is Full | O(1) | Checks whether the queue has reached max capacity |
| Size | O(1) | Returns number of elements |

### Binary Tree
A hierarchical structure where each node has at most two children (left and right). Insertion uses level-order (BFS) to fill the tree top-to-bottom, left-to-right. Max depth: 5 levels (31 nodes).

| Operation | Description |
|---|---|
| Insert | Adds node at next available position (level-order) |
| Delete | Replaces deleted node's value with the deepest rightmost node, then removes it |
| Change | Updates value of node at given index |
| Clear | Removes all nodes |

---

## Setup & Usage

No installation required. Open directly in a browser:

```bash
# Clone the repository
git clone https://github.com/ivanzvonar/atp-visualization.git
cd atp-visualization

# Open in browser
open index.html
# or double-click index.html in your file explorer
```

The application runs entirely client-side — no server or build step needed.

---

## Key Concepts

| Term | Description |
|---|---|
| **ADT** | Abstract Data Type — defines what operations a structure supports, not how they are implemented |
| **LIFO** | Last In, First Out — the principle behind stacks |
| **FIFO** | First In, First Out — the principle behind queues |
| **Level-order insertion** | Inserting nodes into a binary tree row by row, left to right |
| **DOM manipulation** | Using JavaScript to dynamically create and update HTML elements |
| **Visualization** | Representing data structure state as interactive HTML elements in real time |

---

## References

- Brown, M. H. (1998). *Algorithm Visualization: The State of the Field.*
- Hundhausen, D. (2000). *The Role of Visual Representation in Algorithm and Data Structure Understanding.*
- Shaffer, M. (2009). *Exploring the Efficacy of Data Structure Visualizations.*
- Stasko, J. T. (1998). *Visualizing Data Structures and Algorithms.*
