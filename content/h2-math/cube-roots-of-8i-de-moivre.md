---
title: Finding the cube roots of 8i using de Moivre's theorem
subject: h2-math
topic: Complex Numbers
level: A-Level
difficulty: Hard
description: Solve z³ = 8i for all complex roots in exact Cartesian form using the modulus-argument form and de Moivre's theorem.
date: 2026-07-28
---

## Question

Find, in exact Cartesian form \(x + iy\), all complex numbers \(z\) satisfying

$$z^3 = 8i$$

## Solution

**Step 1 — Write \(8i\) in modulus-argument form.** \(8i\) lies on the positive imaginary axis, so its modulus is \(8\) and its principal argument is \(\dfrac{\pi}{2}\):

$$8i = 8\left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right)$$

To capture all cube roots, include all coterminal arguments:

$$8i = 8\left[\cos\left(\frac{\pi}{2} + 2k\pi\right) + i\sin\left(\frac{\pi}{2} + 2k\pi\right)\right], \quad k \in \mathbb{Z}$$

**Step 2 — Let \(z = r(\cos\theta + i\sin\theta)\) and apply de Moivre's theorem.**

$$z^3 = r^3(\cos 3\theta + i \sin 3\theta) = 8\left(\cos\left(\frac{\pi}{2}+2k\pi\right) + i\sin\left(\frac{\pi}{2}+2k\pi\right)\right)$$

Equating moduli: \(r^3 = 8 \Rightarrow r = 2\).

Equating arguments: \(3\theta = \dfrac{\pi}{2} + 2k\pi \Rightarrow \theta = \dfrac{\pi}{6} + \dfrac{2k\pi}{3}\).

**Step 3 — Take \(k = 0, 1, 2\)** to get three distinct roots with arguments in \((-\pi, \pi]\):

- \(k=0\): \(\theta = \dfrac{\pi}{6}\)
- \(k=1\): \(\theta = \dfrac{\pi}{6} + \dfrac{2\pi}{3} = \dfrac{5\pi}{6}\)
- \(k=2\): \(\theta = \dfrac{\pi}{6} + \dfrac{4\pi}{3} = \dfrac{3\pi}{2} \equiv -\dfrac{\pi}{2}\) (subtracting \(2\pi\) to bring it into range)

**Step 4 — Convert each root to Cartesian form** using \(r = 2\):

$$z_1 = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) = 2\left(\frac{\sqrt3}{2} + \frac{i}{2}\right) = \sqrt3 + i$$

$$z_2 = 2\left(\cos\frac{5\pi}{6} + i\sin\frac{5\pi}{6}\right) = 2\left(-\frac{\sqrt3}{2} + \frac{i}{2}\right) = -\sqrt3 + i$$

$$z_3 = 2\left(\cos\left(-\frac{\pi}{2}\right) + i\sin\left(-\frac{\pi}{2}\right)\right) = 2(0 - i) = -2i$$

**Check by direct cubing.** For \(z_1 = \sqrt3 + i\):

$$z_1^2 = 3 + 2\sqrt3\,i - 1 = 2 + 2\sqrt3\,i$$
$$z_1^3 = (2+2\sqrt3\,i)(\sqrt3+i) = 2\sqrt3 + 2i + 6i + 2\sqrt3\,i^2 = (2\sqrt3-2\sqrt3) + 8i = 8i \checkmark$$

For \(z_3 = -2i\): \(z_3^3 = -8i^3 = -8(-i) = 8i\) ✓. (The check for \(z_2\) follows the same pattern and also gives \(8i\).)

**Common mistake:** finding only one root (usually by inspection, e.g. spotting \(z=-2i\)) and stopping there. A cubic equation over \(\mathbb{C}\) always has exactly three roots — forgetting to add \(2k\pi\) before dividing the argument by 3 misses the other two.

## Answer

$$z = \sqrt3 + i, \quad -\sqrt3 + i, \quad -2i$$
