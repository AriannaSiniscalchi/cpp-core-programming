# 🟦 C++ Core Programming Projects
> *Computer Engineering Coursework • University of Bergamo (UniBG)*

---

### 💻 Overview
This repository collects procedural C++ exercises, algorithmic utilities, and laboratory assignments from the first-year programming module. It progresses from basic control flow and input validation to C-style string manipulation, `struct`-based records, linked/dynamic structures, and introductory tree/graph-style exercises.

---

### 🛠️ Technical Stack & Core Concepts

| Category | Topics Implemented |
| :--- | :--- |
| **🟢 Procedural Logic** | Control structures (`switch-case`), loops (`do-while`, `while`), modular functions, and parameter passing. |
| **🔵 Data Structures** | Static arrays, matrix operations, records (`struct`), and in-memory lookups. |
| **🟠 Memory & Pointers** | Low-level string handling with `char *`, pointer arithmetic, and dynamic allocation (`new`). |
| **🟡 Trees & Recursion** | Recursive traversal patterns and pointer-based node structures. |

---

### 📂 Detailed File Index

#### 📄 Calcolatrice.cpp
> **Core Focus:** `switch`, `fixed`, `setprecision`
- **Description:** Interactive CLI calculator operating on bounded inputs and core arithmetic operations.
- **Technical Details:** `switch-case` dispatch, explicit `static_cast<double>`, formatted output, and division-by-zero guards.

#### 📄 Convertitore_temperature.cpp
> **Core Focus:** `while`, `setw`, Input Validation
- **Description:** Generates Celsius-to-Fahrenheit conversion tables over a user-defined range and step.
- **Technical Details:** Range/threshold checks and tabular alignment via `<iomanip>`.

#### 📄 Array.cpp
> **Core Focus:** Arrays, Frequency Counts, Math
- **Description:** Statistical and numeric operations over a 50-element array populated in the `1–100` range.
- **Technical Details:** Min/max lookup, mean calculation, frequency-based mode estimation, and threshold filtering (`fabs`).

#### 📄 Strings.cpp
> **Core Focus:** Pointers (`char *`), `<cstring>`
- **Description:** Menu-driven utilities for C-strings (reversal, casing, whitespace cleanup, word counting).
- **Technical Details:** Pointer arithmetic, null-terminator (`\0`) handling, and ASCII-level checks.

#### 📄 Structs_1.cpp
> **Core Focus:** `struct`, Arrays of Structs, Input Hygiene
- **Description:** Lightweight in-memory simulation mapping student records and exam scores.
- **Technical Details:** Key-based lookups (`Matricola`) across nested loops and stream clearing with `cin.ignore`.

#### 📄 SalesFilter.cpp
> **Core Focus:** Linked List, Filtering, Thresholds
- **Description:** Evaluates online vs. in-store sales records to isolate underperforming items.
- **Technical Details:** Dynamic/list traversal and multi-condition revenue filtering.

#### 📄 List.cpp *(Binary Tree)*
> **Core Focus:** Dynamic Nodes, Recursion
- **Description:** Pointer-based node structure (`left` / `right` links) with recursive traversal routines.
- **Notes:** File name reflects the original lab assignment; verify whether the implementation is strictly a binary search tree or a general recursive tree before citing it in interviews.

---

### 🚀 Compilation & Execution Guide

Each source file is intended to be compiled standalone with a `C++11` (or newer) compiler:

```bash
git clone https://github.com/AriannaSiniscalchi/cpp-core-programming.git
cd cpp-core-programming
g++ -std=c++17 -Wall -Wextra -pedantic Calcolatrice.cpp -o calcolatrice
./calcolatrice
