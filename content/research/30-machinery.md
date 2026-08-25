---
title: The Machinery
order: 30
figure: images/animation.gif
alt: The Prospector model being fitted to a galaxy's observed photometry
caption: "*Prospector* fitting a galaxy's spectral energy distribution to broadband photometry"
paper: https://doi.org/10.3847/1538-4357/aa5ffe
figure_wanted: Lishan Shi's movie comparing neural posterior estimation against nested sampling
---

None of the above is possible without the tools, and building them is a large part of what
the group does. [*Prospector*](https://github.com/bd-j/prospector), developed with Charlie
Conroy and Ben Johnson, fits stars, gas, dust and black holes to galaxy photometry and
spectra within a single Bayesian framework.

The bottleneck was never the physics but the cost: a careful fit could take days. So we
have been replacing the expensive parts with learned approximations.
[SBI++](https://doi.org/10.3847/2041-8213/ace361) brought simulation-based inference to
astronomical data with its awkward realities — missing bands, wildly varying uncertainties.
**Yijia Li** built [`cue`](https://github.com/yi-jia-li/cue), a
[neural emulator for nebular emission](https://doi.org/10.3847/1538-4357/adcab4) that frees
line modelling from a handful of pre-computed grids. **Elijah Mathews** works on
high-dimensional emulators for resolved and unresolved stellar populations, and
**Lishan Shi** is applying ultra-fast neural posterior estimators to survey-scale data.

The practical result is a change of kind, not degree: inference that once ran overnight per
galaxy now runs in a fraction of a second, which is what makes the next section possible.
