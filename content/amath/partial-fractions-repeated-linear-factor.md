---
title: Partial fractions with a repeated linear factor (3x² − 3x + 3)/((x+1)(x−2)²)
subject: amath
topic: Partial Fractions
level: O-Level
difficulty: Medium
description: Decompose a rational expression with a repeated linear factor into partial fractions, step by step.
date: 2026-07-29
---

## Question

Express \(\dfrac{3x^2 - 3x + 3}{(x+1)(x-2)^2}\) in partial fractions.

## Solution

**Step 1 — Set up the correct form.**

Because \((x-2)\) is a **repeated** factor, it must contribute two separate terms — one for \((x-2)\) and one for \((x-2)^2\):

$$\frac{3x^2 - 3x + 3}{(x+1)(x-2)^2} = \frac{A}{x+1} + \frac{B}{x-2} + \frac{C}{(x-2)^2}$$

**Step 2 — Clear the denominators.**

$$3x^2 - 3x + 3 = A(x-2)^2 + B(x+1)(x-2) + C(x+1)$$

**Step 3 — Substitute convenient values of \(x\).**

Let \(x = 2\) (removes the \(A\) and \(B\) terms):

$$3(4) - 3(2) + 3 = C(3) \;\Rightarrow\; 9 = 3C \;\Rightarrow\; C = 3$$

Let \(x = -1\) (removes the \(B\) and \(C\) terms):

$$3(1) - 3(-1) + 3 = A(9) \;\Rightarrow\; 9 = 9A \;\Rightarrow\; A = 1$$

**Step 4 — Find \(B\) by comparing coefficients of \(x^2\).**

On the right, the \(x^2\) coefficient is \(A + B\). On the left it is \(3\):

$$A + B = 3 \;\Rightarrow\; 1 + B = 3 \;\Rightarrow\; B = 2$$

**Step 5 — Check by re-expanding.**

$$A(x-2)^2 + B(x+1)(x-2) + C(x+1) = (x^2-4x+4) + 2(x^2-x-2) + 3(x+1)$$
$$= x^2 - 4x + 4 + 2x^2 - 2x - 4 + 3x + 3 = 3x^2 - 3x + 3 \checkmark$$

This matches the original numerator, confirming the decomposition.

**Common mistake:** writing only \(\dfrac{B}{(x-2)^2}\) for the repeated factor and forgetting the extra \(\dfrac{B}{x-2}\) term — a repeated linear factor \((x-2)^2\) always needs **both** \(\dfrac{B}{x-2}\) and \(\dfrac{C}{(x-2)^2}\) in the decomposition.

## Answer

$$\frac{3x^2 - 3x + 3}{(x+1)(x-2)^2} = \frac{1}{x+1} + \frac{2}{x-2} + \frac{3}{(x-2)^2}$$
