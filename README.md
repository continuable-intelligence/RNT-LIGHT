# RNT-LIGHT

[![Lean 4 CI](https://github.com/alvovich/RNT-LIGHT/actions/workflows/lean.yml/badge.svg)](https://github.com/alvovich/RNT-LIGHT/actions/workflows/lean.yml)
[![Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

**Research program and project direction:** Andrei Sorokin.

> **Prove the symmetry. Remove the redundant computation.**
>
> For a precisely defined response problem with 17 exchangeable sites, the
> literal hyper-dual tensor contains **17,179,869,184 response words**.
> RNT-LIGHT proves that the complete permutation-invariant output is determined
> by **171 radial coefficient values**, from which **all 1,140
> occupation-coordinate output coefficients** are reconstructed.
>
> That is an exact coordinate ratio above **100,000,000:1**.

RNT-LIGHT is a machine-checked finite response calculus for structured
parameterized systems. It combines nilpotent response algebra, tensor
composition, symmetry, and operator-specific reduction to answer a question
that comes before hardware optimization:

> Which response coordinates are mathematically distinct for the observable we
> actually need?

Hardware can execute a prescribed calculation faster. RNT changes the
calculation it receives. For the certified star observable, exact quotient and
closure theorems replace exponentially many tensor words by a polynomial-size
recurrence before numerical execution begins.

The executable consequence is visible in the recorded Apple M5 Max experiment.
At `n = 11`, the repository's 78-value rank-aware recurrence materialized the
same 364-coefficient output as its 4,194,304-word dense recurrence. Across
paired runs, the measured ratio between those two named implementations was
**245,844.61×**; the one-sided 95% lower bound was **245,391.44×**.

After the one-time setup under [Reproduction](#reproduction), the complete
repository gate is one command:

```bash
.venv/bin/python scripts/reproduce.py
```

## The computational result

For the certified center-compliance observable, Lean proves the all-degree
dimension law

$$
\boxed{
4^n
\;\longrightarrow\;
\binom{n+3}{3}
\;\longrightarrow\;
\binom{n+2}{2}
}.
$$

The three quantities have different meanings:

- $4^n$ is the direct tensor carrier;
- $\binom{n+3}{3}$ is the complete permutation-invariant coefficient output;
- $\binom{n+2}{2}$ is the sufficient radial coefficient family from which that
  output is reconstructed.

| Sites $n$ | Direct tensor words | One binary64 value per word | Invariant output coefficients | Sufficient radial values | Direct/radial ratio |
|---:|---:|---:|---:|---:|---:|
| 11 | 4,194,304 | 32 MiB | 364 | 78 | >53,773× |
| 14 | 268,435,456 | 2 GiB | 680 | 120 | >2,236,962× |
| 17 | 17,179,869,184 | 128 GiB | 1,140 | 171 | >100,467,071× |
| 20 | 1,099,511,627,776 | 8 TiB | 1,771 | 231 | >4,759,790,596× |
| 32 | 18,446,744,073,709,551,616 | 128 EiB | 6,545 | 561 | >32,881,896,744,580,305× |

These are exact integer consequences of the proved dimension formulas, not a
fit to timing data. Lean also proves that the direct-to-occupation,
direct-to-radial, and occupation-to-radial coordinate ratios have no finite
ceiling as $n$ grows.

At `n = 32`, merely assigning one binary64 number to every direct coordinate
would require 128 EiB. The mathematically exact radial representation of this
center-compliance coefficient function has 561 sufficient values and
reconstructs all 6,545 invariant coefficients. Beyond a certain scale, RNT is
therefore not making exhaustive enumeration a little faster; it is proving that
the exhaustive representation is unnecessary for the named observable.

## How the reduction works

RNT treats proved symmetry as a computational reduction rule.

Each response site carries four local coordinates,

$$
B_4=\operatorname{span}
\{1,\varepsilon_1,\varepsilon_2,
\varepsilon_1\varepsilon_2\}.
$$

Tensor composition preserves every local response pattern and produces $4^n$
words. The symmetric group $S_n$ permutes sites. Once the operator is proved
equivariant, the load and observable invariant, and the equilibrium unique,
words in the same orbit carry the same coefficient, so they can be indexed by
four occupation counts. Their number is $\binom{n+3}{3}$.

The star observable has a stronger operator-specific closure theorem: its
coefficient recurrence depends only on two statistics, `active` and `mixed`.
That gives $\binom{n+2}{2}$ sufficient radial values. Lean proves the commuting
path from the physical equilibrium to dense coefficients, from dense
coefficients to occupations, and from occupations to the radial recurrence.
No sampling, fitting, truncation, or learned approximation appears in this
reduction.

## Certified physical observable

The reference system is an exchangeable star diffusion/spring network with
center node `0`, leaves `1..n`, and base operator

$$
H_0(n)=I+L_{\mathrm{star}_n}.
$$

Each $B_i=(e_0-e_i)(e_0-e_i)^\top$ perturbs the edge joining the center to leaf
$i$, while $C_i=e_ie_i^\top$ perturbs the leaf-ground term. The lifted operator
and observable are

$$
\widehat H_n
=
H_0(n)+
\sum_{i=1}^{n}
\left(
\varepsilon_{1,i}B_i+\varepsilon_{2,i}C_i
\right),
$$

$$
\widehat J_n=e_0^\top\widehat H_n^{-1}e_0.
$$

Lean proves:

- positive definiteness and invertibility of $H_0(n)$;
- an exact closed base solve;
- permutation equivariance of the lifted response problem;
- existence and uniqueness of its equilibrium;
- coefficientwise equality of the dense and occupation evaluations;
- closure of center compliance on `(active,mixed)`;
- exact reconstruction of every invariant output coefficient from the radial
  values;
- the dimension formulas above for every finite $n$.

The result is therefore more than a combinatorial count. The physical
equilibrium, the literal response tensor, and the reduced evaluator are joined
by exact equality theorems in Lean.

## Executable evidence

Four separately implemented C++17 paths materialize the same canonically
ordered coefficient array. At `n = 11` the recorded medians were:

| Path | Internal values | Materialized outputs | Median per evaluation |
|---|---:|---:|---:|
| Dense word recurrence | 4,194,304 | 364 | 127.299 ms |
| Occupation recurrence | 364 | 364 | 2.227 µs |
| Radial recurrence | 78 | 364 | 518.498 ns |
| Direct finite challenger | 78 | 364 | 578.483 ns |

The versioned artifact contains 960 raw timing samples over `n = 4..11`: four
algorithms, eight sizes, and 30 interleaved cycles per size. At `n = 11`, the
paired dense/radial ratio had point estimate `245844.60684856673` and a
one-sided 95% lower bound of `245391.44114210916`.

Every path produced the same 364-coefficient binary64 output within the declared
contract. Across the sweep, the worst recurrence residual was
`1.3877787807814457e-17`, the worst pairwise relative disagreement was
`1.7335266215106045e-13`, and the worst relative error against the exact Python
`Fraction` oracle was `1.6659592014273654e-13`.

<details>
<summary>Comparator boundary recorded by the benchmark</summary>

The protocol separately tested whether the generic occupation evaluator was
10,000-fold faster than the fastest other symmetry-aware same-output path. It
was not: the radial evaluator was about 4.3 times faster than occupation. The
large recorded ratio in this README is therefore the literal dense recurrence
divided by the radial recurrence, not a claim against every specialized solver.

</details>

<details>
<summary>Artifact-bound n=11 benchmark certificate</summary>

At eleven exchangeable response sites, RNT-LIGHT connects a 4,194,304-coordinate
tensor carrier to 364 permutation-invariant coordinates and then proves that one
named physical observable factors through 78 radial states.

At $n=11$:

| Exact carrier or sufficient state family | Count |
|---|---:|
| Dense tensor words | 4,194,304 |
| Permutation occupations | 364 |
| Radial center-compliance states | 78 |

The dense-to-occupation, dense-to-radial, and occupation-to-radial coordinate
ratios are all proved unbounded as $n$ grows. The statement is about exact
coordinates for this observable. It is not a 78-dimensional reduction of the full
lifted operator or equilibrium, does not assert that 78 is minimal, and is not an
all-$n$ runtime or memory law.

The versioned star artifact evaluates `n = 4..11`. Every path materializes the
same canonically ordered $\binom{n+3}{3}$-coefficient array:

| C++17 path | Internal states at `n = 11` | Materialized outputs |
|---|---:|---:|
| Dense word recurrence | 4,194,304 | 364 |
| Generic occupation recurrence | 364 | 364 |
| Operator-specific rank-aware recurrence | 78 | 364 |
| Direct finite closed-form challenger | 78 | 364 |

Exact Python `Fraction` oracles cover `n = 0..5` and agree with the Lean
three-leaf table. Across the binary64 sweep, the worst recurrence residual was
`1.3877787807814457e-17`, the worst pairwise relative disagreement was
`1.7335266215106045e-13`, and the worst relative error against the exact oracle
was `1.6659592014273654e-13`.

On the recorded Apple M5 Max run at `n = 11`, 30 interleaved cycles produced:

| Path | Median nanoseconds per evaluation |
|---|---:|
| Dense | 127,299,458.25 |
| Occupation | 2,227.0718 |
| Rank-aware | 518.4983 |
| Closed challenger | 578.4827 |

The paired dense/occupation ratio had point estimate `57160.69943639192` and a
one-sided 95 percent lower bound of `57098.878150055716`. The paired dense/rank
ratio had point estimate `245844.60684856673` and lower bound
`245391.44114210916`. These are host-specific comparisons with the dense word
recurrence, not a comparison with an external state-of-the-art solver and not an
all-$n$ theorem.

The versioned protocol predeclared a 10,000-fold acceptance threshold for the
generic occupation candidate against the fastest other symmetry-aware same-output
path. The candidate failed that threshold: the rank-aware path was about 4.3 times
faster than occupation. The artifact preserves that negative result rather than
turning the large dense ratios into a universal claim. Timing is observational
and is not a CI threshold.

</details>

A second demonstrator evaluates a fixed 64-site diffusion chain by two
independently organized routes. The seven-coordinate Thomas solve and the
base-factorization/tangent calculation agree at the scale of
$1.1644785943702618\times10^{-16}$. Finite differences, iterative relaxation,
energy checks, exact small cases, and deliberately incorrect inverse formulas
provide independent falsification routes.

<details>
<summary>64-site protocol and numerical certificate</summary>

The executable case fixes a 64-site mass-shifted Dirichlet chain
$A_0=\operatorname{tridiag}(-1,3,-1)$, the load
$b_i=1+(i+1)/65$, and three adjacent edge perturbations at zero-based edges
31, 32, and 33. It computes the seven response coefficients by two separately
organized paths:

1. one Thomas solve directly over the seven-coordinate algebra;
2. one ordinary factorization of $A_0$, followed by seven tangent right-hand
   side solves.

In the provenance-bound binary64 observation, the paths agreed to
$1.1644785943702618\times10^{-16}$ in the report's scaled infinity metric.
The worst normalized coefficient residual was
$6.3143934526074864\times10^{-15}$, and the smallest of the six response norms
was $3.1792480383214047\times10^{-4}$. Across all six response channels, at
least 5 consecutive finite-difference refinement ratios lay in $[3,5]$, and
the worst channel's best relative error was
$9.307217654202424\times10^{-7}$.

A Richardson run with $\omega=1/4$ reached a normalized residual of
$7.659282338435083\times10^{-12}$ in 86 steps and agreed with the direct
response to $1.589792756178056\times10^{-11}$. The physical base-coordinate
energy's maximum positive step was $0.8761455619598493$ machine epsilons,
below the declared ceiling of 100. This iterative calculation is an independent
check of the fixed example; it is not the machine-checked affine response flow.

Negative controls reject the missing quadratic inverse term and one omitted required mixed ordering.
Exact Lean canaries additionally prove $s^2\ne0$, $s^3=0$, $(1+s)^{-1}=1-s+s^2$, $\theta\ne0$, $\theta^2=0$, and vanishing of the one-factor cascade for every degree at least three.

This demonstrator establishes correctness, nonvacuity, reproducibility, and
auditability for one fixed stable system. It is not a runtime comparison or a
general application result.

</details>

The complete protocol, compiler flags, operation counters, raw samples,
residuals, hashes, and negative controls are recorded in the
[Technical Validation Note](docs/TECHNICAL_VALIDATION.md), the
[star benchmark artifact](artifacts/star-response-benchmark-v1.json), and the
[response artifact](artifacts/response-jet-observation-v1.json).

## Exact finite response calculus

The wider calculus uses the seven-dimensional algebra

$$
A_7=
\mathbb C[\varepsilon_1,\varepsilon_2,\theta]/
(\varepsilon_1^2,\varepsilon_2^2,\theta^2,
 \varepsilon_1\varepsilon_2\theta).
$$

Its augmentation ideal $m$ satisfies $m^2\ne0$ and $m^3=0$. If $G$ is a
two-sided inverse of $H_0$, and every entry of the matrix $N$ lies in $m$,
Lean proves the exact, noncommutative matrix identity

$$
\boxed{(H_0+N)^{-1}=G-GNG+GNGNG}.
$$

The quadratic term is exact and essential. The algebra records a value, three
first responses, and three pairwise mixed responses in one finite carrier. It
has no dedicated diagonal-output coordinate and makes no diagonal-Hessian or
higher-response guarantee.

Response filtration and RNT weighting are independent. Thus $\theta$ has
response order 1 and independently RNT weight 2. Assigning it an operator
interpretation requires an additional, explicit bridge. The full basis,
multiplication table, augmentation, weight complex, tensor powers, native
finite-module carrier, exact rational oracle, and affine response flow are documented in the
[Technical Validation Note](docs/TECHNICAL_VALIDATION.md).

<details>
<summary>Additional formal structures and their exact scope</summary>

The zero-differential weight complex has ordinary dimensions $(1,2,2,2)$. Its
ordinary degree-three object remains two-dimensional. Only the explicitly
selected quotient

$$
\mathrm{ChosenH3}=H^3/
\langle[\varepsilon_1\theta]-[\varepsilon_2\theta]\rangle
$$

is one-dimensional.

`ResponseTensorPower n` is Mathlib's genuine tensor power over $\mathbb C$, and
Lean proves its dimension is $7^n$. It is a compositional carrier, not a
compressed representation or an efficiency theorem.

Its seven-channel center is the exact four-site rational oracle. The categorical
carrier is explicitly constant; the response state flow is the nontrivial object.
The affine half-step fixes the oracle, is nonidentity away from it, divides
squared coefficient-state distance by four, and converges.

</details>

## Where the mechanism can matter

Many engineering and scientific workflows repeatedly solve systems with
components that may be exchangeable for a chosen operator, load, and observable.
When that property is proved, the cost can be governed not only by the base
solve, but by the number of perturbation combinations whose responses must be
represented.

RNT supplies a precise route to a smaller calculation:

1. encode first and mixed responses in a finite nilpotent algebra;
2. compose local response cells by tensor product;
3. prove which tensor words are equivalent under the physical symmetry;
4. prove that the chosen observable closes on a smaller coordinate family;
5. execute the certified recurrence on conventional hardware.

The immediate research frontiers are operator families assembled from repeated
or exchangeable components. Each requires its own formal bridge:

| Application frontier | Candidate repeated structure | Candidate observable | Bridge required for promotion |
|---|---|---|---|
| Communications and sensing | antenna elements, channels, sensor branches | aggregate and mixed response to paired component perturbations | prove equivariance of the array or channel operator and invariance of the aggregate observable |
| Power, thermal, and data-center infrastructure | replicated feeds, cooling branches, hub-and-spoke networks | service, compliance, and reliability response | prove branch exchangeability and closure of the chosen service or compliance observable |
| Electronic and mechanical design | circuit motifs, cells, modular load paths | mixed tolerance and load sensitivity | prove that the motif action preserves the device equations and tolerance observable |
| Digital twins and robust control | repeated parameterized subsystems | first and pairwise response tables for a quantity of interest | prove a subsystem permutation action and a quotient-compatible update and observation map |

After such a bridge is proved, an explicit reduced evaluator can be implemented
on conventional numerical backends, using the sufficient response coordinates
instead of the full combinatorial carrier.

The same architecture suggests longer-range programs for graph operators,
optimization, array processing, molecular response models, and discretized PDE
systems used in forecasting. In each case the decisive step is mathematical:
prove that the actual operator and observable respect the proposed quotient.
The reduction itself is backend-independent. This release implements and
measures a C++17 CPU realization; GPU and other accelerator realizations remain
future engineering work.

## Claim ledger

Every public claim has one evidence class.

<!-- CLAIM_LEDGER_START -->
| Claim | Theorem or artifact | Status |
|---|---|---|
| Seven-dimensional finite response calculus, exact inverse, typed mixed channels, and tensor carrier | `presentationAlgEquiv`, `finrank_responseAlgebra`, `matrix_perturbed_inverse_formula_two_sided`, `Jet2`, `evalJet2`, `polynomial_aeval_taylor_order_two`, `responseTensorPower_finrank` | **Machine-checked** |
| Permutation invariants of the B4 tensor power and exact occupation multiplication | `cellResponseTensorPower_finrank`, `occupationCoordinateEquiv`, `occupationOrbitBasis_mul`, `binarySector_complement_pairing` | **Machine-checked** |
| Named star equilibrium and dense/occupation coefficient equality for every finite n | `starBaseMatrix_posDef`, `starSolve_spec`, `StarResponse.liftedStarMatrix_solution_unique`, `StarResponse.denseStarCompliance_eq_starCompliance`, `StarResponse.invariantStarCompliance_eq_starOccupationEvaluator` | **Machine-checked** |
| Center-compliance factorization and exact 4^n to choose(n+3,3) to choose(n+2,2) ledger | `StarResponse.invariantStarCompliance_eq_radialLift`, `StarResponse.occupationConvolution_starZ_radial_finite`, `StarResponse.starResponse_carrier_dimensions`, `StarResponse.starResponse_carrier_dimensions_eleven`, `StarResponse.radialOccupationFiberEquiv` | **Machine-checked** |
| Unbounded dense/occupation, dense/radial, and occupation/radial coordinate-count ratios | `dense_to_occupation_coordinate_ratio_unbounded`, `dense_to_radial_coordinate_ratio_unbounded`, `occupation_to_radial_coordinate_ratio_unbounded` | **Machine-checked** |
| Fixed 64-site response calculation with tangent, finite-difference, iterative, and canary checks | response artifact, schema, reference tests | **Executable validation** |
| Four same-output star evaluators, exact small-n oracles, negative controls, and 960 timing samples | star artifact, semantic validator, replay test | **Executable validation** |
| Identity-free record of the AI-assisted verification methodology and release gates; not independent attestation of historical process | provenance manifest, axiom guards, release checkers | **Executable validation** |
| Novelty, priority, patentability, and freedom to operate | scoped prior-art ledger and open external-review gates | **Research frontier** |
| A 10,000-fold advantage over the fastest valid structured same-output baseline on another operator family | versioned predeclared benchmark protocol and promotion gate | **Research frontier** |
| PDE, optimization, graph, quantum, lattice, action, cascade, and synthesis extensions | promotion contracts in the Research Program | **Research frontier** |
<!-- CLAIM_LEDGER_END -->

## Reproduction

The canonical public root is `import RNT`. The project pins Lean
`v4.21.0-rc3` and Mathlib commit
`48cebe313b2cc4203ff3f01ccaa171dc6197a528`.

Initial setup:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-lint.txt
.venv/bin/python scripts/bootstrap_lint_tools.py
```

Complete reproduction:

```bash
.venv/bin/python scripts/reproduce.py
```

The gate builds and tests the Lean library, compiles the README witnesses,
checks the axiom surface, replays the exact and binary64 artifacts, exercises
negative controls, regenerates statistics, verifies local documentation, and
applies warning-clean static analysis to the tracked Lean, Python, C++17,
shell, workflow, and JSON surfaces.

It checks every promoted repository claim against its declared local evidence
class. Historical, novelty, patent, freedom-to-operate, and external-review
questions remain explicitly open.

The audited endpoints contain no project-defined axioms, `sorry`, `admit`,
unsafe declarations, or meta-level proof escapes. Their transitive axiom set is
contained in `[propext, Classical.choice, Quot.sound]`: the declared classical,
propositional-extensionality, and quotient foundations inherited from
Lean/Mathlib, not domain assumptions introduced by RNT.

<details>
<summary>Machine-checked public surface used by this README</summary>

```lean
import RNT

#check RNT.presentationAlgEquiv
#check RNT.finrank_responseAlgebra
#check RNT.responseIdeal_isMaximal
#check RNT.responseIdeal_sq_ne_bot
#check RNT.responseIdeal_pow_three_eq_bot
#check RNT.residueEquiv
#check RNT.cotangent_finrank
#check RNT.responseDegree_theta
#check RNT.rntWeight_theta
#check RNT.weightHomology_zero_finrank
#check RNT.weightHomology_one_finrank
#check RNT.weightHomology_two_finrank
#check RNT.weightHomology_three_finrank
#check RNT.ordinaryH_three_finrank
#check RNT.chosenH3_finrank
#check RNT.matrix_perturbed_inverse_formula_two_sided
#check RNT.fullCanary_linear_inverse_fails
#check RNT.Jet2
#check RNT.evalJet2
#check RNT.polynomial_aeval_taylor_order_two
#check RNT.responseTensorPower_finrank
#check RNT.AlgebraLift
#check RNT.cellResponseTensorPower_finrank
#check RNT.occupationCoordinateEquiv
#check RNT.occupationOrbitBasis_mul
#check RNT.binarySector_complement_pairing
#check RNT.starBaseMatrix_posDef
#check RNT.starSolve_spec
#check RNT.StarResponse.liftedStarApply_equivariant
#check RNT.StarResponse.liftedStarSolution_fixed
#check RNT.StarResponse.liftedStarMatrix_solution_unique
#check RNT.StarResponse.denseStarCompliance_eq_starCompliance
#check RNT.StarResponse.invariantStarCompliance_eq_starOccupationEvaluator
#check RNT.StarResponse.invariantStarCompliance_eq_radialLift
#check RNT.StarResponse.occupationConvolution_starZ_radial_finite
#check RNT.StarResponse.starResponse_carrier_dimensions
#check RNT.StarResponse.starResponse_carrier_dimensions_eleven
#check RNT.StarResponse.radialOccupationFiberEquiv
#check RNT.RowEquitable
#check RNT.solution_mem_invariants
#check RNT.mulVec_liftAlong
#check RNT.lumped_solve_and_observable
#check RNT.dense_to_occupation_coordinate_ratio_unbounded
#check RNT.dense_to_radial_coordinate_ratio_unbounded
#check RNT.occupation_to_radial_coordinate_ratio_unbounded
#check RNT.StarResponse.liftedStarMatrix_not_fixed_by_local_flip
#check RNT.StarResponse.tensorFlip_liftedStarSolution_one_leaf_not_fixed
#check RNT.Oracle.base_equation
#check RNT.Oracle.first_B0_equation
#check RNT.Oracle.first_B1_equation
#check RNT.Oracle.first_B2_equation
#check RNT.Oracle.mixed_B0_B1_equation
#check RNT.Oracle.mixed_B0_B2_equation
#check RNT.Oracle.mixed_B1_B2_equation
#check RNT.Oracle.x0_unique
#check RNT.Oracle.xB0_unique
#check RNT.Oracle.xB1_unique
#check RNT.Oracle.xB2_unique
#check RNT.Oracle.xB0B1_unique
#check RNT.Oracle.xB0B2_unique
#check RNT.Oracle.xB1B2_unique
#check RNT.Oracle.exactResponseStep_fixed
#check RNT.Oracle.exactResponseStep_ne_self
#check RNT.Oracle.exactResponseFlow_iterate
#check RNT.Oracle.exactResponseFlow_fixed
#check RNT.Oracle.exactResponseEnergy_step
#check RNT.Oracle.exactResponseFlow_tendsto
#check RNT.exactResponseCarrierSystem
#check RNT.oneFactorCascade_eq_zero
```

</details>

Detailed commands and their failure policy live in
[`scripts/reproduce.py`](scripts/reproduce.py).

## Scope

The release establishes three distinct levels of evidence:

| Level | Established here |
|---|---|
| **Machine-checked** | Exact finite response algebra; permutation and radial factorization of the named star center-compliance coefficient function for every finite `n`; exact dimension laws and unbounded coordinate ratios. |
| **Executable validation** | Exact rational small cases, four same-output binary64 implementations for `n = 4..11`, one recorded CPU timing experiment, and the independent 64-site response case. |
| **Research frontier** | Operator bridges for further physical families, accelerator-specific implementations, comparison with external specialized solvers, and independent novelty or patent review. |

The `245,844.61×` number is the recorded ratio between two named same-output
implementations on one machine. The `100,000,000:1` number is an exact
coordinate ratio at `n = 17`. Neither is asserted as a universal runtime ratio.
The radial theorem factors the center-compliance coefficient function; it is not
a 171-dimensional model of the full lifted operator, and it does not claim
minimality.

The separate 64-site chain is a correctness demonstrator, not a performance
comparison or a general application result.

## Origin, prior art, and research frontier

The earliest examined RNT repository snapshot, dated 21 May 2025, already
contains the program's nilpotent local algebra, tensor powers, sector structure,
binomial weights, lattice, flow, action, cascade, and synthesis architecture.
A later human-directed, AI-assisted investigation reconstructed the tensor and
binomial pattern as a permutation-symmetric response problem, tested the
interpretation against counterexamples, and connected the surviving result to
Lean proofs, exact rational oracles, and independent executable paths.

This is a completed vertical result inside a larger theory—not a claim that every
part of the original RNT architecture has already been formalized.

Hyper-dual arithmetic, symmetric and multisymmetric invariants,
stars-and-bars counting, equitable quotients, recurrence closure, and Schur/Kron
reduction are established ingredients. Relevant sources include
[Fike–Alonso](https://doi.org/10.2514/6.2011-886),
[Vaccarino](https://doi.org/10.5802/aif.2111), and
[Rydh](https://doi.org/10.5802/aif.2312). The project-specific research claim is
their formal and executable conjunction for the declared RNT response semantics
and the named center-compliance observable.

The documented search through 2 September 2026 did not identify a publication
containing that full conjunction. This is a bounded search result, not proof of
global absence. No claim of world novelty, priority, patentability, or freedom
to operate is authorized.

The dated search scope and closest-work comparison are in
[`docs/PRIOR_ART.md`](docs/PRIOR_ART.md); the research chronology and evidence
boundary are in [`docs/PROVENANCE.md`](docs/PROVENANCE.md); formal promotion
criteria for lattice, action, cascade, synthesis, graph, optimization, PDE, and
quantum directions are in the
[`Research Program`](docs/RESEARCH_PROGRAM.md).

The research history and immutable evidence snapshots are recorded in those
versioned provenance artifacts.

Contributions are welcome when a proposed extension identifies its operator and
observable, states its evidence class, proves the required bridge, and includes
an independent falsification path. RNT-LIGHT is distributed under the
[Apache License 2.0](LICENSE).
