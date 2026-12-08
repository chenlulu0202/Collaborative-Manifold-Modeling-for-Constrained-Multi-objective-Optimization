# CMMEA: Review-stage methodological documentation

**Paper:** Collaborative Dual-Time-Scale Manifold Modeling for Constrained Multi-Objective Optimization

**Scope and provenance.** These files consolidate the algorithmic descriptions, experimental settings and aggregate results reported in the revised manuscript, supplementary material and second-round revision summary. They are intended to facilitate inspection of the method and independent reimplementation during peer review. They are descriptive documentation, not the original executable implementation, original configuration files or raw experimental records. No experiments were independently reproduced in preparing this documentation.

## Contents

| File | Description |
| --- | --- |
| [ALGORITHM.md](ALGORITHM.md) | Framework and DES-PCA pseudocode adapted from Algorithms 1–2; archive, VAE, MT, BP and environmental selection descriptions, including the parameter and mechanism clarifications. |
| [EXPERIMENTAL_SETTINGS.md](EXPERIMENTAL_SETTINGS.md) | Default parameters, benchmark settings, VAE training, evaluation protocol, problem-level Holm correction, CPF coverage threshold, sensitivity settings and remaining implementation details. |
| [PROCESS_ANALYSIS.md](PROCESS_ANALYSIS.md) | Additional paired feasibility and decision-space displacement analyses, with the author-reported aggregate results in Supplementary Tables S14 and S15. |

## Availability of research materials

- Benchmark suites: publicly available through PlatEMO; the study's benchmark settings are listed in the experimental settings document.
- Algorithmic descriptions, pseudocode and documented experimental configurations: provided in this folder.
- Aggregate experimental results: reported in the supplementary material; the new process-level summaries are reproduced here.
- Original executable source code, original configuration files and raw run-level results: not included in this documentation package. The authors plan to make the remaining research resources publicly available through this repository in stages after publication as their preparation is completed.

This documentation does not establish exact reproducibility of the original experiments. Details that cannot be verified from the supplied research materials are identified explicitly rather than presented as original settings.
