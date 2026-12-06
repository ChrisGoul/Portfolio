---
title: "Discovering Physics From Data"
order: 3
lede: >-
  I built a symbolic search that learns equations from simulated motion and
  tests them by rolling new systems forward. It recovered the pendulum law
  and recovered the terms of a first-order relativistic orbital equation from
  timestamped positions and velocities.
description: >-
  Recovering equations for pendulums and orbits from data with symbolic
  regression, then testing where the same search breaks.
meta: ["Symbolic regression", "Orbital dynamics", "Python and CUDA"]
---

I wanted to see whether a model could turn recorded motion into a readable equation. I started with [Miles Cranmer’s PySR paper](https://arxiv.org/abs/2305.01582), then built a small search that composes expressions from basic operators, fits constants, and reuses pieces it discovers.

## Orbits from ephemerides

I fitted an inverse-square law to Sun-centered JPL Horizons data, assuming a radial force. I held out Mars and Saturn and initialized each rollout with a single position and velocity. The learned trajectories matched the shapes closely. Saturn’s position drifted more over its 29-year orbit, where the single-force model leaves out planetary perturbations. [JPL Horizons](https://ssd-api.jpl.nasa.gov/doc/horizons.html)

The fitted radial acceleration was `a_r = −0.0002959234222 / r²` in AU/day², with distance in AU.

<figure class="full">
<img src="{{ '/assets/symbolic-physics/orbital-comparison.gif' | relative_url }}" alt="Animated JPL and learned orbits for Mars and Saturn, with the distance between their positions shown at each step" width="990" height="616">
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
<img src="{{ '/assets/symbolic-physics/benchmark.png' | relative_url }}" alt="Held-out errors for two symbolic search methods across seven equations, with three results near numerical precision" loading="lazy">
<figcaption>Each model trained on 1,024 generated examples. The upper quarter of the first input range was reserved for testing. Sine and exponential were outside the shared five-operator grammar.</figcaption>
</figure>

The historical Hubble and Kepler data from EmpiricalBench were harder. The same search overfit Hubble’s data and missed Kepler’s power law. Recovering an equation from an accurate simulator is a starting point for testing what holds up on observations. [AI Feynman](https://arxiv.org/abs/1905.11481) · [EmpiricalBench](https://arxiv.org/html/2305.01582#S3.SS2)
