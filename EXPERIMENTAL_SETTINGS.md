# Reported experimental settings for CMMEA

The settings below are transcribed or consolidated from the revised manuscript (particularly Sections 3.2–3.4 and 4.1–4.4) and Supplementary Sections 4–10, including the clarifications in the second-round revision. They are a readable reference to the documented experimental protocol, not original machine-readable configuration files. Values not established by the manuscript are not guessed.

## 1. Benchmark and common experimental settings

| Benchmark suite | Problems | Number of problems | Decision-space dimension | Difficulty settings |
| --- | --- | ---: | ---: | --- |
| MW | MW1–MW14 | 14 | 15 | Benchmark-defined |
| LIRCMOP | LIRCMOP1–LIRCMOP14 | 14 | 30 | Benchmark-defined |
| DASCMOP | DASCMOP1–DASCMOP9 | 9 | 30 | `(eta, zeta, gamma) = (0.5, 0.5, 0.5)`; configuration 8 |

Total: 37 benchmark problems. The objective counts and decision-variable bounds are those of the individual benchmark definitions; the manuscript does not list their full per-problem values.

| Setting | Reported value |
| --- | --- |
| Benchmark reference platform | PlatEMO |
| Population size `N` | 100 |
| Maximum function evaluations `MaxFE` | 100,000 per run |
| Independent repetitions | 30 per algorithm per problem |
| Number of evaluated algorithms | 9 (CMMEA and 8 baselines) |
| Baselines | C-TAEA, CCMO, MOEA/D-2WA, ToP, MFOSPEA2, PPS, CMOES, MACA |
| Baseline settings | Recommended settings from the original studies or unified comparative configurations, as described in Section 4.1; individual numerical values not supplied |
| Constraint type | Inequality constraints only |
| Constraint violation | Sum of positive inequality-constraint violations |
| Feasibility rule | `CV = 0`; no additional tolerance or normalization |
| Performance metrics | HV (higher is better); IGD (lower is better) |

## 2. Default search and archive parameters

| Parameter | Symbol | Default | Meaning / notes |
| --- | --- | --- | --- |
| Convergence population size | `P1` | 50 | `N/2` |
| Exploration population size | `P2` | 50 | `N/2` |
| MT offspring count | `Q1` | 50 | Before remaining-budget truncation |
| BP offspring count | `Q2` | 50 | Before remaining-budget truncation |
| Reference-vector count | `H` | 100 | Reported as `H = N` |
| Local neighborhood size | `k` | 10 | Local PCA-based sampling |
| DES-PCA perturbation coefficient | `alpha` | 0.1 | Maximum perturbation magnitude before bound clipping; scale-dependent in the original decision space |
| DES-PCA random step factor | `epsilon` | Uniform(0, 1) | Independent of the CCR distance threshold notation |
| DES-PCA sign | — | +1 or -1 with equal probability | First principal component is undirected |
| DES-PCA objective normalization denominator floor | — | `1e-12` | Min–max normalization over the combined population |
| DES-PCA eligible normalized objective-vector norm | — | Greater than `1e-12` | Angular association eligibility |
| Boundary Penetration coefficient | `lambda` | 0.15 | Directional extrapolation |
| MT PCA explained-variance criterion | — | 95% | Adaptive local subspace dimension |
| Minimum valid PCA neighborhood size | — | 2 samples | Fewer samples trigger standard variation |
| Short-term archive capacity | `Ns` | `3N = 300` | Rolling archive |
| Long-term archive capacity | `Nl` | `10N = 1000` | Diversity-based truncation |
| Short-term update interval | `Ts` | 2 generations | Archive/model update schedule |
| Long-term update interval | `Tl` | 10 generations | Archive/model update schedule |
| Minimum feasible archive entries for VAE initialization/update | — | 10 | Minimum activation condition; not a validated sufficient training size |
| MT allocation when both VAEs are available | — | Equal (1:1) | 25 offspring per model under the reported default count |
| Fallback operators | — | SBX and polynomial mutation | Specific crossover/mutation settings not established in the manuscript |

`PG` is generated according to the zero-occupancy reference directions and is not assigned a fixed independent size in the manuscript. The combined offspring are truncated to the remaining evaluation budget before evaluation.

## 3. VAE architecture and training

Both VAEs use the same architecture, with separate parameters and archive inputs. The input/output dimension is `D` (15 or 30 in the benchmark study).

| Component | Reported configuration |
| --- | --- |
| Input | Normalized decision variables, dimension `D` |
| Encoder hidden layers | Fully connected, 64 then 32 neurons |
| Latent outputs | Separate 8-dimensional mean and log-variance vectors |
| Latent prior | Standard normal `N(0, I)` |
| Decoder hidden layers | Fully connected, 32 then 64 neurons |
| Decoder output | Dimension `D`, sigmoid activation |
| Hidden-layer activation | ReLU |
| Input normalization | Linear normalization to `[0, 1]` using prescribed variable bounds |
| Output transformation | Map decoded values back to original decision-variable ranges |
| Objective | Negative ELBO; MSE reconstruction term and KL regularization |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Mini-batch size | 32 |
| Training epochs per update | 50 |
| Training strategy | Continue from previously learned model parameters at scheduled updates |
| Short-term training archive | `As` |
| Long-term training archive | `Al` |

The paper does not report a systematic comparison of alternative minimum VAE initialization thresholds. The number 10 is the lower bound for model activation, not the fixed size of the training set throughout evolution. It enables early model-assisted search under limited feasibility; limited initial samples may affect representation quality, and sensitivity to alternative thresholds remains to be investigated.

## 4. Performance evaluation and statistics

| Item | Reported protocol |
| --- | --- |
| IGD reference set | PlatEMO benchmark-specific `GetOptimum(10000)`; actual reference-set sizes depend on the benchmark |
| HV objective normalization | Objectives normalized to `[0, 1]` with the given bounds |
| HV reference point | `(1.1, ..., 1.1)^T` |
| Reported statistics | Mean and standard deviation; pairwise comparison symbols |
| Problem-level comparison | Wilcoxon rank-sum tests with Holm adjustment at significance level 0.05; one correction family per benchmark problem and per metric |
| Overall comparison | Friedman analysis across 37 problems and nine algorithms, separately for HV and IGD |
| Friedman handling | Ties receive average ranks; all-infeasible cases receive worst rank, as reported in Section 4.1 |
| Friedman post-hoc comparison | Eight comparisons against CMMEA, separately for HV and IGD, using Holm adjustment at 0.05 (Supplementary Section 8 and Table S12) |
| Comparison symbols | `+`: compared algorithm significantly better; `-`: significantly worse; `=`: statistically comparable to CMMEA |
| Entirely infeasible cases | `NaN` denotes no feasible solution in any of 30 runs; reported for ToP on MW5 and DASCMOP4–DASCMOP8 |

The second-round revision clarifies that each problem-level Wilcoxon correction family contains eight comparisons against CMMEA, or seven when ToP fails to obtain feasible solutions in all 30 runs (MW5 and DASCMOP4–DASCMOP8). No partially infeasible cases occur in the reported main comparative experiments. Entirely infeasible algorithm–problem cases are reported as `NaN` and excluded from the Wilcoxon tests, the corresponding Holm correction families, and the `+/-/=` significance counts. For the Friedman analysis, such cases receive the worst rank for that problem; ties receive average ranks. The overall Friedman post-hoc comparisons remain a separate family of eight comparisons for each metric. A general rule for a hypothetical partially infeasible case is not specified because none occurred in the reported main comparisons.

Aggregate results are available in Supplementary Tables S1–S6. They are not raw run-level data.

## 5. Reported sensitivity analysis (Supplementary Table S9)

| Parameter | Default | Tested alternatives |
| --- | --- | --- |
| Short-/long-term archive capacities | `(3N, 10N)` | `(N, 5N)`, `(5N, 15N)` |
| Short-/long-term update intervals | `(2, 10)` | `(1, 5)`, `(4, 20)` |
| DES-PCA neighborhood size | 10 | 5, 15 |
| BP coefficient | 0.15 | 0.05, 0.30 |

The reported sensitivity study uses MW5, MW11, MW12, MW14, LIRCMOP1, LIRCMOP6, LIRCMOP9, LIRCMOP12, DASCMOP3, DASCMOP6, DASCMOP8, and DASCMOP9. The DES-PCA perturbation coefficient of 0.1 is a documented, scale-dependent default but is not varied in the reported Table S9. Its suitability may depend on the decision-variable ranges. Alternative VAE initialization thresholds are likewise not studied in this table.

## 6. Ablation settings

The search-operator and manifold-model ablations retain the population settings, evaluation budget, and 30 independent runs reported in Section 4.1.

| Variant | Reported modification |
| --- | --- |
| CMMEA-w/o-MT | Replace MT with standard SBX and polynomial mutation |
| CMMEA-w/o-BP | Replace BP with standard SBX and polynomial mutation |
| CMMEA-w/o-DES-PCA | Replace DES-PCA with standard SBX and polynomial mutation |
| CMMEA-Single-VAE | Retain only the long-term VAE |
| CMMEA-DualLong | Train both VAEs on the long-term archive |
| CMMEA-w/o-Feedback | Freeze the archives and VAE parameters after initialization |
| CMMEA-PCA | Replace both VAEs with linear PCA; retain DES-PCA |
| CMMEA-BP-ExtrapOnly | Retain BP directional extrapolation without subsequent VAE refinement |
| CMMEA-BP-VAEOnly | Retain VAE refinement without directional extrapolation |

The first three variants preserve candidate counts and the evaluation budget. See Supplementary Tables S7–S8 and S11 for the corresponding experimental groups and reported aggregate results.

## 7. Additional reported evaluation settings

### CPF coverage (Supplementary Section 7 and Table S11)

- Problems: LIRCMOP12 and DASCMOP6.
- Normalize reference CPF points with reference-set objective-wise minimum and maximum values.
- Sort normalized reference points by the first objective and divide them into `K = 20` non-overlapping regions with approximately equal numbers of points.
- Assign final feasible non-dominated solutions to the region of the nearest reference point in the reference-normalized objective space. A region is covered if at least one assigned solution is within the normalized Euclidean distance threshold `epsilon = 0.05` of its corresponding reference point.
- CCR is `100 * K_covered / K` (%), with mean and standard deviation reported over 30 runs.
- The fixed threshold `epsilon = 0.05` allows a small convergence tolerance in the normalized objective space while excluding solutions substantially distant from the reference CPF. The same reference set, region partition and threshold are used for all compared algorithms. This threshold is distinct from the DES-PCA random step factor; no threshold sensitivity experiment is reported.

### Runtime and target attainment (Section 4.4 and Supplementary Section 5)

- Timing environment: MATLAB R2021b, Intel i5-10210U CPU, 8 GB RAM, no parallelization.
- Problems: MW5, MW14, LIRCMOP6, LIRCMOP9, DASCMOP6, DASCMOP9.
- Baselines for timing: PPS, MOEA/D-2WA, CCMO, MACA.
- Target IGD: best final mean IGD among the four selected baselines within 100,000 evaluations for the corresponding problem.
- Attainment times: average over successful runs only; number of successes out of 30 reported separately.

### Temporal archive analysis (Supplementary Section 9 and Table S13)

- Problems: MW5, LIRCMOP12, DASCMOP6.
- Stages: early (0–33%), middle (33–67%), late (67–100%) of `MaxFE`.
- Archive diversity: average nearest-neighbor distance in bound-normalized decision space, divided by the square root of `D`.
- Turnover: fraction of newly introduced archive entries at each update.
- Overlap: Jaccard similarity at common update checkpoints (multiples of `Tl`).
- Archive entries retain duplicates with multiplicities.
- Statistics are from one median-IGD run out of 30 for each problem; they describe these representative trajectories, not all independent runs.

### Process-level analyses (Supplementary Section 10)

- MT feasibility analysis (Table S14): paired feasibility rate and mean constraint violation before and after PCA projection, excluding fallback-generated candidates and measured before environmental selection.
- BP displacement analysis (Table S15): three Euclidean distances among the original, extrapolated and reconstructed candidates, with means summarized over 30 independent runs per problem.
- Both analyses use LIRCMOP12 and DASCMOP6. The reported aggregate values, analysis scope and remaining reporting details are provided in [PROCESS_ANALYSIS.md](PROCESS_ANALYSIS.md).

## 8. Details requiring confirmation from original resources

The following details cannot be established from the supplied manuscript and supplementary material alone. They are deliberately left unspecified rather than assigned speculative defaults:

- Exact PlatEMO version/commit, original benchmark files, reference-vector generation conventions, random seeds, baseline implementation versions, and per-baseline operator settings.
- Exact SBX and polynomial mutation probabilities/distribution indices; precise candidate ordering and tie-breaking beyond the documented DES-PCA rule; some degenerate-PCA and unavailable-model cases.
- Exact VAE initialization, optimizer-state handling, loss reductions and batch handling; BP latent encoding convention and boundary handling; exact SPEA2 `k_d` setting.
- Detailed hypothetical treatment of partially infeasible cases (none occurred in the reported main comparisons); exact median-IGD run selection convention when two middle runs are available.
- MT diagnostic run count, aggregation and effective pair counts; implementation-specific diagnostic evaluation accounting and boundary handling; candidate-level BP direction statistics and run-level variability.
- Original executable implementation, original configuration files, and raw run-level experimental records.

This list identifies limitations of manuscript-derived documentation. It does not assert that these details were absent from the original implementation. No experiments were run to validate a new implementation or reproduce the reported results in preparing this document.
