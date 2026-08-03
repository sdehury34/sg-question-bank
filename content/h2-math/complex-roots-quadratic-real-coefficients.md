---
title: Finding p and q given that z = 3 + 4i is a root of z² + pz + q = 0
subject: h2-math
topic: Complex Numbers
level: A-Level
difficulty: Medium
description: Use the conjugate root theorem to find real constants p and q given one complex root of a quadratic, and state the other root.
date: 2026-08-04
---

## Question

The equation \(z^2 + pz + q = 0\), where \(p\) and \(q\) are real constants, has \(z = 3 + 4i\) as one of its roots.

1. State the other root of the equation.
2. Find the value of \(p\) and of \(q\).

## Solution

**Step 1 — Use the conjugate root theorem.** Since \(p\) and \(q\) are real, any non-real root of the quadratic must occur together with its complex conjugate. Because \(3 + 4i\) is a root, the other root is

$$3 - 4i$$

**Step 2 — Relate the roots to \(p\) and \(q\).** For a monic quadratic \(z^2 + pz + q = (z - \alpha)(z - \beta)\), expanding gives

$$z^2 + pz + q = z^2 - (\alpha + \beta)z + \alpha\beta$$

so \(p = -(\alpha + \beta)\) and \(q = \alpha\beta\), where \(\alpha = 3+4i\), \(\beta = 3-4i\).

**Step 3 — Compute the sum and product of the roots.**

$$\alpha + \beta = (3+4i) + (3-4i) = 6 \quad\Rightarrow\quad p = -6$$

$$\alpha\beta = (3+4i)(3-4i) = 3^2 - (4i)^2 = 9 - (-16) = 25 \quad\Rightarrow\quad q = 25$$

**Step 4 — Check by direct substitution.** With \(p = -6, q = 25\), the equation is \(z^2 - 6z + 25 = 0\). Substitute \(z = 3+4i\):

$$z^2 = (3+4i)^2 = 9 + 24i - 16 = -7 + 24i$$

$$z^2 - 6z + 25 = (-7+24i) - 6(3+4i) + 25 = (-7+24i) - (18+24i) + 25 = 0$$ ✓

**Common mistake:** writing \(p\) as the sum of the roots directly (\(p = 6\)) instead of its negative. Comparing \(z^2 + pz + q\) with \(z^2 - (\alpha+\beta)z + \alpha\beta\) shows the coefficient of \(z\) is \(-(\alpha+\beta)\), so the sign flip is essential — here it gives \(p = -6\), not \(6\).

## Answer

1. The other root is \(3 - 4i\).
2. \(p = -6\), \(q = 25\).
