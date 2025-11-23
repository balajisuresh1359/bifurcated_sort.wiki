# Quick Start


Below is the fastest way to start using the package.

---

## ▶️ Basic Usage

```python
from bifurcated_sort import bfc_sort

arr = [15, 3, 8, 1, 12, 6]
bfc_sort(arr)

print(arr)
# Output: [1, 3, 6, 8, 12, 15]

# Returning a New Sorted List
result = bfc_sort([5, 2, 8], inplace=False)
print(result)
# Output: [2, 5, 8]

# Sorting in Reverse Order
result = bfc_sort([5, 2, 8], inplace=False, reverse=True)
print(result)
# Output: [8, 5, 2]

# Using bfc_sorted() (Always returns new array)
from bifurcated_sort import bfc_sorted

arr2 = [2, 1, 32]
result = bfc_sorted(arr2)

print(result)
# Output: [1, 2, 32]

print(arr2)
# Output: [2, 1, 32]   # original unchanged
