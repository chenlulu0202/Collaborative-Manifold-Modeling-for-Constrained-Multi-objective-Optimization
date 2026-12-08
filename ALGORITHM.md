# Algorithmic description of CMMEA

This document is a manuscript-derived description, not executable source code. The first two pseudocode listings are adapted from Algorithms 1 and 2 of the revised manuscript. The remaining sections consolidate the corresponding mathematical and procedural descriptions in Sections 3.2–3.4 and Supplementary Section 6, including the clarifications in the second-round revision. They are not extracted from the original implementation.

## 1. Notation

| Symbol | Meaning |
| --- | --- |
| `N` | Total population size |
| `MaxFE`, `FEs` | Maximum and current function evaluations |
| `P1`, `P2` | Convergence-oriented and exploration-oriented populations |
| `Q1`, `Q2` | Manifold Tracking and Boundary Penetration offspring |
| `PG` | DES-PCA guided candidates |
| `W`, `H` | Reference-vector set and its size |
| `As`, `Al` | Short-term and long-term feasible-solution archives |
| `Ns`, `Nl` | Archive capacities |
| `Ts`, `Tl` | Archive/model update intervals |
| `VAEshort`, `VAElong` | Independently maintained short-term and long-term VAEs |
| `k` | Local neighborhood size |
| `alpha`, `epsilon` | DES-PCA perturbation coefficient and random step factor |
| `lambda` | Boundary Penetration coefficient |
| `CV(x)` | Total constraint violation |

Default values are listed in [EXPERIMENTAL_SETTINGS.md](EXPERIMENTAL_SETTINGS.md).

## 2. CMMEA framework (Algorithm 1)

**Input:** population size `N`, maximum function evaluations `MaxFE`, reference vectors `W`.

**Output:** convergence-oriented population `P1` (the stated optimization output is its feasible non-dominated solutions).

```text
1  Initialize and evaluate N solutions.
2  Initialize P1, P2, As and Al based on constraint violation.
3  FEs <- N
4  while FEs < MaxFE do
       # Phase I: distribution-driven search
5      PG <- DES_PCA(P1 union P2, W)

       # Phase II: model-driven search
6      Update VAEshort using As if its update conditions are satisfied.
7      Update VAElong using Al if its update conditions are satisfied.
8      Q1 <- ManifoldTracking(P1, VAEshort, VAElong)
9      Q2 <- BoundaryPenetration(P2, VAElong)

       # Phase III: evaluation and selection
10     O <- Concatenate(PG, Q1, Q2)
11     B <- MaxFE - FEs
12     if |O| > B then
13         Retain only the first B candidates in O.
14     end if
15     Evaluate the objectives and constraints of all candidates in O.
16     FEs <- FEs + |O|
17     PC <- P1 union P2 union O
18     (Sf, Sinf) <- Partition PC based on feasibility.
19     P1 <- EnvironmentalSelection(Sf, Sinf, W)
20     P2 <- EnvironmentalSelection(Sinf, Sf)
21     Update As and Al using selected feasible solutions in P1
       if their respective update conditions are satisfied.
22 end while
23 return P1
```

The populations each maintain `N/2` individuals. Under the reported default configuration, the intended sizes of `Q1` and `Q2` are both 50 before final budget truncation. If a required model or neighborhood is unavailable, the manuscript specifies standard simulated binary crossover (SBX) and polynomial mutation as fallback variation. The listing preserves the order of offspring concatenation and the remaining-budget truncation in Algorithm 1; it does not specify undocumented implementation conventions for candidate ordering or random seeds.

## 3. Directional expansion sampling (DES-PCA; Algorithm 2)

**Input:** combined population `P = P1 union P2`, reference vectors `W`.

**Output:** guided candidate set `PG`.

```text
1  Associate individuals in P with W by minimum angular distance.
2  Identify zero-occupancy reference directions and select their
   closest-angle seed solutions.
3  PG <- empty set
4  for each selected seed x_seed do
5      Construct its k-nearest-neighbor set in decision space.
6      Compute the first principal component v1 of the neighborhood.
7      Generate x_new <- x_seed +/- alpha * epsilon * v1.
8      Clip out-of-bound decision-variable components.
9      Add x_new to PG.
10 end for
11 return PG
```

### Reported operational details

- Min–max normalize objectives over the combined population `P`, bounding normalization denominators below by `1e-12`. Only normalized objective vectors with Euclidean norm greater than `1e-12` participate in the angular association and seed selection. If no vector qualifies, use standard variation.
- Assign each eligible individual to the reference vector with minimum angular distance (Eq. 1). Occupancy is the number of individuals assigned to each reference direction (Eq. 2).
- For every zero-occupancy direction, select its closest-angle seed (Eq. 3).
- Choose the nearest neighbors using unscaled decision-space distances; break distance ties by candidate order and retain duplicates. No correlation screening is applied before PCA.
- Use all available neighbors when fewer than `k` are available. If fewer than two samples are available, skip PCA and generate the candidate by standard variation.
- Use the first local principal component as an undirected axis; sample either sign with equal probability. The perturbation follows Eq. (4):

$$
\mathbf{x}'=\mathbf{x}_{\mathrm{seed}}\pm\alpha\varepsilon\mathbf{v}_1,
\qquad \varepsilon\sim\mathcal{U}(0,1).
$$

- The perturbation acts in the original decision space. The fixed coefficient `alpha = 0.1` is therefore scale-dependent and may require adjustment for different decision-variable ranges. Its sensitivity has not been systematically investigated. This mechanism explores around the selected seed; the decision-space PCA direction is not explicitly aligned with the objective-space reference vector.

## 4. Dual-time-scale archive and VAE modeling

### Short-term archive `As`

At each scheduled short-term archive update:

1. Obtain first-front feasible solutions from `P1`.
2. Associate them with reference vectors and insert the closest representative from each occupied direction into `As`.
3. If the capacity `Ns` is exceeded, remove the oldest entries until the capacity is restored.

This rolling archive is designed to retain recently acquired feasible structures.

### Long-term archive `Al`

At each scheduled long-term archive update:

1. Merge feasible non-dominated solutions from `P1` into `Al`.
2. Discard dominated solutions.
3. If the capacity `Nl` is exceeded, iteratively remove the solution with the smallest nearest-neighbor distance in normalized decision space until the capacity is restored.

This archive is designed to preserve accumulated feasible structures and diversity.

### Independent VAE models

- Train `VAEshort` on `As` and `VAElong` on `Al`, with identical architecture but independently maintained parameters.
- Initialize or update a VAE only when the corresponding archive contains at least 10 feasible samples and the applicable update conditions are satisfied.
- Normalize each decision variable to `[0, 1]` with its prescribed bounds before training. Map decoded variables back to the original decision-variable ranges.
- Minimize the negative evidence lower bound (Eq. 5), with the reconstruction term implemented as mean squared error (MSE) on normalized inputs and a KL regularization term toward the standard normal prior.
- Continue training from previously learned network parameters at subsequent scheduled updates rather than reinitializing the model.

$$
\mathcal{L}(\theta,\phi;\mathbf{x})=-\mathbb{E}_{q_\phi(\mathbf{z}\mid\mathbf{x})}[\log p_\theta(\mathbf{x}\mid\mathbf{z})]+D_{\mathrm{KL}}(q_\phi(\mathbf{z}\mid\mathbf{x})\|p(\mathbf{z})),\quad p(\mathbf{z})=\mathcal{N}(\mathbf{0},\mathbf{I}).
$$

The initialization threshold is intended to enable early model-assisted search under limited feasibility, rather than to ensure sufficient training data. The archives are updated during evolution and the VAEs continue training at scheduled updates. Limited initial samples may affect representation quality; alternative initialization thresholds have not been systematically investigated. The network architecture and training parameters appear in the settings document.

## 5. Manifold Tracking (MT)

This procedure follows Section 3.3.2, Eqs. (6)–(7).

1. Generate decoded candidates using the available VAE model information. When both models are available, generate `Q1` offspring equally from the short- and long-term models. Figure 3 illustrates sampling from a standard normal latent prior followed by decoding.
2. For a decoded candidate, find its `k` nearest feasible neighbors in `P1`.
3. Compute the neighborhood centroid and the local PCA subspace. Retain the smallest number `r` of positive-eigenvalue principal components accounting for at least 95% of the cumulative variance.
4. Project the decoded candidate orthogonally onto that local affine subspace to obtain the MT offspring.

$$
\mathbf{x}_{\mathrm{MT}}=\boldsymbol{\mu}+\mathbf{U}_r\mathbf{U}_r^{\mathsf{T}}(\tilde{\mathbf{x}}-\boldsymbol{\mu}).
$$

When fewer than `k` valid samples are available, use all available samples. When fewer than two remain, generate the corresponding offspring using standard variation. The correction aims to reduce reconstruction drift from narrow feasible channels while retaining VAE-generated diversity. It is intended to improve alignment with local feasible geometry, not to guarantee feasibility under nonlinear constraints. The paired feasibility analysis reported in Supplementary Section 10.1 is summarized in [PROCESS_ANALYSIS.md](PROCESS_ANALYSIS.md). Details of model availability handling and degenerate PCA cases not specified in the manuscript are not inferred here.

## 6. Boundary Penetration (BP)

This procedure follows Section 3.3.2, Eqs. (8)–(10).

For each parent `x` in `P2`:

1. Construct its local decision-space neighborhood and estimate its centroid and first principal component `u1` by PCA.
2. Orient `u1` away from the centroid using `s = +1` if the inner product `(x - neighborhood_centroid)^T u1` is nonnegative, and `s = -1` otherwise.
3. Form an extrapolated candidate with the penetration coefficient `lambda`.
4. Encode and decode the extrapolated candidate using the long-term VAE. Add the refined candidate to `Q2`.

$$
\tilde{\mathbf{x}}=\mathbf{x}+\lambda s\mathbf{u}_1,\qquad
\tilde{\mathbf{z}}=E_{\mathrm{long}}(\tilde{\mathbf{x}}),\qquad
\hat{\mathbf{x}}=D_{\mathrm{long}}(\tilde{\mathbf{z}}).
$$

The extrapolation is intended to explore outside the local sample cloud. For a unit PCA axis, the nominal extrapolation distance before boundary handling is `lambda = 0.15`. Reconstruction may preserve, attenuate, or redirect the movement; reaching a different feasible component is not guaranteed. Supplementary Section 10.2 examines the three pairwise decision-space distances, as summarized in [PROCESS_ANALYSIS.md](PROCESS_ANALYSIS.md). Mean distances alone do not establish average directional alignment. The neighborhood fallback rule described for collaborative sampling applies here as well. The precise neighborhood candidate pool, handling of out-of-bound extrapolations, and latent encoding convention are not explicitly specified in the supplied manuscript and therefore are not assigned additional settings in this document.

## 7. Constraint handling and environmental selection

For the inequality-constrained benchmarks, the reported total constraint violation is

$$
CV(\mathbf{x})=\sum_{j=1}^{m_c}\max(0,g_j(\mathbf{x})),\qquad g_j(\mathbf{x})\leq0.
$$

Feasible solutions have `CV = 0`; no additional normalization or feasibility tolerance is applied. Equality constraints are not involved in the reported benchmark study.

Partition the combined candidate pool into feasible (`Sf`) and infeasible (`Sinf`) solutions.

**Convergence-oriented selection (`P1`):** associate feasible solutions with reference vectors and prefer non-dominated solutions with smaller perpendicular distances. If necessary, fill the remaining positions with infeasible candidates having the smallest constraint violations. Maintain `N/2` individuals.

**Exploration-oriented selection (`P2`):** perform non-dominated sorting of infeasible candidates using CV and SPEA2 fitness as minimization criteria. Admit successive fronts; if the next front exceeds the remaining capacity, truncate by crowding distance in the normalized two-criterion space. If insufficient infeasible candidates exist, fill remaining positions with feasible solutions using the reference-vector-based selection rule. Maintain `N/2` individuals.

The reported selection criteria are Eqs. (11)–(12):

$$
d_\perp(\mathbf{x},\mathbf{w}_j)=\left\|\mathbf{F}(\mathbf{x})-\frac{\mathbf{F}(\mathbf{x})^{\mathsf{T}}\mathbf{w}_j}{\|\mathbf{w}_j\|^2}\mathbf{w}_j\right\|_2,
$$

$$
F_{\mathrm{SPEA2}}(\mathbf{x})=\sum_{\mathbf{y}\prec\mathbf{x}}S(\mathbf{y})+\frac{1}{\sigma_{k_d}(\mathbf{x})+2}.
$$

Here, `S(y)` is dominance strength and `sigma_kd(x)` is the `k_d`-th nearest-neighbor distance in objective space. The precise numerical choice of `k_d` is not specified in the provided paper.

At scheduled archive updates, the feasible elites retained in `P1` refresh both temporal archives as applicable. This completes the search–model–search feedback loop.

## 8. Implementation boundary

This document is intended to aid reimplementation. It is not an executable implementation, and it has not been validated against the original code or raw experimental files. See the final section of [EXPERIMENTAL_SETTINGS.md](EXPERIMENTAL_SETTINGS.md) for details requiring verification against original research resources.
