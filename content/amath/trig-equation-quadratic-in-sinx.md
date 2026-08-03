---
title: Solving 2cos²x − sinx − 1 = 0 for 0° ≤ x ≤ 360°
subject: amath
topic: Trigonometric Equations
level: O-Level
difficulty: Medium
description: Solve the trigonometric equation 2cos²x − sinx − 1 = 0 for 0° ≤ x ≤ 360° by rewriting it as a quadratic in sin x.
date: 2026-08-04
---

## Question

Solve, for \(0^\circ \le x \le 360^\circ\), the equation

$$2\cos^2 x - \sin x - 1 = 0$$

giving all solutions.

## Solution

**Step 1 — Rewrite in terms of a single ratio.** The equation mixes \(\cos^2 x\) and \(\sin x\), so use \(\cos^2 x = 1 - \sin^2 x\) to convert everything to \(\sin x\):

$$2(1 - \sin^2 x) - \sin x - 1 = 0$$

$$2 - 2\sin^2 x - \sin x - 1 = 0$$

$$-2\sin^2 x - \sin x + 1 = 0$$

Multiply through by \(-1\) to make the leading coefficient positive:

$$2\sin^2 x + \sin x - 1 = 0$$

**Step 2 — Factorise.** This is a quadratic in \(\sin x\):

$$(2\sin x - 1)(\sin x + 1) = 0$$

**Step 3 — Solve each factor.**

*Case 1:* \(2\sin x - 1 = 0 \Rightarrow \sin x = \dfrac{1}{2}\). The basic angle is \(30^\circ\), and sine is positive in the 1st and 2nd quadrants, so

$$x = 30^\circ \quad \text{or} \quad x = 180^\circ - 30^\circ = 150^\circ$$

*Case 2:* \(\sin x + 1 = 0 \Rightarrow \sin x = -1\). Within \(0^\circ \le x \le 360^\circ\), this happens only at

$$x = 270^\circ$$

**Step 4 — Check.** Substitute each solution back into the original equation:

- \(x = 30^\circ\): \(2\cos^2 30^\circ - \sin 30^\circ - 1 = 2(0.75) - 0.5 - 1 = 0\) ✓
- \(x = 150^\circ\): \(2\cos^2 150^\circ - \sin 150^\circ - 1 = 2(0.75) - 0.5 - 1 = 0\) ✓
- \(x = 270^\circ\): \(2\cos^2 270^\circ - \sin 270^\circ - 1 = 2(0) - (-1) - 1 = 0\) ✓

All three satisfy the equation.

**Common mistake:** after finding \(\sin x = \frac{1}{2}\) gives \(x = 30^\circ, 150^\circ\), students often stop there and forget the second factor \(\sin x = -1\) entirely — losing the solution \(x = 270^\circ\). Always solve **every** factor of a trig quadratic, not just the first one.

## Answer

$$x = 30^\circ,\ 150^\circ,\ 270^\circ$$
