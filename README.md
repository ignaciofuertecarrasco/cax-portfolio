<!-- header:start -->
<p align="center">
  <img src="assets/banner.png" alt="cax-portfolio" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16a34a" alt="license MIT"></a>
</p>

<p align="center">
  <sub>Part of <a href="https://ignaciofuertecarrasco.github.io/cax-portfolio/"><b>One turbine vane, the whole CAX chain</b></a>: eleven small open-source projects around one public turbine benchmark</sub><br>
  <sub><a href="https://github.com/ignaciofuertecarrasco/TurboAI">CFD</a> · <a href="https://github.com/ignaciofuertecarrasco/openfoam-viscous-work">viscous work</a> · <a href="https://github.com/ignaciofuertecarrasco/turboai-surrogates">surrogates</a> · <a href="https://github.com/ignaciofuertecarrasco/turboai-shape-ml">shape ML</a> · <a href="https://github.com/ignaciofuertecarrasco/turboai-damage">damage</a> · <a href="https://github.com/ignaciofuertecarrasco/turboai-agent">agent</a> · <a href="https://github.com/ignaciofuertecarrasco/vane-thermomech">CAD → FEA → CAM</a> · <a href="https://github.com/ignaciofuertecarrasco/cax-components">components</a> · <a href="https://github.com/ignaciofuertecarrasco/vane-incidence">incidence</a> · <a href="https://github.com/ignaciofuertecarrasco/turboai-neural-operator">neural operator</a> · <a href="https://github.com/ignaciofuertecarrasco/turboai-multifidelity">multi-fidelity</a></sub>
</p>
<!-- header:end -->

**Source of the overview page https://ignaciofuertecarrasco.github.io/cax-portfolio/ : eleven small open-source projects that take
one public turbine vane (the VKI LS-89) through the whole CAX chain.**

| path | |
|---|---|
| `index.html` | the overview page (static HTML, no build step) |
| `img/` | figures shown on the page, copied from the project repositories |
| `demo/` | live demo: the Gaussian-process surrogate of [turboai-surrogates](https://github.com/ignaciofuertecarrasco/turboai-surrogates) running in the browser |
| `stories/` | one interactive page per project (WebGL, self-contained), with the data of its repository |
| `assets/` | banner and social-preview images |

Published with GitHub Pages from the `main` branch.

<!-- footer:start -->
## The series

| # | Project | Contents |
|:-:|---|---|
| 1 | [TurboAI](https://github.com/ignaciofuertecarrasco/TurboAI) | OpenFOAM CFD of a transonic vane, checked against the wind tunnel, with a Python API |
| 2 | [openfoam-viscous-work](https://github.com/ignaciofuertecarrasco/openfoam-viscous-work) | Viscous heating in the rhoSimpleFoam energy equation, added as an fvOption |
| 3 | [turboai-surrogates](https://github.com/ignaciofuertecarrasco/turboai-surrogates) | Gaussian-process surrogates over the operating range, active learning, web demo |
| 4 | [turboai-shape-ml](https://github.com/ignaciofuertecarrasco/turboai-shape-ml) | Surrogates over the blade shape (Gaussian processes, MeshGraphNet), shape optimisation, inverse design |
| 5 | [turboai-damage](https://github.com/ignaciofuertecarrasco/turboai-damage) | Effect of a 0.4 mm bump or dent on the loss: CFD map and hybrid surrogate |
| 6 | [turboai-agent](https://github.com/ignaciofuertecarrasco/turboai-agent) | MCP server with the CFD and surrogate tools for an LLM agent |
| 7 | [vane-thermomech](https://github.com/ignaciofuertecarrasco/vane-thermomech) | CAD → mesh → thermal, static and modal FEA of the cooled vane, CAM, ML data set |
| 8 | [cax-components](https://github.com/ignaciofuertecarrasco/cax-components) | CFD, FEA and a differentiable surrogate as Tesseract components |
| 9 | [vane-incidence](https://github.com/ignaciofuertecarrasco/vane-incidence) | Loss, heat transfer and metal temperature at inlet angles from -20° to +20° |
| 10 | [turboai-neural-operator](https://github.com/ignaciofuertecarrasco/turboai-neural-operator) | Fourier neural operator that predicts the flow field around the vane |
| 11 | [turboai-multifidelity](https://github.com/ignaciofuertecarrasco/turboai-multifidelity) | Co-kriging with many coarse-mesh runs and a few fine-mesh runs, cost study |

Overview page: https://ignaciofuertecarrasco.github.io/cax-portfolio/

## License

MIT, see [LICENSE](LICENSE). The LS-89 geometry and measurements are from T. Arts et al., VKI TN-174 (1990).
<!-- footer:end -->
