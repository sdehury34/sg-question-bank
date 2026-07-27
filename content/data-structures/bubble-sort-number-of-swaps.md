---
title: Number of swaps needed to bubble sort the array [5, 1, 4, 2, 8]
subject: data-structures
topic: Sorting Algorithms
level: Poly / University
difficulty: Medium
description: Trace bubble sort pass by pass on a 5-element array and count the total number of adjacent swaps needed to sort it.
date: 2026-07-28
---

## Question

Consider the array \([5, 1, 4, 2, 8]\). Using the standard **bubble sort** algorithm (compare each pair of adjacent elements left to right, swap if the left is greater, and stop early once a full pass makes no swaps), trace the array after each pass and state the total number of swaps performed.

```
for i in range(n - 1):
    swapped = False
    for j in range(n - 1 - i):
        if a[j] > a[j + 1]:
            a[j], a[j + 1] = a[j + 1], a[j]
            swapped = True
    if not swapped:
        break
```

## Solution

**Pass 1** (compare indices 0–3, i.e. \(j = 0,1,2,3\)):

| Compare | Action | Array |
|---|---|---|
| 5, 1 | swap | [1, 5, 4, 2, 8] |
| 5, 4 | swap | [1, 4, 5, 2, 8] |
| 5, 2 | swap | [1, 4, 2, 5, 8] |
| 5, 8 | no swap | [1, 4, 2, 5, 8] |

End of pass 1: \([1, 4, 2, 5, 8]\), **3 swaps**.

**Pass 2** (compare indices 0–2):

| Compare | Action | Array |
|---|---|---|
| 1, 4 | no swap | [1, 4, 2, 5, 8] |
| 4, 2 | swap | [1, 2, 4, 5, 8] |
| 4, 5 | no swap | [1, 2, 4, 5, 8] |

End of pass 2: \([1, 2, 4, 5, 8]\), **1 swap**.

**Pass 3** (compare indices 0–1):

| Compare | Action | Array |
|---|---|---|
| 1, 2 | no swap | [1, 2, 4, 5, 8] |
| 2, 4 | no swap | [1, 2, 4, 5, 8] |

No swaps occurred in pass 3, so the `swapped` flag stays `False` and the algorithm terminates early — the array is already sorted.

**Total swaps** = \(3 + 1 + 0 = 4\).

**Check by running the algorithm:** stepping through the code above with `a = [5, 1, 4, 2, 8]` produces the same intermediate arrays `[1, 4, 2, 5, 8]` → `[1, 2, 4, 5, 8]` and a final sorted array `[1, 2, 4, 5, 8]` after exactly 4 swaps, confirming the trace.

**Common mistake:** counting *comparisons* instead of *swaps* (there are 4 + 3 = 7 comparisons across the first two passes alone), or forgetting the early-exit optimisation and running all \(n-1 = 4\) passes regardless — the swap count is unaffected, but students often wrongly report the wasted 4th pass as containing swaps.

## Answer

Final sorted array: \([1, 2, 4, 5, 8]\). Total number of swaps: **4**.
