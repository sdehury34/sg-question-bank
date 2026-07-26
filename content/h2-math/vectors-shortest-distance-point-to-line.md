---
title: Shortest distance from a point to a line in vector form
subject: h2-math
topic: Vectors
level: A-Level
difficulty: Medium
description: Find the shortest (perpendicular) distance from a point to a line given in vector equation form, using the cross product method.
date: 2026-07-27
---

## Question

The line \(l\) has vector equation \(\mathbf{r} = \begin{pmatrix}1\\2\\-1\end{pmatrix} + t\begin{pmatrix}2\\-1\\2\end{pmatrix}\), \(t \in \mathbb{R}\).

Find the shortest distance from the point \(A(3, 0, 4)\) to \(l\).

## Solution

**Step 1 — Set up vectors.** Let \(P_0 = (1, 2, -1)\) be the point on \(l\) when \(t = 0\), with direction vector \(\mathbf{d} = \begin{pmatrix}2\\-1\\2\end{pmatrix}\). Then

$$\overrightarrow{P_0A} = \begin{pmatrix}3\\0\\4\end{pmatrix} - \begin{pmatrix}1\\2\\-1\end{pmatrix} = \begin{pmatrix}2\\-2\\5\end{pmatrix}$$

**Step 2 — Use the cross product formula.** The perpendicular distance from \(A\) to \(l\) is

$$d = \frac{|\overrightarrow{P_0A} \times \mathbf{d}|}{|\mathbf{d}|}$$

Compute the cross product:

$$\overrightarrow{P_0A} \times \mathbf{d} = \begin{pmatrix}2\\-2\\5\end{pmatrix} \times \begin{pmatrix}2\\-1\\2\end{pmatrix} = \begin{pmatrix}(-2)(2) - (5)(-1)\\(5)(2) - (2)(2)\\(2)(-1) - (-2)(2)\end{pmatrix} = \begin{pmatrix}1\\6\\2\end{pmatrix}$$

**Step 3 — Take magnitudes.**

$$|\overrightarrow{P_0A} \times \mathbf{d}| = \sqrt{1^2 + 6^2 + 2^2} = \sqrt{41}, \qquad |\mathbf{d}| = \sqrt{2^2 + (-1)^2 + 2^2} = \sqrt{9} = 3$$

$$d = \frac{\sqrt{41}}{3} \approx 2.13 \text{ (3 s.f.)}$$

**Step 4 — Check with the projection method.** The scalar projection of \(\overrightarrow{P_0A}\) onto \(\mathbf{d}\) is

$$\lambda = \frac{\overrightarrow{P_0A} \cdot \mathbf{d}}{|\mathbf{d}|} = \frac{(2)(2)+(-2)(-1)+(5)(2)}{3} = \frac{16}{3}$$

By Pythagoras, \(d^2 = |\overrightarrow{P_0A}|^2 - \lambda^2 = (4+4+25) - \left(\frac{16}{3}\right)^2 = 33 - \frac{256}{9} = \frac{41}{9}\), so \(d = \dfrac{\sqrt{41}}{3}\) — the same result. ✓

**Common mistake:** treating \(|\overrightarrow{P_0A}|\) itself as the shortest distance, without projecting onto \(\mathbf{d}\) or taking the cross product — this only gives the shortest distance if \(P_0\) happens to be the foot of perpendicular, which it generally isn't.

## Answer

The shortest distance from \(A\) to \(l\) is \(\dfrac{\sqrt{41}}{3} \approx 2.13\) units (3 s.f.).
