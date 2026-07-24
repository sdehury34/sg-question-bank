---
title: Solving 2sin²θ − sinθ − 1 = 0 for 0° ≤ θ ≤ 360°
subject: amath
topic: Trigonometric Equations
level: O-Level
difficulty: Medium
description: Solve the quadratic trigonometric equation 2sin²θ − sinθ − 1 = 0 for 0° ≤ θ ≤ 360° by factorising in terms of sinθ.
date: 2026-07-25
---

## Question

Solve, for \(0° \le \theta \le 360°\), the equation

$$2\sin^2\theta - \sin\theta - 1 = 0$$

## Solution

The equation is quadratic in \(\sin\theta\), so let \(x = \sin\theta\):

$$2x^2 - x - 1 = 0$$

Factorise:

$$(2x + 1)(x - 1) = 0$$

So \(x = -\dfrac{1}{2}\) or \(x = 1\), i.e.

$$\sin\theta = -\frac{1}{2} \quad \text{or} \quad \sin\theta = 1$$

**Case 1: \(\sin\theta = 1\).**

The only solution in \(0° \le \theta \le 360°\) is

$$\theta = 90°$$

**Case 2: \(\sin\theta = -\dfrac{1}{2}\).**

Sine is negative in the third and fourth quadrants. The basic angle is \(\sin^{-1}(0.5) = 30°\), so

$$\theta = 180° + 30° = 210° \qquad \text{or} \qquad \theta = 360° - 30° = 330°$$

Collecting all solutions in range:

$$\theta = 90°, \ 210°, \ 330°$$

**Check:** substitute each back into the original equation.
\(\theta = 90°\): \(2(1)^2 - 1 - 1 = 2 - 1 - 1 = 0\) ✓
\(\theta = 210°\): \(\sin 210° = -0.5\), so \(2(0.25) - (-0.5) - 1 = 0.5 + 0.5 - 1 = 0\) ✓
\(\theta = 330°\): \(\sin 330° = -0.5\), same check as above, \(= 0\) ✓

**Common mistake:** after finding \(\sin\theta = -\dfrac{1}{2}\), only writing down one solution (e.g. just \(210°\)) instead of checking both quadrants where sine is negative within the given range. Another common slip is factorising \(2x^2 - x - 1\) incorrectly and getting the wrong pair of roots — always expand \((2x+1)(x-1)\) back out to check it equals \(2x^2 - x - 1\).

## Answer

\(\theta = 90°, \ 210°, \ 330°\)
