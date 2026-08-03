---
title: Speed at the bottom of a slope with friction using energy conservation
subject: physics
topic: Work, Energy and Power
level: O-Level
difficulty: Medium
description: A block slides down a rough 30° slope; use energy conservation, accounting for work done against friction, to find its speed at the bottom.
date: 2026-08-04
---

## Question

A block of mass 2 kg starts from rest at the top of a slope 5 m long, inclined at \(30^\circ\) to the horizontal. As it slides down, a constant friction force of 3 N acts on it. Taking \(g = 10\ \text{m/s}^2\), find the speed of the block when it reaches the bottom of the slope.

## Solution

**Step 1 — Find the height dropped.** The block travels 5 m along the slope, which is inclined at \(30^\circ\), so the vertical height lost is

$$h = 5\sin 30^\circ = 5 \times 0.5 = 2.5\ \text{m}$$

**Step 2 — Loss in gravitational potential energy.**

$$\Delta PE = mgh = 2 \times 10 \times 2.5 = 50\ \text{J}$$

**Step 3 — Work done against friction.** The friction force of 3 N acts over the full 5 m travelled along the slope:

$$W_{friction} = F \times d = 3 \times 5 = 15\ \text{J}$$

**Step 4 — Apply the work–energy principle.** Not all of the lost PE becomes kinetic energy — some is dissipated as heat by friction:

$$KE_{gained} = \Delta PE - W_{friction} = 50 - 15 = 35\ \text{J}$$

**Step 5 — Solve for speed.**

$$\frac{1}{2}mv^2 = 35 \quad\Rightarrow\quad v^2 = \frac{2 \times 35}{2} = 35 \quad\Rightarrow\quad v = \sqrt{35} = 5.92\ \text{m/s (3 s.f.)}$$

**Alternative check using Newton's second law.** The net force along the slope is the component of weight along the slope minus friction:

$$F_{net} = mg\sin 30^\circ - 3 = (2)(10)(0.5) - 3 = 10 - 3 = 7\ \text{N}$$

$$a = \frac{F_{net}}{m} = \frac{7}{2} = 3.5\ \text{m/s}^2$$

Using \(v^2 = u^2 + 2as\) with \(u=0\), \(s=5\):

$$v^2 = 0 + 2(3.5)(5) = 35 \quad\Rightarrow\quad v = \sqrt{35} = 5.92\ \text{m/s}$$ ✓ matches the energy method.

**Common mistake:** using the slope length (5 m) as the height when calculating \(\Delta PE\), instead of resolving it into the vertical height \(h = 5\sin 30^\circ\). Only the vertical drop determines gravitational PE lost — the friction work, by contrast, correctly uses the full distance travelled *along* the slope, since friction acts along the direction of motion.

## Answer

Speed at the bottom of the slope = **5.92 m/s** (3 s.f.)
