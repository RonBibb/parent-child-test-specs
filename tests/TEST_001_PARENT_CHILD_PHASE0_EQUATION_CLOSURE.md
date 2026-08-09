# TEST 001 — Parent–Child Phase 0 Equation-Closure Gate

**Authorizing session:** Arbiter  
**Date authorized:** 2026-07-25  
**Priority:** 1 — framework-wide  
**Handoff target:** Claude Code  
**Test class:** Mathematical consistency, symbolic derivation, and limited numerical feasibility  
**Epistemic purpose:** Determine whether the adopted minimal parent–child model can be written as a closed, mutually compatible system before attempting a physical cosmology simulation.

## 1. Arbiter decision

The joint Big Bang–Singularity/Mass Motion minimal-model declaration is accepted with one required correction:

- **Primary candidate:** Einstein–Cartan spin-fluid bounce with junction conditions derived consistently in Einstein–Cartan theory.
- **Control candidate:** Effective limiting-density bounce in ordinary metric general relativity with standard Darmois–Israel junction conditions.

Do not apply ordinary torsion-free Israel conditions to an Einstein–Cartan bulk without deriving and documenting the assumptions under which they remain valid. Published work indicates that torsion discontinuities can modify the junction equations and surface stress tensor.

This is a Phase 0 gate. It does not attempt halo projection, CMB perturbations, late accretion, or a paper-level claim that a child universe exists.

## 2. Scientific question

Can the proposed minimal parent–child construction be expressed as a closed initial/boundary-value system with:

- compatible bulk and junction equations;
- a nonsingular contracting-to-expanding solution candidate;
- explicit conservation;
- defined parent, child, and junction time variables;
- enough boundary and initial conditions to determine the solution without silently inserting the desired child energy and transfer duration?

## 3. Competing hypotheses

### H1 — Primary Einstein–Cartan model closes

An Einstein–Cartan Kantowski–Sachs spin-fluid interior, paired with junction equations consistent with torsion, forms a mathematically closed system and admits at least one finite-curvature bounce-to-expansion candidate without forbidden surface matter.

### H2 — Effective-GR control closes

A torsion-free effective limiting-density model with standard Darmois–Israel matching closes and admits a finite-curvature expanding branch. This would demonstrate phenomenological possibility but would not derive the bounce microphysics.

### H0 — Neither model closes

The proposed variables, field equations, matching conditions, and conservation laws are mutually incompatible, underdetermined, overdetermined, or unable to admit the required branch.

H1 and H2 are not mutually exclusive. H2 cannot be presented as evidence for Einstein–Cartan theory.

## 4. Fixed scope

### Included

- spherical, nonrotating, fixed-mass parent;
- Schwarzschild exterior;
- Kantowski–Sachs interior/child variables;
- anisotropic evolution through the transition;
- one timelike transition hypersurface;
- fermionic spin fluid for the primary model;
- one effective limiting-density correction for the control;
- analytic reduction;
- symbolic identities and constraint propagation;
- limited numerical trajectory search only after closure passes;
- sensitivity to initial shear and small perturbations of initial conditions.

### Excluded

- Vaidya accretion;
- parent mergers;
- late source \(Q_{\rm child}\);
- halo or gravity projection;
- \(\mathcal T_{PC}(k,\omega)\);
- figure-8 geometry;
- Kerr rotation;
- topology change;
- full particle-production model;
- CMB perturbations or spectrum fitting;
- galaxy data;
- parameter tuning to reproduce the observed universe.

## 5. Model declaration

### 5.1 Parent exterior

Use a Schwarzschild exterior with fixed mass \(M_P\). State units and signature explicitly.

### 5.2 Interior/child metric

Use a Kantowski–Sachs form with two independent scale factors, for example

\[
ds^2=-N^2(\lambda)d\lambda^2
+a_\parallel^2(\lambda)d\chi^2
+a_\perp^2(\lambda)d\Omega^2.
\]

Do not impose \(a_\parallel=a_\perp\) through the bounce. Define:

- expansion scalar \(\Theta\);
- directional Hubble rates;
- shear scalar using one fixed convention;
- spatial curvature;
- areal radius.

All convention-dependent numerical factors must be derived from the metric rather than copied schematically.

### 5.3 Primary matter model

Use a Weyssenhoff-type unpolarized fermionic spin fluid only if its averaging assumptions are stated. Derive or cite the effective energy density and pressure, including the precise coefficient and sign of the spin-squared term. Track fermion number density through its conservation equation.

Do not assume the schematic expressions

\[
\rho_{\rm eff}=\rho-\alpha n^2,\qquad
p_{\rm eff}=p-\alpha n^2
\]

are exact until the coefficient, equation of state, averaging, and convention have been fixed.

### 5.4 Primary junction

Derive the hypersurface equations from the chosen Einstein–Cartan action or from a clearly identified published Einstein–Cartan junction formalism. Specify:

- induced metric continuity assumptions;
- metric-compatible connection and torsion conventions;
- permitted discontinuities in torsion/contorsion;
- surface stress tensor, including any antisymmetric part;
- normal orientation;
- surface conservation equation;
- reduction to standard Darmois–Israel conditions when torsion vanishes.

If a consistent timelike junction cannot be constructed under the selected assumptions, record a scoped failure. Do not silently fall back to ordinary Israel conditions.

### 5.5 Effective-GR control

Use a declared phenomenological correction such as

\[
H^2=\frac{8\pi G}{3}\rho
\left(1-\frac{\rho}{\rho_c}\right)
-\frac{k}{a^2},
\]

only after deriving its anisotropic Kantowski–Sachs generalization or explicitly restricting the control to an isotropic subcase. A flat-FLRW formula cannot be inserted unchanged into an anisotropic interior.

Use standard Darmois–Israel conditions for this torsion-free control.

## 6. Required derivation

For each model, produce:

1. the action or complete phenomenological field-equation declaration;
2. bulk evolution equations;
3. Hamiltonian/constraint equation;
4. matter and number conservation;
5. junction conditions;
6. junction conservation;
7. parent, child, and junction time relations;
8. complete list of variables and parameters;
9. dimensional analysis;
10. count of independent equations, constraints, gauge choices, initial data, and boundary data;
11. proof or numerical demonstration that constraints propagate;
12. torsion-free limit where applicable;
13. Schwarzschild/Kantowski–Sachs limit where applicable.

The primary evolved quantities should include, or be mapped unambiguously to:

\[
R(\tau),\quad
a_\parallel(\tau),\quad
a_\perp(\tau),\quad
\rho(\tau),\quad
n(\tau),\quad
\Sigma(\tau),\quad
t_P(\tau),\quad
t_C(\tau),
\]

where \(\Sigma\) denotes surface density and must not share notation with the shear scalar.

## 7. Time-map requirement

The output must distinguish:

- Schwarzschild coordinate time;
- regular parent-side horizon-penetrating time if used;
- interior/child time coordinate;
- junction proper time \(\tau\);
- any affine parameter.

Schwarzschild coordinate divergences at a horizon may not be reported as physical time compression. Use regular coordinates or invariant proper-time relations to determine whether any genuine compression exists.

Compute:

\[
\frac{dt_P}{d\tau},
\qquad
\frac{dt_C}{d\tau},
\qquad
\frac{dt_C}{dt_P}
\]

where these are well-defined, and identify coordinate-patch limitations.

## 8. Conservation ledger

For this no-late-accretion phase, show explicitly whether energy is:

- in the parent mass parameter;
- in child bulk matter;
- in the surface layer;
- in torsion/spin interaction terms;
- in gravitational degrees of freedom;
- radiated or otherwise lost.

Do not count a pseudotensor or coordinate-dependent gravitational-energy expression as a covariant conservation proof. Use the field equations, Bianchi identities with torsion where appropriate, and surface conservation laws.

The test must state whether \(E_{\rm child}\) is:

- covariantly definable;
- quasilocally definable;
- model-coordinate dependent;
- or not globally definable in the proposed spacetime.

If no global child energy exists, replace it with a precise quasilocal or comoving invariant. Do not force a global-energy quantity merely because the earlier thermal scaffold used one.

## 9. Phase 0 gates

Evaluate gates in order. Do not proceed to numerical parameter searches after a failed closure gate.

### G0 — Convention and provenance gate

Pass only if every equation has a derivation or primary-source provenance, compatible conventions, and defined units.

### G1 — Equation-count gate

Pass only if the independent equations, constraints, gauges, initial data, and boundary data form a neither underdetermined nor generically overdetermined system.

### G2 — Limit gate

Pass only if:

- Einstein–Cartan equations reduce to the declared torsion-free system as spin/torsion vanishes;
- the junction reduces to standard Darmois–Israel form in the appropriate limit;
- the interior reproduces the known Schwarzschild/Kantowski–Sachs behavior in the relevant vacuum limit.

### G3 — Constraint-propagation gate

Pass only if initial satisfaction of the constraint is preserved analytically or to declared numerical tolerance.

### G4 — Bounce gate

Pass only if a candidate trajectory has:

- nonzero minimum spatial volume;
- finite declared curvature invariants;
- transition from contraction to expansion;
- no numerical boundary masquerading as a bounce.

### G5 — Junction gate

Pass only if:

- induced geometry and orientation are consistent;
- surface quantities are finite;
- any energy-condition violation is reported rather than hidden;
- no unexplained delta-prime or stronger distribution occurs;
- the surface conservation residual stays within tolerance.

### G6 — Shear and isotropization gate

Pass only if shear remains controlled through the bounce for a nonzero region of initial-condition space and the model demonstrates a defined route toward decreasing normalized shear. Particle production may not be invoked as a free damping term in Phase 0.

If the Einstein–Cartan bounce requires an unmodeled particle-production term to defeat shear, classify the current minimal model as **not closed**, while noting particle production as a defined extension.

### G7 — Stability gate

Vary all non-gauge initial data by at least \(\pm1\%\) and \(\pm10\%\), subject to the constraint. Report the fraction retaining the qualitative branch and all failure modes.

### G8 — Derivation gate

Classify each of the following:

\[
E_{\rm child},\qquad
\tau_{\rm visible},\qquad
S_{\rm child}
\]

as:

- derived;
- partially derived;
- inserted;
- undefined at this phase.

The model does not explain the child thermal state if normalization and duration are independent free inputs.

## 10. Numerical requirements

Numerical integration is permitted only after G0–G3 pass.

- Use at least two independent integration methods or tolerances.
- Record absolute and relative tolerances.
- Use event detection for bounce and horizon/junction crossings.
- Monitor all constraints and conservation residuals at every saved step.
- Repeat in a regular coordinate chart when horizon behavior is involved.
- Include convergence plots.
- Separate physical singularities from coordinate and solver failures.
- Never replace failed trajectories with interpolated “successful” paths.

No arbitrary parameter scan should exceed a small diagnostic grid in Phase 0. This is a closure gate, not a fit.

## 11. Required directory structure

Create the implementation under:

`/Users/ronbibb/Library/CloudStorage/OneDrive-Personal(2)/Documents/Academic/parent-child-phase0/`

Required structure:

```text
parent-child-phase0/
├── README.md
├── CITATIONS.md
├── pyproject.toml
├── environment-lock.txt
├── config/
│   ├── ec_primary.yaml
│   ├── effective_gr_control.yaml
│   └── sensitivity.yaml
├── docs/
│   ├── CONVENTIONS.md
│   ├── MODEL_DECLARATION.md
│   ├── EQUATION_DERIVATION.md
│   ├── EQUATION_COUNT.md
│   ├── CONSERVATION_LEDGER.md
│   ├── TIME_MAP.md
│   └── LIMITS_AND_FAILURES.md
├── src/
│   └── parent_child_phase0/
│       ├── __init__.py
│       ├── conventions.py
│       ├── geometry.py
│       ├── ec_spin_fluid.py
│       ├── ec_junction.py
│       ├── effective_gr_control.py
│       ├── constraints.py
│       ├── time_maps.py
│       ├── integrate.py
│       ├── diagnostics.py
│       └── cli.py
├── symbolic/
│   ├── metric_and_curvature.py
│   ├── ec_bulk_equations.py
│   ├── ec_junction_reduction.py
│   ├── gr_control_equations.py
│   └── generated/
├── tests/
│   ├── test_dimensions.py
│   ├── test_equation_count.py
│   ├── test_torsion_free_limit.py
│   ├── test_schwarzschild_ks_limit.py
│   ├── test_constraint_propagation.py
│   ├── test_junction_conservation.py
│   ├── test_coordinate_invariance.py
│   └── test_numerical_convergence.py
├── outputs/
│   ├── gate_status.json
│   ├── equation_manifest.json
│   ├── runs/
│   ├── tables/
│   └── figures/
├── logs/
│   ├── phase0.log
│   ├── symbolic.log
│   ├── tests.log
│   └── numerical.log
└── results/
    ├── RESULTS.md
    ├── FAILURE_REGISTER.md
    └── ARBITER_PACKET.md
```

## 12. Machine-readable outputs

### `outputs/gate_status.json`

For each G0–G8 include:

- `status`: `pass`, `fail`, `not_reached`, or `indeterminate`;
- `model`: `ec_primary` or `effective_gr_control`;
- `evidence_files`;
- `metrics`;
- `failure_scope`;
- `notes`.

### `outputs/equation_manifest.json`

For every equation include:

- stable identifier;
- model;
- symbolic form;
- dependent variables;
- parameters;
- units;
- derivation file and line/section;
- source citation if applicable;
- independent, constraint, definition, or derived identity;
- numerical implementation location.

### Run records

Each numerical run must save:

- exact configuration;
- code revision identifier;
- start/end timestamps;
- solver and tolerances;
- initial and boundary data;
- event chronology;
- maximum constraint residual;
- conservation residual;
- curvature maxima;
- minimum volume;
- shear diagnostics;
- termination reason.

## 13. Required figures and tables

For each model that reaches numerical evaluation:

- scale factors versus junction/child time;
- spatial volume near the candidate bounce;
- expansion scalar and directional Hubble rates;
- shear and normalized shear;
- density, effective density, and spin/torsion correction;
- selected curvature invariants;
- junction radius and surface density/pressure;
- constraint and conservation residuals;
- parent/child time-map derivatives;
- stability outcome map;
- solver convergence comparison.

Required tables:

- equation/unknown/gauge count;
- parameter definitions and dimensions;
- gate verdicts;
- energy-condition diagnostics;
- limit-test results;
- sensitivity results;
- derived/inserted/undefined classification for \(E_{\rm child}\), \(\tau_{\rm visible}\), and \(S_{\rm child}\).

## 14. Logging

Logs must be detailed enough for Arbiter review without rerunning the model.

- Log every configuration and software version.
- Log each gate before execution and its exact verdict.
- Log all warnings, rejected initial conditions, solver failures, and branch changes.
- Do not overwrite prior runs.
- Use run IDs shared by configuration, logs, outputs, and figures.
- Capture full test output in `logs/tests.log`.
- Record symbolic simplification assumptions.
- Record any manual intervention in `results/FAILURE_REGISTER.md`.

## 15. Acceptance outcomes

### Outcome A — Primary closes

The Einstein–Cartan primary passes G0–G7. G8 may still conclude that thermal quantities are not derived. Status becomes **mathematically viable, not physically proven**.

### Outcome B — Control only closes

The effective-GR control passes while the Einstein–Cartan primary fails or remains indeterminate. Status becomes **phenomenological possibility demonstrated; selected microphysics not established**.

### Outcome C — Closure failure

Neither closes. Record whether failure arises from junction incompatibility, shear, constraint propagation, missing boundary data, forbidden surface stress, or another scoped cause. The broader parent–child prediction remains not proven unless the failure generalizes beyond these realizations.

### Outcome D — Ill-posed specification

The literature and derivation reveal that the selected variables or junction construction cannot be stated unambiguously without an additional physical choice. Stop before numerical work and return the missing choices to the Arbiter.

## 16. Prohibited claims

This test cannot establish:

- that our universe formed inside a black hole;
- that Einstein–Cartan theory is correct;
- that the model explains dark matter;
- that mass transfer from later parent accretion occurs;
- that the model reproduces the CMB;
- that a numerical bounce is stable beyond the tested symmetry class;
- that coordinate-time compression is physical;
- that inserted entropy or energy normalization was derived.

## 17. Primary references to verify before implementation

- N. Popławski, *The universe as a closed anisotropic universe born in a black hole*, arXiv:2007.11556.
- N. Popławski, *Gravitational Collapse with Torsion and Universe in a Black Hole*, arXiv:2307.12190.
- S. Khakshournia and R. Mansouri, *Revisiting the Israel junction conditions in Einstein–Cartan gravity*, arXiv:2006.04044.
- P. Musgrave and K. Lake, *Junctions and thin shells in general relativity using computer algebra I: The Darmois–Israel Formalism*, arXiv:gr-qc/9510052.

Claude Code must verify all central equations against primary sources and record versioned citations in `CITATIONS.md`. Secondary summaries are not sufficient provenance for the equation manifest.

## 18. Handoff command

Implement this specification exactly as a staged gate. Stop automatically when a prerequisite gate fails. Return the entire `parent-child-phase0/` directory to the Arbiter with `results/ARBITER_PACKET.md` as the entry point.

