# Process-level analysis of collaborative manifold sampling

This document consolidates the additional aggregate analyses in Supplementary Section 10 of the second-round revision. It reproduces the author-reported summaries of Tables S14 and S15. It does not contain candidate-level records, raw run-level data, executable code, or independently reproduced results.

Both analyses concern LIRCMOP12 and DASCMOP6. Their reported benchmark settings are listed in [EXPERIMENTAL_SETTINGS.md](EXPERIMENTAL_SETTINGS.md). The original algorithmic framework is described in [ALGORITHM.md](ALGORITHM.md).

## 1. Candidate feasibility analysis of Manifold Tracking (Supplementary Section 10.1)

### Analysis protocol

For each VAE-generated candidate that undergoes Manifold Tracking (MT), evaluate feasibility and constraint violation before and after PCA projection. Include only corresponding candidates for which the projection is actually performed; exclude candidates produced by fallback variation operators. Both measurements precede environmental selection, allowing the projection to be examined separately from subsequent selection effects.

For a candidate $x$, the total constraint violation is

$$
CV(x)=\sum_{j=1}^{m_c}\max(0,g_j(x)).
$$

A candidate is feasible if `CV = 0`. For the same set of $n$ paired candidates at each stage, the feasibility rate (FR) and mean constraint violation are defined as

$$
FR=\frac{100}{n}\sum_{i=1}^{n}\mathbf{1}[CV(x_i)=0],\qquad
\mathrm{Mean\ CV}=\frac{1}{n}\sum_{i=1}^{n}CV(x_i).
$$

Mean CV includes feasible candidates with zero constraint violation. FR is expressed as a percentage.

### Reported aggregate results (Table S14)

| Problem | FR before (%) | FR after (%) | Mean CV before | Mean CV after |
| --- | ---: | ---: | ---: | ---: |
| LIRCMOP12 | 58.42 | 62.27 | 0.498 | 0.318 |
| DASCMOP6 | 5.17 | 9.21 | 18.213 | 15.386 |

The reported FR increases by 3.85 and 4.04 percentage points on LIRCMOP12 and DASCMOP6, respectively. Mean CV decreases by approximately 36.14% and 15.52%, respectively, based on the displayed summary values. These changes suggest that the local subspace estimated from feasible neighbors provides useful geometric guidance for VAE-generated candidates and complement the performance-based ablation in Table S7. They do not establish statistical significance or guarantee that every projected candidate is feasible.

### Reporting scope

The supplied Section 10.1 summary does not specify the MT-specific number of independent diagnostic runs, the cross-run aggregation rule, the number of valid pairs, or run-level variability. The diagnostic evaluation accounting and exact boundary-handling sequence are also not established by that summary. These details are not inferred from the common 30-run main comparison protocol or the separate BP analysis. The reported values concern MT candidates before environmental selection rather than final population feasibility.

## 2. Decision-space displacement analysis of Boundary Penetration (Supplementary Section 10.2)

### Analysis protocol

For each candidate undergoing the complete Boundary Penetration (BP) procedure, denote the original candidate by $x$, its extrapolated counterpart by $\tilde{x}$, and the VAE-reconstructed candidate by $\hat{x}$. Calculate three Euclidean distances:

$$
d_1=\|\tilde{x}-x\|_2,\qquad
d_2=\|\hat{x}-\tilde{x}\|_2,\qquad
d_3=\|\hat{x}-x\|_2.
$$

These distances characterize initial extrapolation, reconstruction adjustment and final net displacement, respectively. Under Eq. (8), a unit PCA direction and the coefficient `lambda = 0.15` imply a nominal extrapolation distance of 0.15 before boundary handling.

The revision describes the measured distances as being calculated in the original decision space after applicable boundary handling, averaged within each run, and summarized over 30 independent runs per problem. The exact boundary-handling operations are not specified in the available documentation.

### Reported mean distances (Table S15)

| Problem | Original–Extrapolated (d1) | Extrapolated–Reconstructed (d2) | Original–Reconstructed (d3) |
| --- | ---: | ---: | ---: |
| LIRCMOP12 | 0.15 | 0.11 | 0.14 |
| DASCMOP6 | 0.15 | 0.13 | 0.13 |

The mean net displacement is moderately smaller than the initial extrapolation distance on both problems, while reconstruction introduces non-negligible adjustments. The results indicate a nonzero mean net displacement after refinement. Together with the constraint-violation observations in Fig. 7(a) and the CPF coverage results in Table S11, these observations support the complementary roles of directional extrapolation and generative refinement.

The three mean distances characterize displacement magnitude; they do not establish average directional alignment. Candidate-level angles or cosine similarities would be needed to quantify direction changes. No such values are inferred from the aggregate distances, and no run-level standard deviations are available in the supplied summary.

## 3. Relationship to other reported analyses

- Table S7: overall search-operator ablation, including removal of MT and BP.
- Fig. 7(a): BP constraint-violation observations for LIRCMOP12.
- Table S11: final constrained Pareto front coverage; the reported normalized distance threshold is `epsilon = 0.05` (see [EXPERIMENTAL_SETTINGS.md](EXPERIMENTAL_SETTINGS.md)).

These analyses address different aspects of search behavior. Aggregate results do not replace the original executable implementation or raw experimental records.
