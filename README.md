# 🧠 DSA Visual Studio

An interactive, zero-dependency learning lab for **Data Structures, Sorting, and Searching Algorithms** — built to make what happens **under the hood in memory** visible, intuitive, and directly linked to real code.

🔗 **Live Demo:** `https://<your-username>.github.io/dsa-visual-studio/`

> *(Tip: Replace this line with a screenshot or short GIF of the visualizer in action!)*

---

## ✨ Why This Project?

Learning Data Structures & Algorithms can feel abstract because most of the complexity happens invisibly in memory — shifting contiguous blocks, rewiring node pointers, wrapping around circular buffers, or branching through recursion trees.

**DSA Visual Studio** bridges the gap between theory and implementation by syncing **memory-level animations**, **live JavaScript & C++17 code tracing**, and **step-by-step plain-English explanations** in one workspace.

---

## 🚀 Key Features

- **🔗 Synced Live Code Tracer (JavaScript & C++17):** Every animation step highlights the exact executing lines side-by-side in both JS and C++, complete with syntax highlighting, one-click copy, and a **Dock (`📌`)** mode to keep code pinned while watching the animation.
- **📖 Live Execution Explanation & Variable Watch:** Real-time breakdown of *what the code is doing*, *what you see in the visual stage*, live variable values, and execution stage hit counters.
- **🧩 Memory-Level Visualizations:**
  - Contiguous hex memory addresses (`0x1000`, `0x1004`, ...) and element shifting in **Arrays**
  - Scattered node addresses and `next` pointer rewiring in **Linked Lists**
  - Modulo (`%`) wrap-around in **Circular Queues** (Ring + Array view)
  - Collision resolution via **Separate Chaining** vs. **Quadratic Probing** (with `DELETED` tombstones and >60% auto-resize)
  - Synced Tree ↔ Array view with hoverable parent/child index formulas in **Max Heap** & **Heap Sort**
  - Live **Recursion Trees** comparing `O(n)` temporary arrays (`l[]`, `r[]`) in **Merge Sort** vs. `O(1)` in-place partitions in **Quick Sort**
- **📈 Interactive Big-O Growth Simulator:** Drag the input size slider (`n`) to compare `O(1)`, `O(log n)`, `O(n)`, `O(n log n)`, and `O(n²)` operation counts in real time.
- **🎮 Full Playback Control:** Play/Pause, Step Forward/Back, timeline scrubber, speed slider, custom input arrays/targets, Dark/Light theme toggle, and keyboard shortcuts (`Space`, `←`, `→`).
- **⚡ Zero Dependencies:** Runs in a single standalone HTML file using vanilla HTML5, CSS3, SVG, and JavaScript — no build tools or installation required.

---

## 📚 Covered Topics (15 Interactive Labs)

### Data Structures (7)
| Structure | Key Operations Visualized | Time Complexity (Typical) |
| :--- | :--- | :--- |
| **Array** | Direct Access, `push`, `pop`, `splice` insert/delete, `unshift`, `shift`, `indexOf` | Access `O(1)` · Mid Insert/Delete `O(n)` |
| **Stack (LIFO)** | `push`, `pop`, `peek`, `search`, Overflow / Underflow | Push / Pop / Peek `O(1)` |
| **Circular Queue (FIFO)** | `enqueue`, `dequeue`, `peek`, Modulo Wrap-Around | Enqueue / Dequeue `O(1)` |
| **Linked List** | `insertFirst`, `insertLast`, `insertAtPosition`, `deleteFirst/Last/ByValue`, `findNode` | Head `O(1)` · Tail / Search `O(n)` |
| **Binary Search Tree** | `insert`, `search`, `deleteByValue` (3 cases), `findMin/Max`, Pre/In/Post-Order, Skewed Tree | Avg `O(log n)` · Worst `O(n)` |
| **Hash Table** | `hash`, `insert`, `get`, `delete` (Separate Chaining & Quadratic Probing) | Avg `O(1)` · Worst `O(n)` |
| **Max Heap** | `insert` (`heapifyUp`), `extractMax` (`heapifyDown`), `peek`, Index Formulas | Peek `O(1)` · Insert / Extract `O(log n)` |

### Sorting Algorithms (6)
| Algorithm | Best | Average | Worst | Space | Special Visualization |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Selection Sort** | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` | Active minimum tracker |
| **Bubble Sort** | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Early-exit optimization preset |
| **Insertion Sort** | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Lifted held key card |
| **Merge Sort** | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` | Live recursion tree + temp `l[]` & `r[]` memory tray |
| **Quick Sort** | `O(n log n)` | `O(n log n)` | `O(n²)` | `O(1)`* | Live in-place partition tree + worst-case preset |
| **Heap Sort** | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(1)` | Synced live binary heap tree + array bars |

### Searching Algorithms (2)
| Algorithm | Best | Average / Worst | Requires Sorted Array? |
| :--- | :---: | :---: | :---: |
| **Linear Search** | `O(1)` | `O(n)` | No |
| **Binary Search** | `O(1)` | `O(log n)` | Yes (with half-elimination funnel) |

---

## 🛠️ Tech Stack

- **HTML5 & SVG** — Interactive trees, circular rings, and Big-O curves
- **CSS3** — Responsive layout, CSS Grid/Flexbox, custom dark/light theming
- **Vanilla JavaScript (ES6+)** — Step generators, live code tracer engine, custom JS & C++ syntax highlighters

---

## 💻 Run Locally

No installation or build steps needed:

```bash
git clone [https://github.com/](https://github.com/)<your-username>/dsa-visual-studio.git
cd dsa-visual-studio
```

Open `index.html` directly in any modern browser.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause animation |
| `→` (Right Arrow) | Step Forward |
| `←` (Left Arrow) | Step Back |

---

## 🗺️ Planned Improvements

- [ ] Graph Algorithms (BFS, DFS, Dijkstra's Shortest Path)
- [ ] Self-Balancing Trees (AVL / Red-Black Tree rotations)
- [ ] Doubly Linked List & Min Heap modes

---

## 🤝 Feedback & Contributions

Feedback, bug reports, and feature ideas are always welcome! Feel free to open an issue or submit a pull request.

## 👤 Author

**Mahmoud Jamal**  
- LinkedIn: www.linkedin.com/in/mahmood-jamal
- GitHub: `https://github.com/MahmoudGamalijw8
