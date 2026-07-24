---
title: Finding the angle between two lines using direction vectors
subject: h2-math
topic: Vectors
level: A-Level
difficulty: Medium
description: Use the scalar (dot) product of direction vectors to find the acute angle between two lines in three dimensions.
date: 2026-07-25
---

## Question

Line \(l_1\) has direction vector \(\mathbf{d_1} = \begin{pmatrix} 2 \\ -1 \\ 2 \end{pmatrix}\) and line \(l_2\) has direction vector \(\mathbf{d_2} = \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}\). Find the acute angle between \(l_1\) and \(l_2\), giving your answer correct to \(1\) decimal place.

## Solution

The angle \(\theta\) between two lines (taken to be acute) satisfies

$$\cos\theta = \frac{|\mathbf{d_1} \cdot \mathbf{d_2}|}{|\mathbf{d_1}||\mathbf{d_2}|}$$

**Dot product:**

$$\mathbf{d_1} \cdot \mathbf{d_2} = (2)(1) + (-1)(2) + (2)(2) = 2 - 2 + 4 = 4$$

**Magnitudes:**

$$|\mathbf{d_1}| = \sqrt{2^2 + (-1)^2 + 2^2} = \sqrt{4 + 1 + 4} = \sqrt{9} = 3$$

$$|\mathbf{d_2}| = \sqrt{1^2 + 2^2 + 2^2} = \sqrt{1 + 4 + 4} = \sqrt{9} = 3$$

**Substitute:**

$$\cos\theta = \frac{|4|}{3 \times 3} = \frac{4}{9}$$

$$\theta = \cos^{-1}\left(\frac{4}{9}\right) = 63.6122\ldots° \approx 63.6°$$

**Check:** \(\cos(63.6°) \approx 0.4443\), and \(\dfrac{4}{9} = 0.4444\ldots\) — these agree to the accuracy of the rounding, confirming the answer. Since the dot product before taking the absolute value was positive, the angle computed is already the acute angle (no need to subtract from \(180°\)).

**Common mistake:** forgetting the absolute value around \(\mathbf{d_1} \cdot \mathbf{d_2}\) when the dot product is negative, which would give the obtuse angle between the direction vectors instead of the acute angle between the lines. It's also easy to use the position vectors of points on the lines instead of the direction vectors — only the direction vectors determine the angle between the lines.

## Answer

\(\theta \approx 63.6°\) (1 d.p.)
