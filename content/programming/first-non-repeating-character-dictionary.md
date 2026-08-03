---
title: Finding the first non-repeating character in a string using a dictionary
subject: programming
topic: Dictionaries and Hashing
level: Poly / University
difficulty: Easy
description: Write a Python function that returns the first non-repeating character in a string using a dictionary for O(n) counting, and trace it on 'swiss'.
date: 2026-08-04
---

## Question

Write a Python function `first_non_repeating(s)` that returns the first character in the string `s` that appears exactly once, scanning left to right. Return `None` if every character repeats.

What does `first_non_repeating("swiss")` return?

## Solution

**Step 1 — Count occurrences with a dictionary.** A single left-to-right pass builds a frequency table in \(O(n)\) time:

```python
def first_non_repeating(s):
    counts = {}
    for ch in s:
        counts[ch] = counts.get(ch, 0) + 1
    for ch in s:
        if counts[ch] == 1:
            return ch
    return None
```

**Step 2 — Trace on `"swiss"`.**

Build the counts by scanning `s`, `w`, `i`, `s`, `s`:

| char | s | w | i |
|------|---|---|---|
| count | 3 | 1 | 1 |

**Step 3 — Second pass, in original string order.** Walk `"swiss"` again and return the first character whose count is 1:

- index 0, `'s'`: count = 3 → skip
- index 1, `'w'`: count = 1 → **return `'w'`**

**Step 4 — Check.** Running `first_non_repeating("swiss")` in Python returns `'w'`, matching the trace — `'i'` also occurs only once but comes later in the string, so `'w'` is correctly returned first.

**Why the two-pass approach is needed:** a dictionary alone doesn't preserve "first in the original string" — Python dicts preserve *insertion* order, which is the order characters were first *seen*, not their final count. Re-scanning the original string in Step 3 guarantees positional correctness regardless of that.

**Common mistake:** iterating over `counts` (the dictionary) instead of the original string `s` when looking for the answer, e.g. `for ch in counts: if counts[ch] == 1: return ch`. Since dictionary iteration order follows first-insertion order of *keys*, this happens to coincide with string order for `"swiss"`, but it silently breaks on inputs like `"aabbc"` when combined with any logic that reorders or filters keys first — always scan the original string for positional correctness.

## Answer

```python
def first_non_repeating(s):
    counts = {}
    for ch in s:
        counts[ch] = counts.get(ch, 0) + 1
    for ch in s:
        if counts[ch] == 1:
            return ch
    return None
```

`first_non_repeating("swiss")` returns **`'w'`**.
