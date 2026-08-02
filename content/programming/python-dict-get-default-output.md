---
title: Predicting the output of a Python dictionary using get() with a default value
subject: programming
topic: Dictionaries and Hash Maps
level: Poly / University
difficulty: Easy
description: Trace through a Python program that uses dict.get() with a default value inside a loop, and predict the printed output.
date: 2026-08-03
---

## Question

What is the output of the following Python program? Work it out by hand before running it.

```python
inventory = {"apples": 10, "bananas": 5, "cherries": 20}

for fruit in ["apples", "bananas", "durians"]:
    count = inventory.get(fruit, 0)
    inventory[fruit] = count + 1

print(sorted(inventory.items()))
```

## Solution

**Step 1 — Trace the loop iteration by iteration.** `dict.get(key, default)` returns the value for `key` if it exists, otherwise it returns `default` — without raising a `KeyError`.

- `fruit = "apples"`: `"apples"` is in the dictionary with value `10`, so `count = 10`. Then `inventory["apples"] = 10 + 1 = 11`.
- `fruit = "bananas"`: `"bananas"` is in the dictionary with value `5`, so `count = 5`. Then `inventory["bananas"] = 5 + 1 = 6`.
- `fruit = "durians"`: `"durians"` is **not** in the dictionary, so `.get()` returns the default `0`, giving `count = 0`. Then `inventory["durians"] = 0 + 1 = 1` — this both creates the new key and sets its value.

**Step 2 — State of the dictionary after the loop.**

```python
{"apples": 11, "bananas": 6, "cherries": 20, "durians": 1}
```

Note `"cherries"` is untouched since it was never looped over.

**Step 3 — Apply `sorted(inventory.items())`.** `sorted()` on a list of `(key, value)` tuples sorts by the first tuple element (the key) alphabetically:

```python
[('apples', 11), ('bananas', 6), ('cherries', 20), ('durians', 1)]
```

**Check:** running the program confirms the traced output exactly, including the alphabetical order `apples < bananas < cherries < durians`.

## Answer

```python
[('apples', 11), ('bananas', 6), ('cherries', 20), ('durians', 1)]
```

**Common mistake:** students often assume `.get()` raises a `KeyError` for a missing key, like `inventory[fruit]` would, and so expect the program to crash on `"durians"`. Remember `.get(key, default)` is specifically designed to avoid that — it returns the default value instead of raising an error.
