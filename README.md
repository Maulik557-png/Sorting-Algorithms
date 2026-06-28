# Sorting Algorithms — Placement Cheat Sheet

## Quick Reference Table

| Algorithm      | Best         | Average      | Worst        | Space     | Stable | In-place |
|----------------|--------------|--------------|--------------|-----------|--------|----------|
| Bubble Sort    | O(n)         | O(n²)        | O(n²)        | O(1)      | Yes    | Yes      |
| Selection Sort | O(n²)        | O(n²)        | O(n²)        | O(1)      | No     | Yes      |
| Insertion Sort | O(n)         | O(n²)        | O(n²)        | O(1)      | Yes    | Yes      |
| Merge Sort     | O(n log n)   | O(n log n)   | O(n log n)   | O(n)      | Yes    | No       |
| Quick Sort     | O(n log n)   | O(n log n)   | O(n²)        | O(log n)  | No     | Yes      |
| Heap Sort      | O(n log n)   | O(n log n)   | O(n log n)   | O(1)      | No     | Yes      |
| Shell Sort     | O(n log n)   | O(n^1.25)*   | O(n²)        | O(1)      | No     | Yes      |
| Counting Sort  | O(n + k)     | O(n + k)     | O(n + k)     | O(n + k)  | Yes    | No       |
| Radix Sort     | O(nk)        | O(nk)        | O(nk)        | O(n + k)  | Yes    | No       |
| Bucket Sort    | O(n + k)     | O(n + k)     | O(n²)        | O(n + k)  | Yes    | No       |

*Shell sort's average complexity depends on the gap sequence used.

> **n** = number of elements, **k** = range of input values / number of buckets / digits (context-dependent)

---

## 1. Bubble Sort
**Core idea:** Repeatedly compare adjacent elements and swap if out of order. Largest element "bubbles" to the end each pass.
- After pass *i*, the last *i* elements are guaranteed sorted.
- Add an early-exit flag: if no swaps happen in a pass, array is already sorted → best case O(n).
- **Interview angle:** Rarely asked to implement, but commonly asked "why is it bad?" (too many swaps, poor cache use).

## 2. Selection Sort
**Core idea:** Find the minimum element in the unsorted part, swap it to the front. Repeat.
- Always O(n²) comparisons regardless of input — no best case improvement.
- Fewer swaps than bubble sort (at most n swaps), useful when swap cost is high (e.g., large objects).
- Not stable (swapping can reorder equal elements).

## 3. Insertion Sort
**Core idea:** Build the sorted array one element at a time — pick the next element and insert it into its correct position among the already-sorted prefix.
- Best case O(n) when array is nearly sorted — this is why it's used as the base case in hybrid sorts (e.g., inside merge sort/quicksort for small subarrays, and in Timsort).
- **Interview angle:** "Best sort for a nearly-sorted or small array" → Insertion Sort.

## 4. Merge Sort
**Core idea:** Divide the array into halves, recursively sort each half, then merge the two sorted halves.
- Guaranteed O(n log n) in all cases — very predictable.
- Needs O(n) extra space for the merge step → not in-place.
- **Best for:** linked lists (no random access needed, merging is O(1) extra space there), external sorting (huge files that don't fit in memory).
- Stable — preserves relative order of equal elements.

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

## 5. Quick Sort
**Core idea:** Pick a pivot, partition the array so smaller elements go left and larger go right, then recursively sort each side.
- Average O(n log n), but worst case O(n²) if pivot choices are consistently bad (e.g., always picking smallest/largest on a sorted array).
- Randomized pivot or median-of-three avoids the worst case in practice.
- In-place, but **not stable** (partitioning swaps elements around).
- **Interview angle:** Most frequently asked to implement from scratch (know the Lomuto and Hoare partition schemes).

```python
def quick_sort(arr, low, high):
    if low < high:
        pivot_idx = partition(arr, low, high)
        quick_sort(arr, low, pivot_idx - 1)
        quick_sort(arr, pivot_idx + 1, high)

def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```

## 6. Heap Sort
**Core idea:** Build a max-heap from the array, repeatedly extract the max element (swap root with last, shrink heap, re-heapify).
- O(n log n) guaranteed in all cases, O(1) extra space (in-place).
- Not stable. Slower in practice than quicksort due to poor cache locality, but worst-case guarantee makes it attractive.
- **Interview angle:** Also the basis for "find k largest/smallest elements" and priority queue questions.

```python
def heap_sort(arr):
    n = len(arr)
    for i in range(n // 2 - 1, -1, -1):
        heapify(arr, n, i)
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify(arr, i, 0)

def heapify(arr, n, i):
    largest = i
    l, r = 2 * i + 1, 2 * i + 2
    if l < n and arr[l] > arr[largest]: largest = l
    if r < n and arr[r] > arr[largest]: largest = r
    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify(arr, n, largest)
```

## 7. Shell Sort
**Core idea:** Generalized insertion sort — compare elements far apart (a "gap") first, shrinking the gap each pass until gap = 1 (plain insertion sort).
- Improves on insertion sort by moving elements long distances early, reducing total shifts.

## 8. Counting Sort
**Core idea:** Count occurrences of each distinct value, then reconstruct the sorted array using those counts. No comparisons at all.
- Only works for discrete/integer keys within a known small range **k**.
- O(n + k) — extremely fast when k is small, but bad when k >> n.
- Used as a subroutine inside Radix Sort.

## 9. Radix Sort
**Core idea:** Sort numbers digit by digit (least significant to most significant), using a stable sort (usually counting sort) at each digit position.
- O(nk) where k = number of digits. Great for fixed-width integers or strings.
- **Interview angle:** "Sort without comparisons" → Counting/Radix sort.

## 10. Bucket Sort
**Core idea:** Distribute elements into buckets based on value range, sort each bucket individually (often with insertion sort), then concatenate.
- Works best when input is uniformly distributed over a range.
- Worst case O(n²) if all elements land in one bucket.

---

## Interview Quick-Hit Notes

- **Comparison-based sorts** (bubble, selection, insertion, merge, quick, heap, shell) have a theoretical lower bound of **O(n log n)** — you cannot beat this with comparisons alone.
- **Non-comparison sorts** (counting, radix, bucket) can beat O(n log n) by exploiting structure in the data (range, digits).
- **Stable sort needed?** → Merge Sort, Insertion Sort, Counting Sort, Radix Sort, Bubble Sort.
- **Strict O(1) space + O(n log n) time?** → Heap Sort (Quick Sort needs O(log n) for the recursion stack).
- **Sorting a linked list?** → Merge Sort (no random access penalty, easy O(1) extra space for merging).
- **Nearly sorted / small array (< ~10-20 elements)?** → Insertion Sort.
- **What do real languages use?**
  - Python's `sort()`/`sorted()` → Timsort (hybrid of merge sort + insertion sort).
  - Java's `Arrays.sort()` → Dual-pivot Quicksort for primitives, Timsort for objects.
  - C++ STL `sort()` → Introsort (Quicksort → falls back to Heapsort if recursion too deep → Insertion sort for small partitions).
- **Why does Quick Sort beat Merge Sort in practice despite same average complexity?** Better cache locality, in-place (no extra memory allocation), lower constant factor.
- **Common follow-ups:** implement quicksort iteratively (using an explicit stack), find kth smallest/largest using quickselect (O(n) average), count inversions using merge sort.
