---
title: Solving 2sin²θ − cosθ − 1 = 0 for 0° ≤ θ ≤ 360°
subject: amath
topic: Trigonometric Equations
level: O-Level
difficulty: Medium
description: Solve the trigonometric equation 2sin²θ − cosθ − 1 = 0 for 0° ≤ θ ≤ 360° by converting to a quadratic in cosθ.
date: 2026-07-27
---

## Question

Solve the equation \(2\sin^2\theta - \cos\theta - 1 = 0\) for \(0^\circ \le \theta \le 360^\circ\).

## Solution

**Step 1 — Rewrite everything in terms of \(\cos\theta\).** Use \(\sin^2\theta = 1 - \cos^2\theta\):

$$2(1 - \cos^2\theta) - \cos\theta - 1 = 0$$

$$2 - 2\cos^2\theta - \cos\theta - 1 = 0$$

$$-2\cos^2\theta - \cos\theta + 1 = 0$$

Multiply through by \(-1\):

$$2\cos^2\theta + \cos\theta - 1 = 0$$

**Step 2 — Factorise as a quadratic in \(\cos\theta\).** Let \(c = \cos\theta\):

$$2c^2 + c - 1 = 0 \quad\Rightarrow\quad (2c - 1)(c + 1) = 0$$

So \(\cos\theta = \dfrac{1}{2}\) or \(\cos\theta = -1\).

**Step 3 — Solve each case in the range \(0^\circ \le \theta \le 360^\circ\).**

For \(\cos\theta = \dfrac{1}{2}\): basic angle \(= 60^\circ\), cosine is positive in the 1st and 4th quadrants:

$$\theta = 60^\circ, \; 360^\circ - 60^\circ = 300^\circ$$

For \(\cos\theta = -1\):

$$\theta = 180^\circ$$

**Step 4 — Check by substitution.**

- \(\theta = 60^\circ\): \(2\sin^2 60^\circ - \cos 60^\circ - 1 = 2(0.75) - 0.5 - 1 = 0\) ✓
- \(\theta = 180^\circ\): \(2\sin^2 180^\circ - \cos 180^\circ - 1 = 0 - (-1) - 1 = 0\) ✓
- \(\theta = 300^\circ\): \(2\sin^2 300^\circ - \cos 300^\circ - 1 = 2(0.75) - 0.5 - 1 = 0\) ✓

**Common mistake:** dividing both sides by \((\cos\theta + 1)\) to "simplify" instead of factorising, which silently discards the root \(\cos\theta = -1\) and loses the solution \(\theta = 180^\circ\).

## Answer

\(\theta = 60^\circ,\ 180^\circ,\ 300^\circ\)
