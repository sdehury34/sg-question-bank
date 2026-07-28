---
title: Shortest distance from a point to a line in 3D vector form
subject: h2-math
topic: Vectors
level: A-Level
difficulty: Medium
description: Find the shortest distance from a point to a line given in vector form, using the cross product method.
date: 2026-07-29
---

## Question

The line \(l\) has vector equation \(\mathbf{r} = \begin{pmatrix}1\\2\\-1\end{pmatrix} + t\begin{pmatrix}2\\-1\\2\end{pmatrix}\), \(t \in \mathbb{R}\).

The point \(A\) has coordinates \((3, 0, 4)\). Find the shortest distance from \(A\) to \(l\).

## Solution

**Step 1 — Identify a point on the line and the direction vector.**

$$P = (1, 2, -1), \qquad \mathbf{d} = \begin{pmatrix}2\\-1\\2\end{pmatrix}, \qquad |\mathbf{d}| = \sqrt{4+1+4} = 3$$

**Step 2 — Find the vector from \(P\) to \(A\).**

$$\overrightarrow{PA} = \begin{pmatrix}3\\0\\4\end{pmatrix} - \begin{pmatrix}1\\2\\-1\end{pmatrix} = \begin{pmatrix}2\\-2\\5\end{pmatrix}$$

**Step 3 — Use the cross product formula for shortest distance.**

$$\text{distance} = \frac{|\overrightarrow{PA} \times \mathbf{d}|}{|\mathbf{d}|}$$

$$\overrightarrow{PA} \times \mathbf{d} = \begin{pmatrix}2\\-2\\5\end{pmatrix} \times \begin{pmatrix}2\\-1\\2\end{pmatrix} = \begin{pmatrix}(-2)(2)-(5)(-1)\\(5)(2)-(2)(2)\\(2)(-1)-(-2)(2)\end{pmatrix} = \begin{pmatrix}1\\6\\2\end{pmatrix}$$

$$|\overrightarrow{PA} \times \mathbf{d}| = \sqrt{1^2+6^2+2^2} = \sqrt{41}$$

$$\text{distance} = \frac{\sqrt{41}}{3} = 2.134\ldots \approx 2.13 \text{ units (3 s.f.)}$$

**Step 4 — Check using the foot-of-perpendicular method.**

Let the foot of perpendicular be \(F = P + t\mathbf{d}\), where \(t = \dfrac{\overrightarrow{PA}\cdot\mathbf{d}}{|\mathbf{d}|^2} = \dfrac{(2)(2)+(-2)(-1)+(5)(2)}{9} = \dfrac{16}{9}\).

$$F = \left(\frac{41}{9}, \frac{2}{9}, \frac{23}{9}\right)$$

$$\overrightarrow{AF} = \left(\frac{14}{9}, \frac{2}{9}, -\frac{13}{9}\right), \qquad |\overrightarrow{AF}| = \sqrt{\frac{196+4+169}{81}} = \sqrt{\frac{369}{81}} = \frac{\sqrt{369}}{9} = \frac{\sqrt{41}}{3}$$

This matches Step 3 exactly, confirming the answer.

**Common mistake:** computing \(|\overrightarrow{PA} \times \mathbf{d}|\) and stopping there — the cross product magnitude must still be **divided by \(|\mathbf{d}|\)** to give the actual perpendicular distance.

## Answer

The shortest distance from \(A\) to \(l\) is \(\dfrac{\sqrt{41}}{3} \approx 2.13\) units (3 s.f.).
