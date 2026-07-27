---
title: Probability that two balls drawn without replacement are the same colour
subject: emath
topic: Probability
level: O-Level
difficulty: Medium
description: Use a tree diagram approach to find the probability that two balls drawn without replacement from a bag are the same colour.
date: 2026-07-28
---

## Question

A bag contains 5 red balls and 3 blue balls. Two balls are drawn at random from the bag, one after another, **without replacement**.

Find the probability that the two balls drawn are the **same colour**.

## Solution

**Step 1 — Set up the two cases.** "Same colour" means either both balls are red, or both balls are blue. There are \(5+3=8\) balls in total at the first draw.

**Step 2 — Probability both are red.** For the first ball to be red: \(P(\text{red}) = \dfrac{5}{8}\). Since one red ball is removed and not replaced, 4 red balls remain out of 7 total for the second draw:

$$P(\text{RR}) = \frac{5}{8} \times \frac{4}{7} = \frac{20}{56} = \frac{5}{14}$$

**Step 3 — Probability both are blue.** Similarly:

$$P(\text{BB}) = \frac{3}{8} \times \frac{2}{7} = \frac{6}{56} = \frac{3}{28}$$

**Step 4 — Combine using the addition rule.** The two cases (RR and BB) are mutually exclusive, so:

$$P(\text{same colour}) = P(\text{RR}) + P(\text{BB}) = \frac{5}{14} + \frac{3}{28} = \frac{10}{28} + \frac{3}{28} = \frac{13}{28}$$

**Check using combinations.** The number of ways to choose 2 balls from 8 is \(\binom{8}{2} = 28\). The number of ways to choose 2 red from 5 is \(\binom{5}{2} = 10\), and 2 blue from 3 is \(\binom{3}{2} = 3\). So:

$$P(\text{same colour}) = \frac{10+3}{28} = \frac{13}{28}$$

This matches the tree-diagram method exactly. ✓ As a decimal, \(\dfrac{13}{28} \approx 0.464\) (3 s.f.).

**Common mistake:** using \(\dfrac{5}{8}\) and \(\dfrac{3}{8}\) for *both* draws (i.e. treating the draws as independent, "with replacement"), which wrongly gives \(P(\text{RR}) = \frac{25}{64}\) and \(P(\text{BB}) = \frac{9}{64}\). Because a ball is removed and not replaced, the denominator must decrease to 7 and the relevant numerator must decrease by 1 for the second draw.

## Answer

$$P(\text{same colour}) = \frac{13}{28} \approx 0.464$$
