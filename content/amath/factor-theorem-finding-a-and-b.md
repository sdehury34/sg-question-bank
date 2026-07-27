---
title: Finding constants a and b in a cubic using the factor and remainder theorems
subject: amath
topic: Factor Theorem
level: O-Level
difficulty: Medium
description: Use the factor theorem and remainder theorem to find unknown coefficients in a cubic polynomial, then factorise it completely.
date: 2026-07-28
---

## Question

The cubic polynomial \(f(x) = x^3 + ax^2 + bx - 6\) has \((x - 1)\) as a factor. When \(f(x)\) is divided by \((x + 2)\), the remainder is 12.

1. Find the values of \(a\) and \(b\).
2. Hence factorise \(f(x)\) completely.

## Solution

**Step 1 — Apply the factor theorem.** Since \((x-1)\) is a factor, \(f(1) = 0\):

$$f(1) = 1 + a + b - 6 = 0 \quad\Rightarrow\quad a + b = 5 \quad \text{...(1)}$$

**Step 2 — Apply the remainder theorem.** Dividing by \((x+2)\) leaves remainder 12, so \(f(-2) = 12\):

$$f(-2) = -8 + 4a - 2b - 6 = 12 \quad\Rightarrow\quad 4a - 2b = 26 \quad\Rightarrow\quad 2a - b = 13 \quad \text{...(2)}$$

**Step 3 — Solve the simultaneous equations.** Adding (1) and (2):

$$(a+b) + (2a-b) = 5 + 13 \quad\Rightarrow\quad 3a = 18 \quad\Rightarrow\quad a = 6$$

Substituting into (1): \(b = 5 - 6 = -1\).

**Step 4 — Factorise completely.** With \(a=6, b=-1\):

$$f(x) = x^3 + 6x^2 - x - 6$$

Divide by the known factor \((x-1)\) using synthetic division (coefficients \(1, 6, -1, -6\), root \(1\)):

$$1 \;\big|\; 1 \quad 6 \quad -1 \quad -6 \;\to\; 1 \quad 7 \quad 6 \quad 0$$

The quotient is \(x^2 + 7x + 6 = (x+1)(x+6)\), so

$$f(x) = (x-1)(x+1)(x+6)$$

**Check:** Expand \((x-1)(x+1)(x+6) = (x^2-1)(x+6) = x^3 + 6x^2 - x - 6\), which matches \(f(x)\). Also \(f(1) = 0\) ✓ and \(f(-2) = -8+24+2-6 = 12\) ✓, matching both given conditions.

**Common mistake:** substituting \(x = -2\) into \((x+2)\) to get "remainder \(= f(2)\)" instead of \(f(-2)\) — the remainder theorem for a divisor \((x-k)\) always uses \(f(k)\), so for \((x+2) = (x-(-2))\) the correct substitution is \(x=-2\), not \(x=2\).

## Answer

1. \(a = 6\), \(b = -1\)
2. \(f(x) = (x-1)(x+1)(x+6)\)
