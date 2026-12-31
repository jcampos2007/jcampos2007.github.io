---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

!!THIS WEBSITE IS CURRENTLY UNDER CONSTRUCTION!!

Hello! I am currently an accelerated B.S./M.S. student in Mathematics with a specialization in Analysis and minor in Physics at New Mexico Tech. My long-term goal is to earn a Ph.D. in Mathematical Physics and to pursue a career as a professor. My coursework reflects this interdisciplinary focus across mathematics, computation, and theoretical physics:

- **Completed:** Complex Analysis, Systems of ODEs, Bifurcation Theory, Introductory Differential Geometry, two semesters of Computational Physics, Introductory Abstract Algebra, First semester of Methods of Mathematical Physics, Basic Concepts of Analysis, Intermediate Mechanics, and Electricity & Magnetism.
- **Upcoming (Spring 2027):** Second semester of Methods of Mathematical Physics, Real Analysis, Functional Analysis, Nonlinear Dynamics and Chaos, Radiation & Optics, and Introductory Quantum Theory.

Research
======
My first research experience was with the [MCURE](https://www.coloradocollege.edu/academics/dept/mathcs/mcure/mcure2026.html) team at Colorado College during Summer 2026. The core focus of the program was applying mathematical and computational methods to answer questions about fairness and representation in electoral systems. My group included myself and two other students (Finn Braun, Julien Lee) from Colorado College, and we worked on the Define-Combine Procedure (DCP), originally proposed by Palmer, Schneer, and DeLuca in 2023. DCP was originally proposed as a more fair alternative to the Unilateral Redistricting Procedure (URP), allowing two opposing parties to both contribute to an electoral map. Suppose a region must be divided into $$N$$ population-balanced districts. The first player, called the Definer, divides the region into $$2N$$ population-balanced subdistricts, i.e. "defining" the underlying map; the second player, called the Combiner, then "combines" pairs of neighboring subdistricts, resulting in the final districting map. In their [original paper](https://www.cambridge.org/core/journals/political-analysis/article/partisan-solution-to-partisan-gerrymandering-the-definecombine-procedure/B0792DD0A49332944F2AF5FF6828E275), Palmer, Schneer, and DeLuca acknowledge that this method confers a systemic "Definer's advantage"; that is, the Definer holds more map-drawing power than the Combiner. My group shows that in a continuous setting and in a limited discrete setting, DCP and URP perform exactly identically, with the unilateral power going to the Definer. We produced lower bounds for the number of safe seats both parties can achieve as Definer in all 44 states with at least two congressional districts.

My current research with [Dr. Ivan Avramidi](https://sites.google.com/nmt.edu/avramidi/) lies in spinor geometry. Spinors are mathematical objects that act like "rank-$$\frac{1}{2}$$ tensors", in the sense that two spinor indices act identically to one tensor index. Spinors are used to model particles with half-integer spin (fermions), such as electrons, quarks, and neutrinos. Unlike particles with integer spin (bosons), fermions obey the Pauli Exclusion Principle -- no two fermions of the same type can occupy the same quantum state at the same time. An elementary example of this can be seen in a freshman chemistry course, where electrons in the same atomic (or molecular) orbital must have opposing spin. I am currently completing background reading in spinor geometry and Dirac operators under Dr. Avramidi's guidance, preparing to begin active research in Spring 2027.

Interests
======
The motivation of my interests can be broadly summarized by one main question: how does the geometry of a manifold affect the physics that can occur on it? This question is multifaceted and overloaded -- there are many ways in which the geometry affects the physics. In relativity, the "force" of gravity is not considered a force at all, but rather is the curvature of spacetime (Lorentzian manifold), with trajectories of objects following geodesics (subject, of course, to other forces when applicable). On Lorentzian manifolds, there is an intrinsic causal structure induced by the metric, in which directions can be labelled as either timelike, lightlike, or spacelike. Killing vector fields (infinitesimal isometries) give conserved quantities along geodesics, a geometric form of Noether's theorem.

Spinor Geometry
------
Yay 1

Spectral Geometry
------
Yay 2

Mathematical Foundations of Quantum Mechanics
------
A well-known phenomenon in quantum theory is the collapse of the wavefunction, where the state vector, which may be a superposition of several eigenstates, is reduced to a single eigenstate due to the interaction of the quantum state with the external world; this interaction is called observation. When we make measurements on a quantum system (e.g. measuring the momentum), we inherently observe the system, causing it to collapse. What exactly drives this wavefunction collapse, though? The most widely accepted theory is the [Copenhagen Interpretation](https://en.wikipedia.org/wiki/Copenhagen_interpretation), originally proposed by Niels Bohr and Werner Heisenberg, treats collapse as a fundamental, unexplainable rule of nature. [Roger Penrose suggests](https://en.wikipedia.org/wiki/Penrose_interpretation) that collapse is driven by gravity and the curvature of spacetime. The work conducted by [Roberto Niardi under supervision of Dr. Avramidi](https://drive.google.com/file/d/1i-_wCkF4eYnKY6-jcgeH-MxOAeEI6Xv8/view) suggests that the Hilbert spaces that quantum states live on are themselves intrinsically curved by the mass and energy of the system. As a result, for quantum-scale systems where the mass is small, the curvature is negligible, and thus the Hilbert manifold is approximately a vector space, which gives rise to the principle of superposition. At macroscopic scales, however, non-negligible curvature introduces intrinsic nonlinearities into the dynamics, causing specific modes to diverge and naturally inducing wavefunction collapse.

Dynamics and Chaos Theory on Manifolds
-----
I am mostly interested in the center manifold of dynamical systems and Hopf-type bifurcations in continuous and discrete time. The center manifold is quite useful in reducing the dimension of a given dynamical system -- no matter the dimension of the manifold the dynamical system lies on, the asymptotic behavior can be studied in a space of dimension equal to the number of critical eigenvalues, which is two for a standard Hopf bifurcation. When multiple Hopf bifurcations are chained, or when the center manifold becomes large enough to interact with the global geometry, these systems can become chaotic. For example, when a Hopf bifurcation is born about an existing limit cycle, the resulting bifurcation type is Neimark-Sacker, and the attractor is topologically equivalent to $$\mathbb T^2$$, with trajectories that are either periodic or quasiperiodic. [Ruelle, Takens, and Newhouse](https://projecteuclid.org/journals/communications-in-mathematical-physics/volume-64/issue-1/Occurrence-of-strange-Axiom-A-attractors-near-quasiperiodic-flows-on/cmp/1103904620.full) proved that a 3-torus ($$\mathbb{T}^{3}$$) is structurally unstable and typically shatters before or immediately upon forming, resulting in the emergence of a strange attractor. In especially symmetric systems, the 3-torus is stable, but this is exceedingly rare.
