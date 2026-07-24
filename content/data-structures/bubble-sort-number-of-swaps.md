---
title: Number of swaps performed by bubble sort on [5, 1, 4, 2, 8]
subject: data-structures
topic: Sorting Algorithms
level: Poly / University
difficulty: Medium
description: Trace standard bubble sort on the array [5, 1, 4, 2, 8] pass by pass and count the total number of swaps needed to sort it.
date: 2026-07-25
---

## Question

Using the standard bubble sort algorithm (repeatedly compare adjacent elements and swap them if the left one is greater, running \(n-1\) passes over an array of length \(n\)), sort the array

$$[5, 1, 4, 2, 8]$$

in ascending order. State the total number of **swaps** performed across all passes.

## Solution

The array has \(n = 5\) elements, so bubble sort runs \(n - 1 = 4\) passes, each comparing adjacent pairs from left to right.

**Pass 1** (compare indices 0–1, 1–2, 2–3, 3–4):

- \(5, 1\): \(5 > 1\), swap → \([1, 5, 4, 2, 8]\)
- \(5, 4\): \(5 > 4\), swap → \([1, 4, 5, 2, 8]\)
- \(5, 2\): \(5 > 2\), swap → \([1, 4, 2, 5, 8]\)
- \(5, 8\): \(5 < 8\), no swap

End of pass 1: \([1, 4, 2, 5, 8]\) — 3 swaps.

**Pass 2** (compare indices 0–1, 1–2, 2–3):

- \(1, 4\): no swap
- \(4, 2\): \(4 > 2\), swap → \([1, 2, 4, 5, 8]\)
- \(4, 5\): no swap

End of pass 2: \([1, 2, 4, 5, 8]\) — 1 swap.

**Pass 3** (compare indices 0–1, 1–2):

- \(1, 2\): no swap
- \(2, 4\): no swap

End of pass 3: \([1, 2, 4, 5, 8]\) — 0 swaps (already sorted, but the standard algorithm without an early-exit flag still runs all \(n-1\) passes).

**Pass 4** (compare indices 0–1): \(1, 2\): no swap — 0 swaps.

Total swaps: \(3 + 1 + 0 + 0 = 4\).

**Check:** the array is sorted correctly — \([1, 2, 4, 5, 8]\) is in ascending order and is a permutation of the original elements. Re-running the trace by counting inversions in the original array confirms the swap count independently: an inversion is a pair \((i, j)\) with \(i < j\) but \(a_i > a_j\). The inversions in \([5, 1, 4, 2, 8]\) are \((5,1), (5,4), (5,2), (4,2)\) — exactly 4 pairs, and bubble sort's total swap count always equals the number of inversions in the original array, matching our traced total of 4.

**Common mistake:** stopping the trace as soon as the array looks sorted (after pass 2 here) and reporting only 4 total passes' worth of *comparisons* correctly but miscounting swaps by continuing to "swap" in passes 3–4 where no swap actually occurs — always check each comparison in every pass rather than assuming later passes are swap-free without verifying.

## Answer

Sorted array: \([1, 2, 4, 5, 8]\); total swaps = **4**.
