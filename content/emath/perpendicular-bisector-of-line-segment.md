---
title: Finding the equation of the perpendicular bisector of a line segment
subject: emath
topic: Coordinate Geometry
level: O-Level
difficulty: Medium
description: Find the equation of the perpendicular bisector of the line segment joining A(-2, 3) and B(4, -1) using midpoint and gradient rules.
date: 2026-07-25
---

## Question

Points \(A(-2, 3)\) and \(B(4, -1)\) are given. Find the equation of the perpendicular bisector of \(AB\), giving your answer in the form \(y = mx + c\).

## Solution

The perpendicular bisector passes through the **midpoint** of \(AB\) and is **perpendicular** to \(AB\).

**Step 1: Find the midpoint of \(AB\).**

$$M = \left( \frac{-2 + 4}{2}, \frac{3 + (-1)}{2} \right) = \left( \frac{2}{2}, \frac{2}{2} \right) = (1, 1)$$

**Step 2: Find the gradient of \(AB\).**

$$m_{AB} = \frac{-1 - 3}{4 - (-2)} = \frac{-4}{6} = -\frac{2}{3}$$

**Step 3: Find the gradient of the perpendicular bisector.**

Perpendicular gradients multiply to give \(-1\):

$$m_{AB} \times m_\perp = -1 \implies -\frac{2}{3} \times m_\perp = -1 \implies m_\perp = \frac{3}{2}$$

**Step 4: Form the equation using point \(M(1, 1)\) and gradient \(\dfrac{3}{2}\).**

$$y - 1 = \frac{3}{2}(x - 1)$$

$$y = \frac{3}{2}x - \frac{3}{2} + 1$$

$$y = \frac{3}{2}x - \frac{1}{2}$$

**Check:** the midpoint \(M(1,1)\) should satisfy the equation: \(\frac{3}{2}(1) - \frac{1}{2} = \frac{3}{2} - \frac{1}{2} = 1\) ✓. Also verify perpendicularity: \(m_{AB} \times m_\perp = \left(-\frac{2}{3}\right) \times \frac{3}{2} = -1\) ✓, confirming the two lines are indeed perpendicular.

**Common mistake:** using the gradient of \(AB\) itself in the point-gradient equation instead of its negative reciprocal, or making a sign error when finding the negative reciprocal (e.g. writing \(m_\perp = \frac{2}{3}\) instead of \(\frac{3}{2}\) — remember to both flip the fraction *and* change the sign).

## Answer

\(y = \dfrac{3}{2}x - \dfrac{1}{2}\) (equivalently, \(3x - 2y - 1 = 0\))
