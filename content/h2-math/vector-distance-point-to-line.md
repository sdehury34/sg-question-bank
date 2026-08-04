---
title: Shortest distance from a point to a line in vector form
subject: h2-math
topic: Vectors
level: A-Level
difficulty: Medium
description: Find the shortest distance from a point to a 3D line given in vector form, using the cross product method with a perpendicular-foot check.
date: 2026-08-05
---

## Question

The line \(l\) has vector equation

$$\mathbf{r} = \begin{pmatrix}1\\2\\-1\end{pmatrix} + t\begin{pmatrix}2\\-1\\2\end{pmatrix}, \quad t \in \mathbb{R}.$$

Find the shortest distance from the point \(A(3, 0, 4)\) to \(l\).

## Solution

**Step 1 — Set up vectors.**

Let \(P(1,2,-1)\) be the point on \(l\) at \(t=0\), with direction vector \(\mathbf{d} = \begin{pmatrix}2\\-1\\2\end{pmatrix}\). Then

$$\overrightarrow{PA} = \begin{pmatrix}3-1\\0-2\\4-(-1)\end{pmatrix} = \begin{pmatrix}2\\-2\\5\end{pmatrix}$$

**Step 2 — Use the cross-product formula for perpendicular distance.**

$$\text{distance} = \frac{|\overrightarrow{PA} \times \mathbf{d}|}{|\mathbf{d}|}$$

$$\overrightarrow{PA} \times \mathbf{d} = \begin{pmatrix}(-2)(2)-(5)(-1)\\(5)(2)-(2)(2)\\(2)(-1)-(-2)(2)\end{pmatrix} = \begin{pmatrix}1\\6\\2\end{pmatrix}$$

(the middle component is negated in the determinant expansion, giving \(-(4-10)=6\)).

$$|\overrightarrow{PA}\times\mathbf{d}| = \sqrt{1^2+6^2+2^2} = \sqrt{41}$$
$$|\mathbf{d}| = \sqrt{2^2+(-1)^2+2^2} = \sqrt{9} = 3$$

$$\text{distance} = \frac{\sqrt{41}}{3} = 2.13 \text{ (3 s.f.)}$$

**Step 3 — Check by finding the foot of perpendicular directly.**

A general point on \(l\) is \(1+2t,\ 2-t,\ -1+2t\). Require \(\overrightarrow{(\text{foot})A} \cdot \mathbf{d} = 0\):

$$t = \frac{\overrightarrow{PA}\cdot\mathbf{d}}{\mathbf{d}\cdot\mathbf{d}} = \frac{(2)(2)+(-2)(-1)+(5)(2)}{9} = \frac{16}{9}$$

Foot of perpendicular: \(\left(\dfrac{41}{9}, \dfrac{2}{9}, \dfrac{23}{9}\right)\). Vector from this point to \(A\) is \(\left(-\dfrac{14}{9}, -\dfrac{2}{9}, \dfrac{13}{9}\right)\), with magnitude

$$\sqrt{\frac{14^2+2^2+13^2}{81}} = \sqrt{\frac{369}{81}} = 2.13 \text{ (3 s.f.)}$$

which agrees with Step 2.

**Common mistake:** computing \(|\overrightarrow{PA}\times\mathbf{d}|\) and stopping there — forgetting to divide by \(|\mathbf{d}|\) gives an answer roughly 3 times too large.

## Answer

The shortest distance from \(A\) to \(l\) is \(\dfrac{\sqrt{41}}{3} \approx 2.13\) units (3 s.f.).
