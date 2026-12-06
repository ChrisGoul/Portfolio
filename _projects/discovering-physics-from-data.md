---
title: "Discovering Physics From Data"
order: 3
lede: >-
  I built a symbolic search that learns equations from simulated motion and
  tests them by rolling new systems forward. It recovered the pendulum law
  and reproduced Mercury-like relativistic precession.
description: >-
  Recovering equations for pendulums and orbits from data with symbolic
  regression, then testing where the same search breaks.
meta: ["Symbolic regression", "Orbital dynamics", "Python and CUDA"]
---

I wanted to see whether a model could turn recorded motion into a readable equation. I started with [Miles Cranmer’s PySR paper](https://arxiv.org/abs/2305.01582), then built a small search that composes expressions from basic operators, fits constants, and reuses pieces it discovers.

## Orbits from ephemerides

I fitted an inverse-square law to Sun-centered JPL Horizons data, assuming a radial force. I held out Mars and Saturn and initialized each rollout with a single position and velocity. The learned trajectories matched the shapes closely. Saturn’s position drifted more over its 29-year orbit, where the single-force model leaves out planetary perturbations. [JPL Horizons](https://ssd-api.jpl.nasa.gov/doc/horizons.html)

<figure class="full">
<img src="{{ '/assets/symbolic-physics/orbital-comparison.gif' | relative_url }}" alt="Animated JPL and learned orbits for Mars and Saturn, with the distance between their positions shown at each step" width="990" height="616">
<figcaption>Each panel plays one local orbit at the same screen pace. Cyan shows JPL Horizons and orange shows the learned rollout.</figcaption>
</figure>

## Relativistic corrections from raw states

An early experiment gave the learner candidate correction terms. In the stricter run, it received Cartesian position, velocity, central mass, and acceleration from 4,200 noise-free simulator states. It used addition, subtraction, multiplication, division, and square root. It built the dominant law, then generated correction candidates from products of the inputs and denominators built from expressions it had already found.

The discovered law reproduced **42.97961596 arcseconds per century** of perihelion advance on a separate Mercury-like rollout. The simulator gave **42.97961605**. The training system was an isolated Sun–planet simulation.

<figure class="full">
<img src="{{ '/assets/symbolic-physics/precession.png' | relative_url }}" alt="A century of simulated and learned perihelion advance, with their small difference plotted below" loading="lazy">
<figcaption>The two curves nearly overlap. The lower panel shows their difference in arcseconds.</figcaption>
</figure>

## Where the same search breaks

The recursive search also recovered the variable-length pendulum’s gravity and radial-motion terms. With fixed settings on seven AI Feynman equations, the reusable-block search and PySR both recovered capacitor voltage, the Einstein diffusion relation, and the refraction relation to numerical precision. Both missed the exact center-of-mass and Lorentz time formulas at the tested budgets.

<figure class="full">
<img src="{{ '/assets/symbolic-physics/benchmark.png' | relative_url }}" alt="Held-out errors for two symbolic search methods across seven equations, with three results near numerical precision" loading="lazy">
<figcaption>Each model trained on 1,024 generated examples. The upper quarter of the first input range was reserved for testing. Sine and exponential were outside the shared five-operator grammar.</figcaption>
</figure>

The historical Hubble and Kepler data from EmpiricalBench were harder. The same search overfit Hubble’s data and missed Kepler’s power law. Recovering an equation from an accurate simulator is a starting point for testing what holds up on observations. [AI Feynman](https://arxiv.org/abs/1905.11481) · [EmpiricalBench](https://arxiv.org/html/2305.01582#S3.SS2)
