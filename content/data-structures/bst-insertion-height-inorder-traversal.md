---
title: Finding the height and in-order traversal of a BST built by insertion
subject: data-structures
topic: Binary Search Trees
level: Poly / University
difficulty: Medium
description: Insert a sequence of keys into an empty binary search tree, then determine the resulting tree's height and in-order traversal.
date: 2026-07-27
---

## Question

Starting from an empty binary search tree (BST), insert the keys in this order:

```
50, 30, 70, 20, 40, 60, 80, 35
```

(a) Draw the resulting tree and state its height, taking the root to be at height 0.
(b) State the in-order traversal of the tree.

## Solution

**Step 1 — Insert one key at a time.** Each new key is compared against the current node, going left if smaller and right if greater-or-equal, until an empty spot is found.

- Insert 50 → becomes the root.
- Insert 30 → 30 < 50, so it becomes the left child of 50.
- Insert 70 → 70 > 50, right child of 50.
- Insert 20 → 20 < 50 → 20 < 30, left child of 30.
- Insert 40 → 40 < 50 → 40 > 30, right child of 30.
- Insert 60 → 60 > 50 → 60 < 70, left child of 70.
- Insert 80 → 80 > 50 → 80 > 70, right child of 70.
- Insert 35 → 35 < 50 → 35 > 30 → 35 < 40, left child of 40.

**Step 2 — Draw the tree.**

```
            50
          /    \
        30      70
       /  \    /  \
      20   40 60   80
          /
        35
```

**Step 3 — Find the height.** With the root at height 0, the levels are:

- Height 0: `50`
- Height 1: `30, 70`
- Height 2: `20, 40, 60, 80`
- Height 3: `35`

The deepest node (`35`) is at height 3, so the tree's height is **3**.

**Step 4 — In-order traversal.** In-order visits left subtree → node → right subtree recursively. For any BST this must produce the keys in sorted order, which gives a built-in check:

$$20, 30, 35, 40, 50, 60, 70, 80$$

This is sorted ascending, confirming the traversal is correct (verified by running the insertions and an in-order walk in Python).

**Common mistake:** inserting 35 as the left child of 30 instead of walking further right to 40 first — students often stop comparing after the first "less than" match instead of continuing down the tree from the current node.

## Answer

(a) Height = 3 (root at height 0).
(b) In-order traversal: `20, 30, 35, 40, 50, 60, 70, 80`.
