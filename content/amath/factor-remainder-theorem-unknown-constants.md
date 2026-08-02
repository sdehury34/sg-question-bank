---
title: Finding unknown constants using the factor and remainder theorem
subject: amath
topic: Remainder and Factor Theorem
level: O-Level
difficulty: Medium
description: Use the factor theorem and remainder theorem together to find two unknown coefficients in a cubic polynomial.
date: 2026-08-03
---

## Question

Given that \(f(x) = x^3 + ax^2 + bx - 6\), and that \((x - 2)\) is a factor of \(f(x)\), find the values of \(a\) and \(b\) if the remainder when \(f(x)\) is divided by \((x + 1)\) is \(-12\).

## Solution

**Step 1 — Translate "(x − 2) is a factor" into an equation.** By the factor theorem, \((x-2)\) is a factor of \(f(x)\) if and only if \(f(2) = 0\).

$$f(2) = (2)^3 + a(2)^2 + b(2) - 6 = 8 + 4a + 2b - 6 = 4a + 2b + 2$$

Setting this to zero:

$$4a + 2b + 2 = 0 \quad\Rightarrow\quad 2a + b = -1 \qquad (1)$$

**Step 2 — Translate the remainder condition.** By the remainder theorem, dividing \(f(x)\) by \((x+1)\) leaves a remainder of \(f(-1)\).

$$f(-1) = (-1)^3 + a(-1)^2 + b(-1) - 6 = -1 + a - b - 6 = a - b - 7$$

Setting this equal to the given remainder \(-12\):

$$a - b - 7 = -12 \quad\Rightarrow\quad a - b = -5 \qquad (2)$$

**Step 3 — Solve equations (1) and (2) simultaneously.**

$$(1) + (2): \quad (2a + b) + (a - b) = -1 + (-5)$$
$$3a = -6 \quad\Rightarrow\quad a = -2$$

Substituting into (2): \(-2 - b = -5 \Rightarrow b = 3\).

**Step 4 — Check by direct substitution.** With \(a = -2\) and \(b = 3\):

$$f(x) = x^3 - 2x^2 + 3x - 6$$

$$f(2) = 8 - 8 + 6 - 6 = 0 \checkmark \qquad f(-1) = -1 - 2 - 3 - 6 = -12 \checkmark$$

Both conditions hold, and as a further check, \(f(x)\) factorises cleanly as \((x-2)(x^2+3)\), confirming \((x-2)\) is indeed a factor.

## Answer

\(a = -2\) and \(b = 3\).

**Common mistake:** students often apply the factor theorem correctly but then mishandle the sign when substituting a negative value into the remainder theorem — e.g. writing \((-1)^2\) as \(-1\) instead of \(1\), or \((-1)^3\) as \(1\) instead of \(-1\). Always evaluate each power of the negative number separately before combining terms.
