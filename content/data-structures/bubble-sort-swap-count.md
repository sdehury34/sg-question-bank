---
title: Counting swaps in bubble sort with early termination on [5, 1, 4, 2, 8]
subject: data-structures
topic: Sorting Algorithms
level: Poly / University
difficulty: Medium
description: Trace an optimised bubble sort on a 5-element array, counting total swaps and the pass on which it terminates early.
date: 2026-07-29
---

## Question

The array `[5, 1, 4, 2, 8]` is sorted using **bubble sort with early termination**: each pass compares adjacent elements and swaps them if out of order, and the algorithm stops as soon as a pass completes with **zero swaps**.

```python
def bubble_sort(arr):
    n = len(arr)
    total_swaps = 0
    for i in range(n - 1):
        swapped = 0
        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped += 1
                total_swaps += 1
        if swapped == 0:
            break
    return arr, total_swaps
```

1. How many swaps are performed in total?
2. After how many passes does the algorithm terminate?

## Solution

**Pass 1 (i = 0):** compare elements at indices 0–3 of `[5, 1, 4, 2, 8]`.

- \(5 > 1\): swap → `[1, 5, 4, 2, 8]`
- \(5 > 4\): swap → `[1, 4, 5, 2, 8]`
- \(5 > 2\): swap → `[1, 4, 2, 5, 8]`
- \(5 > 8\)? No — no swap.

End of pass 1: `[1, 4, 2, 5, 8]`, 3 swaps.

**Pass 2 (i = 1):** compare elements at indices 0–2 of `[1, 4, 2, 5, 8]`.

- \(1 > 4\)? No.
- \(4 > 2\): swap → `[1, 2, 4, 5, 8]`
- \(4 > 5\)? No — no swap.

End of pass 2: `[1, 2, 4, 5, 8]`, 1 swap.

**Pass 3 (i = 2):** compare elements at indices 0–1 of `[1, 2, 4, 5, 8]`.

- \(1 > 2\)? No.
- \(2 > 4\)? No.

Zero swaps in this pass, so the algorithm **terminates early** after pass 3 (it does not run the remaining passes that plain bubble sort would, since the array is already confirmed sorted).

**Total swaps:** \(3 + 1 + 0 = 4\).

**Verification by running the code:**

```
input:  [5, 1, 4, 2, 8]
sorted: [1, 2, 4, 5, 8]
total swaps: 4
pass 1 -> 3 swaps -> [1, 4, 2, 5, 8]
pass 2 -> 1 swap  -> [1, 2, 4, 5, 8]
pass 3 -> 0 swaps -> [1, 2, 4, 5, 8]  (early exit)
```

This matches the hand trace exactly, and the output `[1, 2, 4, 5, 8]` is correctly sorted in ascending order.

**Common mistake:** assuming bubble sort on a 5-element array always needs \(n - 1 = 4\) passes. Without the early-termination check, the algorithm would run a wasted 4th pass over an already-sorted array; with the check (`if swapped == 0: break`), it correctly stops after pass 3.

## Answer

1. Total swaps = **4**.
2. The algorithm terminates after **3 passes** (a 4th pass is never run, since pass 3 makes zero swaps).
