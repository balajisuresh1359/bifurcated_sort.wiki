Welcome to the official documentation for **bifurcated_sort**, a hybrid sorting algorithm that uses two linked lists and a BST-guided insertion strategy to organize data efficiently.

This Wiki gives you a simple, structured view of how the algorithm works, how the package is used, and what each component does.

## 📦 Installation (via pip)

You can install **bifurcated_sort** directly from [PyPI](https://pypi.org/project/bifurcated-sort/):

```bash
pip install bifurcated_sort
```

---

## **What Is bifurcated_sort?**

`bifurcated_sort` is a custom sorting technique that:

* Splits input into **ascending** and **descending** linked lists
* Stores “difficult to place” items in a **pending buffer**
* Uses a **BST (Binary Search Tree)** to speed up nearest-node insertion
* Performs a **two-way merge** to produce the final sorted array

It’s experimental & educational.


https://github.com/user-attachments/assets/3bbda6ee-ecbf-45c7-b72d-7026ad5412a6


---

## **Quick Start**

```python
from bifurcated_sort import bfc_sort

arr = [15, 3, 8, 1, 12, 6]
bfc_sort(arr)
print(arr)
# [1, 3, 6, 8, 12, 15]
```

---

## **High-Level Algorithm Flow**

1. Identify **minimum** and **maximum** values
2. Initialize two linked lists:

   * `asc_list` → starts with min
   * `dsc_list` → starts with max
3. Stream input elements:

   * If value fits ascending or descending end → append
   * If ambiguous → send to pending buffer
4. When pending buffer is full:

   * Insert items into the smaller list using nearest-node position
   * Use BST to speed up lookups
5. Merge asc + reverse(dsc)
6. Sorted output is in-place in the original array

---

## **Internal Components**

* **LinkedList**
  Custom doubly-linked list for fast insertion at known positions.

* **BST**
  Tracks nearest insertion points for pending items.

* **Sorter (bfc_sort)**
  Coordinates classification, insertion, and final merging.

---

## **Useful Links**

* **PyPI:** [https://pypi.org/project/bifurcated-sort](https://pypi.org/project/bifurcated-sort)
* **GitHub Repository:** [https://github.com/balajisuresh1359/bifurcated_sort](https://github.com/balajisuresh1359/bifurcated_sort)
* **Full Documentation:**
  [https://balajisuresh1359.github.io/balaji-area/code/bifurcated_insertion_sort.html](https://balajisuresh1359.github.io/balaji-area/code/bifurcated_insertion_sort.html)