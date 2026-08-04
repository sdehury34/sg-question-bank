---
title: In-order traversal and height of a binary search tree after sequential insertions
subject: data-structures
topic: Binary Search Trees
level: Poly / University
difficulty: Medium
description: Insert a sequence of keys into an empty BST, then determine the in-order traversal and the height of the resulting tree.
date: 2026-08-05
---

## Question

Starting from an empty binary search tree (BST), insert the following keys **in this order**:

```
50, 30, 70, 20, 40, 60, 80, 10
```

(a) Give the in-order traversal of the resulting tree.
(b) Give the height of the tree (define the root as height 0, and height of a node as the number of edges on the longest downward path from it to a leaf).

## Solution

**Step 1 — Insert each key using standard BST rules** (smaller values go left, larger or equal go right of the current node, starting from the root).

- Insert 50 → becomes the root.
- Insert 30 → \(30 < 50\), goes left of 50.
- Insert 70 → \(70 > 50\), goes right of 50.
- Insert 20 → \(20 < 50\), then \(20 < 30\), goes left of 30.
- Insert 40 → \(40 < 50\), then \(40 > 30\), goes right of 30.
- Insert 60 → \(60 > 50\), then \(60 < 70\), goes left of 70.
- Insert 80 → \(80 > 50\), then \(80 > 70\), goes right of 70.
- Insert 10 → \(10 < 50\), \(10 < 30\), \(10 < 20\), goes left of 20.

The resulting tree:

```
              50
            /    \
          30      70
         /  \    /  \
       20   40  60   80
       /
     10
```

**Step 2 — In-order traversal (left, root, right).**

Traversing gives: \(10, 20, 30, 40, 50, 60, 70, 80\).

This is a useful self-check: the in-order traversal of *any* valid BST always outputs the keys in sorted order. Sorting the original input list \(\{50,30,70,20,40,60,80,10\}\) also gives \(10,20,30,40,50,60,70,80\) — matching the traversal confirms the tree was built correctly.

**Step 3 — Height of the tree.**

The longest root-to-leaf path is \(50 \to 30 \to 20 \to 10\), which has 3 edges. All other paths (e.g. \(50\to70\to60\), \(50\to70\to80\), \(50\to30\to40\)) have only 2 edges. So the height of the tree is 3.

**Common mistake:** counting the *number of nodes* on the longest path (4 nodes: 50, 30, 20, 10) instead of the *number of edges* (3), which off-by-one error is a frequent source of wrong height answers.

## Answer

(a) In-order traversal: \(10, 20, 30, 40, 50, 60, 70, 80\)
(b) Height of the tree: **3**
