---
title: Counting key comparisons in insertion sort on [8, 4, 6, 2, 9, 1]
subject: data-structures
topic: Sorting Algorithms
level: Poly / University
difficulty: Medium
description: Trace insertion sort on the array [8, 4, 6, 2, 9, 1] pass by pass and count the total number of key comparisons made.
date: 2026-08-04
---

## Question

Insertion sort is implemented as follows:

```
for j = 1 to n - 1:
    key = A[j]
    i = j - 1
    while i >= 0 and A[i] > key:
        A[i + 1] = A[i]
        i = i - 1
    A[i + 1] = key
```

Every evaluation of the condition `A[i] > key` counts as one comparison (this includes the evaluation that is `false` and stops the loop, as long as `i >= 0` at that point; once `i` becomes `-1` the loop condition short-circuits on `i >= 0` and no further comparison is made).

Trace insertion sort on the array \([8, 4, 6, 2, 9, 1]\) and find the **total number of comparisons** made while sorting it into ascending order.

## Solution

**Pass \(j=1\), key = 4:** compare with \(A[0]=8\): \(8 > 4\) true (1 comparison), shift 8 right, \(i\) becomes \(-1\), loop stops (no comparison). Insert 4 at index 0.
Array: \([4, 8, 6, 2, 9, 1]\) — **1 comparison**.

**Pass \(j=2\), key = 6:** compare with \(A[1]=8\): \(8 > 6\) true (1), shift. Compare with \(A[0]=4\): \(4 > 6\) false (1), loop stops. Insert 6 at index 1.
Array: \([4, 6, 8, 2, 9, 1]\) — **2 comparisons**.

**Pass \(j=3\), key = 2:** compare with \(A[2]=8\): true (1), shift. Compare with \(A[1]=6\): true (1), shift. Compare with \(A[0]=4\): true (1), shift. \(i\) becomes \(-1\), loop stops. Insert 2 at index 0.
Array: \([2, 4, 6, 8, 9, 1]\) — **3 comparisons**.

**Pass \(j=4\), key = 9:** compare with \(A[3]=8\): \(8 > 9\) false (1), loop stops immediately. Insert 9 back at index 4 (no shift needed).
Array: \([2, 4, 6, 8, 9, 1]\) — **1 comparison**.

**Pass \(j=5\), key = 1:** compare with \(A[4]=9\): true (1), shift. Compare with \(A[3]=8\): true (1), shift. Compare with \(A[2]=6\): true (1), shift. Compare with \(A[1]=4\): true (1), shift. Compare with \(A[0]=2\): true (1), shift. \(i\) becomes \(-1\), loop stops. Insert 1 at index 0.
Array: \([1, 2, 4, 6, 8, 9]\) — **5 comparisons**.

**Total comparisons:** \(1 + 2 + 3 + 1 + 5 = 12\).

**Check.** Running this exact counting convention in Python on `[8, 4, 6, 2, 9, 1]` confirms 12 comparisons and a final sorted array of `[1, 2, 4, 6, 8, 9]`, matching the trace above.

**Common mistake:** forgetting to count the final "failed" comparison that stops each `while` loop (e.g. in pass \(j=4\), the single false comparison `8 > 9` is still a comparison — some students skip counting it because no shift happens). Only when `i` runs all the way down to \(-1\) does the loop exit *without* an extra comparison, because the `i >= 0` check short-circuits first.

## Answer

Sorted array: \([1, 2, 4, 6, 8, 9]\). Total comparisons = **12**.
