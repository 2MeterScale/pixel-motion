---
name: pixel-motion
description: Use when animating a pixel-art character in code (pixelfx acts, pose keys, sprite frames) - attacks, hits, jumps, landings - or when such a motion looks stiff, floaty, weightless, evenly paced, sliding, or like a slideshow, and before showing any animated act to its owner.
---

# Pixel motion (director)

## Overview

A pixel act looks good when the **time is uneven, the body moves in order, and the fastest part is one deliberately wrong drawing**. Each of those is a department with its own skill. This file only routes.

Untrained acts fail the same way every time (measured on baselines): every drawing held 83 ms, every part starting on the same drawing, a planted pose sliding along the floor, an after-image used in place of a smear, nothing carried past contact.

## Order of work

1. **Timing sheet first.** REQUIRED SUB-SKILL: pixel-motion-timing. Beats and holds in ms, before any pose.
2. **Key poses.** REQUIRED SUB-SKILL: pixel-motion-posing.
3. **Order inside the body.** REQUIRED SUB-SKILL: pixel-motion-secondary.
4. **Where the mass is.** REQUIRED SUB-SKILL: pixel-motion-weight (always for jumps, landings, heavy weapons, any travel across the floor).
5. **Contact.** REQUIRED SUB-SKILL: pixel-motion-impact (any hit or landing).
6. **The fast part.** REQUIRED SUB-SKILL: pixel-motion-smears (any limb that crosses the body 12 px or more in under 83 ms; not a jump's take-off, where the whole body moves).
7. **Measure before showing.** REQUIRED SUB-SKILL: pixel-motion-review. No act is shown without its numbers.

**An act with no blow** (idle, breathing, a weight shift, a slow turn): REQUIRED SUB-SKILL: pixel-motion-quiet-acting, in place of the weight, smears and impact steps.

## Engine facts every department relies on (pixelfx 0.3)

| Fact | Consequence |
|---|---|
| Between eased keys the limbs step every 1/12 s counted from the key; root `x`, `y` glide every frame | An eased segment must be a whole number of 83 ms steps, or a 17 ms sliver drawing appears. A root that glides under a stepped pose skates |
| `"snap"` holds the previous pose, then jumps on the key | The only way to get a drawing shorter than 83 ms, and to move the root together with the pose |
| The effect is drawn only from `t = 0` | Put `t = 0` on the first drawing the effect must paint (the smear), not on contact |
| A hit's `stop` freezes body, target and effect alike | Whatever is on screen at the hit is held: it must be the clean contact drawing |
| No scale field in a pose | Squash is `crouch` plus spread feet and hands; stretch is toes, straight limbs and `y` |
| `ghost` paints after-images as light | It is a trail for dashes. It is not a smear |

## Worked example

`example-punch.js` beside this file (with `smear.js` from pixel-motion-smears) is one act that passes every department; each line is tagged with the skill that asked for it. Read it before writing your first act.

## Sources

`SOURCES.md` beside this file lists what the numbers come from and which are unsourced starting values.
