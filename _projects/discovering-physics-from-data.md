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

The fitted radial acceleration was `a_r = −0.0002959234222 / r²` in AU/day², with distance in AU.

<figure class="full">
<img src="{{ '/assets/symbolic-physics/orbital-comparison.gif' | relative_url }}" alt="Animated JPL and learned orbits for Mars and Saturn, with the distance between their positions shown at each step" width="990" height="616">
<figcaption>Each panel plays one local orbit at the same screen pace. Cyan shows JPL Horizons and orange shows the learned rollout.</figcaption>
</figure>

## Relativistic corrections from raw states

An early experiment gave the learner candidate correction terms. In the stricter run, it received Cartesian position, velocity, central mass, and acceleration from 4,200 noise-free simulator states. It used addition, subtraction, multiplication, division, and square root. It built the dominant law, then generated correction candidates from products of the inputs and denominators built from expressions it had already found.

### What the equations reveal

The two acceleration components were fitted independently. Here are their terms, rearranged and rounded for readability. Mass M is in solar masses, distance is in AU, and time is in days.

<pre><code>r = sqrt(x² + y²)

aₓ = −2.959122083e−4 M x / r³
     +1.168335814e−11 M² x / r⁴
     +M / r³ (2.961188615e−8 x vₓ² − 9.870628718e−9 x vᵧ²
               +3.948251487e−8 y vₓvᵧ)

aᵧ = −2.959122083e−4 M y / r³
     +1.168335816e−11 M² y / r⁴
     +M / r³ (2.961188615e−8 y vᵧ² − 9.870628720e−9 y vₓ²
               +3.948251487e−8 x vₓvᵧ)</code></pre>

The equations show three features of first-order relativistic orbital dynamics. Acceleration depends on **velocity direction** as well as speed. The velocity terms scale with **M**, while the added position-only term scales with **M²**. And the velocity coefficients independently converge to the ratio **3 : −1 : 4** in both axes. That pattern combines into a speed-squared radial term and a term proportional to the velocity vector times the radial dot product.

The ratio of the fitted Newtonian coefficient to the magnitude of the negative velocity coefficient implies **299,792.458 km/s** when interpreted as c². The learner was given no value for c. That identification comes from recognizing the structure of the fitted equation and comparing it with the first post-Newtonian model that generated the data. [Reference equation](https://book.orbit-r.com/16-limits-and-extensions.html)

The discovered law reproduced **42.97961596 arcseconds per century** of perihelion advance on a separate Mercury-like rollout. The simulator gave **42.97961605**. The training system was an isolated Sun–planet simulation.

<figure class="full">
<img src="{{ '/assets/symbolic-physics/precession.png' | relative_url }}" alt="A century of simulated and learned perihelion advance, with their small difference plotted below" loading="lazy">
<figcaption>The two curves nearly overlap. The lower panel shows their difference in arcseconds.</figcaption>
</figure>

## Where the same search breaks

The recursive search also recovered `θ̈ = −9.80999964 sin(θ)/r − 1.99999952 ω ṙ/r` for the variable-length pendulum. With fixed settings on seven AI Feynman equations, the reusable-block search and PySR both recovered capacitor voltage, the Einstein diffusion relation, and the refraction relation to numerical precision. Both missed the exact center-of-mass and Lorentz time formulas at the tested budgets.

<figure class="full">
<img src="{{ '/assets/symbolic-physics/benchmark.png' | relative_url }}" alt="Held-out errors for two symbolic search methods across seven equations, with three results near numerical precision" loading="lazy">
<figcaption>Each model trained on 1,024 generated examples. The upper quarter of the first input range was reserved for testing. Sine and exponential were outside the shared five-operator grammar.</figcaption>
</figure>

The historical Hubble and Kepler data from EmpiricalBench were harder. The same search overfit Hubble’s data and missed Kepler’s power law. Recovering an equation from an accurate simulator is a starting point for testing what holds up on observations. [AI Feynman](https://arxiv.org/abs/1905.11481) · [EmpiricalBench](https://arxiv.org/html/2305.01582#S3.SS2)
