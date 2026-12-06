---
title: "Discovering Physics From Data"
order: 3
lede: >-
  I built a symbolic search that learns equations from simulated motion trajectory data, and
  tests them by rolling new systems forward. It recovered the pendulum law
  and recovered the terms of a first-order relativistic orbital equation (among others) from
  timestamped positions and velocities.
description: >-
  Recovering equations for pendulums and orbits from data with symbolic
  regression.
meta: ["Symbolic regression", "Orbital dynamics", "Python and CUDA"]
---

I wanted to see whether a model could turn trajectory data into a readable equation. I started with [Miles Cranmer’s PySR paper](https://arxiv.org/abs/2305.01582), then built a small search that composes governing equations when given trajectory data for a complex system.

## Architecture

### Trajectory objective

Given a sequence of observed states, symbolic regression fits one expression for the rate of change of each state variable. The loss is the squared difference between the observed change over a time window and the integral of the candidate rate over that window. The integral is approximated by a weighted sum at the interior samples.

<figure>
<img src="../assets/symbolic-physics/architecture-window.png" srcset="{{ '/assets/symbolic-physics/architecture-window.png' | relative_url }}" alt="The measured change between endpoints is compared with a weighted sum of the rates predicted at four interior samples." width="1440" height="531">
</figure>

### Expression search

Expressions are represented as trees with inputs or constants at the leaves and arithmetic operators at the internal nodes. The orbital search first fits a single fraction, then generates candidate correction terms from its subtrees and the original inputs. A beam search adds one term per round, refits the coefficients by least squares, and retains the combinations with the lowest loss. This search order suits the orbital examples, where the relativistic correction is small compared with the Newtonian term.

<figure>
<img src="../assets/symbolic-physics/architecture-search.png" srcset="{{ '/assets/symbolic-physics/architecture-search.png' | relative_url }}" alt="The search finds a fraction, reuses parts of its tree to build extra terms, then fits and ranks term combinations." width="1440" height="666">
</figure>

### Worked example from the orbit search

The target is the rate of change of horizontal velocity, `dvₓ/dt`. The dense trajectory run produced the following equation in three steps.

1. **Fit the base term.** The search selected `xM/D`, where `S = x² + y²` and `D = S√S`. The tree below shows the selected fraction before applying its fitted coefficient.

<figure>
<img src="../assets/symbolic-physics/architecture-orbit-tree.png" srcset="{{ '/assets/symbolic-physics/architecture-orbit-tree.png' | relative_url }}" alt="Expression tree with division at the root, x times M in the numerator, and S times square root of S in the denominator. S is the subtree x times x plus y times y." width="1440" height="657">
</figure>

2. **Generate a correction.** Reusing `D`, the search tried `Myvₓvᵧ/D` and selected it as the best one-term addition. The next round could replace earlier terms as it compared larger combinations.
3. **Refit the final combination.** The winning model used four corrections. Least squares estimated their coefficients jointly with the coefficient of the base term. Rounded values are shown below.

<pre><code>dvₓ/dt = −2.959122083e−4 xM/D
         +1.168335870e−11 xM²/S²
         +2.961188707e−8 Mxvₓ²/D
         −9.870627793e−9 Mxvᵧ²/D
         +3.948251528e−8 Myvₓvᵧ/D</code></pre>

## Orbits

I fitted an inverse-square law to Sun-centered JPL Horizons data, assuming a radial force, as a simplified first test. I held out Mars and Saturn and initialized each rollout with a single position and velocity. The system's learned trajectories matched the shapes closely. Saturn’s position drifted more over its 29-year orbit, where the single-force model leaves out planetary perturbations. [JPL Horizons](https://ssd-api.jpl.nasa.gov/doc/horizons.html)

The fitted radial acceleration was `a_r = −0.0002959234222 / r²` in AU/day², with distance in AU.

<figure class="full">
<img src="../assets/symbolic-physics/orbital-comparison.gif" srcset="{{ '/assets/symbolic-physics/orbital-comparison.gif' | relative_url }}" alt="Animated JPL and learned orbits for Mars and Saturn, with the distance between their positions shown at each step" width="990" height="616">
<figcaption>Each panel plays one local orbit at the same screen pace. Cyan shows JPL Horizons and orange shows the learned rollout.</figcaption>
</figure>

## Relativistic equations from trajectories

I gave the learner timestamped positions and velocities from 130 noise-free simulated trajectories. Central mass was a recorded input. Each candidate equation was integrated across short windows and scored against the recorded change in state. The search received no acceleration labels, radius feature, or candidate force terms. It used addition, subtraction, multiplication, division, and square root.

### What the equations reveal

Both position equations simplified to `dx/dt = vₓ` and `dy/dt = vᵧ`, with fitted multipliers within 4 × 10⁻¹⁵ of one. The independently fitted velocity equations are shown below. I rearranged and rounded the expressions for readability. Mass M is in solar masses, distance is in AU, and time is in days.

<pre><code>r = sqrt(x² + y²)

aₓ = −2.959122083e−4 M x / r³
     +1.168335868e−11 M² x / r⁴
     +M / r³ (2.961188707e−8 x vₓ² − 9.870627791e−9 x vᵧ²
               +3.948251528e−8 y vₓvᵧ)

aᵧ = −2.959122083e−4 M y / r³
     +1.168335853e−11 M² y / r⁴
     +M / r³ (2.961188688e−8 y vᵧ² − 9.870628270e−9 y vₓ²
               +3.948251346e−8 x vₓvᵧ)</code></pre>

The equations show three features of first-order relativistic orbital dynamics. Acceleration depends on **velocity direction** as well as speed. The velocity terms scale with **M**, while the added position-only term scales with **M²**. And the velocity coefficients independently converge to the ratio **3 : −1 : 4** in both axes. That pattern combines into a speed-squared radial term and a term proportional to the velocity vector times the radial dot product.

I checked the symbolic terms against the first post-Newtonian test-particle equation. **All five terms per axis matched after algebraic simplification.** The largest relative coefficient error was **9.4 × 10⁻⁸**. The fitted ratios also imply a speed of light of about **299,792.5 km/s** when interpreted through that reference equation. The code supplied no value for c to the learner. [Reference equation](https://book.orbit-r.com/16-limits-and-extensions.html)

This search looks for a dominant fraction and then adds corrections built from products of raw inputs and powers of blocks it discovers. That structure is a search assumption. With one-day observation windows, it found extra terms, so the exact structural match applies to the dense, noise-free run.

## Where the same search breaks

The recursive search also recovered `θ̈ = −9.80999964 sin(θ)/r − 1.99999952 ω ṙ/r` for the variable-length pendulum. With fixed settings on seven AI Feynman equations, the reusable-block search and PySR both recovered capacitor voltage, the Einstein diffusion relation, and the refraction relation to numerical precision. Both missed the exact center-of-mass and Lorentz time formulas at the tested budgets.

<figure class="full">
<img src="../assets/symbolic-physics/benchmark.png" srcset="{{ '/assets/symbolic-physics/benchmark.png' | relative_url }}" alt="Held-out errors for two symbolic search methods across seven equations, with three results near numerical precision" loading="lazy">
<figcaption>Each model trained on 1,024 generated examples. The upper quarter of the first input range was reserved for testing. Sine and exponential were outside the shared five-operator grammar.</figcaption>
</figure>

The historical Hubble and Kepler data from EmpiricalBench were harder. The same search overfit Hubble’s data and missed Kepler’s power law. Recovering an equation from an accurate simulator is a starting point for testing what holds up on observations. [AI Feynman](https://arxiv.org/abs/1905.11481) · [EmpiricalBench](https://arxiv.org/html/2305.01582#S3.SS2)
