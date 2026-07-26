---
title: Final temperature when mixing hot and cold water (calorimetry)
subject: physics
topic: Thermal Physics — Specific Heat Capacity
level: O-Level
difficulty: Medium
description: Calculate the final steady temperature when hot and cold water are mixed in an insulated container, using conservation of heat energy.
date: 2026-07-27
---

## Question

200 g of water at 80°C is poured into an insulated container holding 300 g of water at 20°C. Assuming no heat is lost to the container or surroundings, calculate the final temperature of the mixture.

(Specific heat capacity of water, \(c = 4200\ \text{J kg}^{-1}\ ^\circ\text{C}^{-1}\))

## Solution

**Step 1 — Convert masses to kilograms.**

$$m_1 = 200\text{ g} = 0.200\text{ kg (hot)}, \qquad m_2 = 300\text{ g} = 0.300\text{ kg (cold)}$$

**Step 2 — Apply conservation of energy.** Since the container is insulated, heat lost by the hot water equals heat gained by the cold water. Both are the same liquid, so the specific heat capacity \(c\) cancels:

$$m_1 c (80 - T) = m_2 c (T - 20)$$

$$0.200(80 - T) = 0.300(T - 20)$$

**Step 3 — Solve for \(T\).**

$$16 - 0.200T = 0.300T - 6$$

$$22 = 0.500T$$

$$T = 44^\circ\text{C}$$

**Step 4 — Check by computing both heat quantities directly.**

$$Q_{\text{lost}} = m_1 c (80 - 44) = 0.200 \times 4200 \times 36 = 30\,240\text{ J}$$

$$Q_{\text{gained}} = m_2 c (44 - 20) = 0.300 \times 4200 \times 24 = 30\,240\text{ J}$$

The two quantities are equal, confirming energy is conserved and \(T = 44^\circ\text{C}\) is correct.

**Common mistake:** forgetting to convert grams to kilograms (or equivalently forgetting that the units cancel only if masses are in consistent units), and setting up the equation with the masses swapped, e.g. pairing the larger mass with the smaller temperature difference instead of the larger one — the more massive body of water changes temperature by a smaller amount.

## Answer

The final temperature of the mixture is **44°C**.
