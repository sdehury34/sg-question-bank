---
title: Finding the foot of perpendicular from a point to a line (vectors)
subject: h2-math
topic: Vectors — Lines
level: A-Level
difficulty: Medium
description: Find the foot of perpendicular from a point to a line given in vector form, then find the shortest distance between them.
date: 2026-08-03
---

## Question

The line \(l\) has vector equation \(\mathbf{r} = \begin{pmatrix}1\\1\\1\end{pmatrix} + t\begin{pmatrix}2\\-2\\1\end{pmatrix}\), \(t \in \mathbb{R}\). The point \(A\) has position vector \(\begin{pmatrix}5\\1\\2\end{pmatrix}\).

Find the position vector of the foot of perpendicular, \(F\), from \(A\) to \(l\), and hence find the shortest distance from \(A\) to \(l\).

## Solution

**Step 1 — Set up a general point on the line.** Let \(F\) correspond to parameter \(t\):

$$F = \begin{pmatrix}1 + 2t\\ 1 - 2t\\ 1 + t\end{pmatrix}$$

**Step 2 — Form the vector \(\overrightarrow{AF}\).**

$$\overrightarrow{AF} = F - A = \begin{pmatrix}1+2t-5\\ 1-2t-1\\ 1+t-2\end{pmatrix} = \begin{pmatrix}2t-4\\ -2t\\ t-1\end{pmatrix}$$

**Step 3 — Use the perpendicularity condition.** At the foot of perpendicular, \(\overrightarrow{AF}\) is perpendicular to the direction vector \(\mathbf{d} = \begin{pmatrix}2\\-2\\1\end{pmatrix}\), so \(\overrightarrow{AF}\cdot\mathbf{d} = 0\):

$$2(2t-4) + (-2)(-2t) + 1(t-1) = 0$$
$$(4t - 8) + 4t + (t - 1) = 0$$
$$9t - 9 = 0 \quad\Rightarrow\quad t = 1$$

**Step 4 — Find \(F\).** Substituting \(t = 1\):

$$F = \begin{pmatrix}1+2\\ 1-2\\ 1+1\end{pmatrix} = \begin{pmatrix}3\\-1\\2\end{pmatrix}$$

**Step 5 — Find the shortest distance \(|AF|\).**

$$\overrightarrow{AF} = \begin{pmatrix}2(1)-4\\-2(1)\\1-1\end{pmatrix} = \begin{pmatrix}-2\\-2\\0\end{pmatrix}$$

$$|AF| = \sqrt{(-2)^2+(-2)^2+0^2} = \sqrt{8} = 2\sqrt{2}$$

**Check:** confirm \(\overrightarrow{AF}\) is genuinely perpendicular to \(\mathbf{d}\):

$$\overrightarrow{AF}\cdot\mathbf{d} = (-2)(2) + (-2)(-2) + (0)(1) = -4 + 4 + 0 = 0 \checkmark$$

The dot product is zero, confirming \(F\) is correctly the foot of perpendicular.

## Answer

The foot of perpendicular is \(F = \begin{pmatrix}3\\-1\\2\end{pmatrix}\), and the shortest distance from \(A\) to \(l\) is \(2\sqrt{2}\) units (≈ 2.83 units).

**Common mistake:** students often set up \(\overrightarrow{FA}\) or \(\overrightarrow{AF}\) inconsistently between steps, causing sign errors in the perpendicularity equation. Fix a single direction for the vector at the start (here \(F - A\)) and use it consistently through the dot-product equation and the final distance calculation.
