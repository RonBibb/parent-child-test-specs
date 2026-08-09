# TEST 003 — J1 Einstein–Cartan Boundary Closure

**Authorized:** 2026-07-25  
**Priority:** 1  
**Handoff:** Claude Code  
**Implementation:** /Users/ronbibb/Library/CloudStorage/OneDrive-Personal(2)/Documents/Academic/parent-child-j1/

## Purpose

Determine whether action-derived Einstein–Cartan spin/torsion boundary terms can close the junction left unresolved by TEST 001 and whether they alter the accepted TEST 002 exterior result that torsion-free matching requires exotic surface density.

This is a boundary-closure calculation, not a bounce simulation.

## Fixed control

For the ordinary exterior timelike gluing \(F>0\), TEST 002 established:

\[
K^\theta{}_{\theta,C0}=0,
\]

\[
|K^\theta{}_{\theta,C1}|
<
\frac{|\dot R|}{R}
<
\frac{\beta}{R}
=|K^\theta{}_{\theta,P}|.
\]

Thus torsion-free J0 matching requires \(\sigma<0\) for both exterior embeddings. TEST 003 must recover this when boundary spin/torsion vanishes.

## Outcomes

- **J1-A:** effective-fluid/no-surface-spin reduction; ordinary Israel emerges and exterior J0-B remains.
- **J1-B:** finite action-derived surface-spin closure changes the angular junction sufficiently.
- **J1-C:** closure requires exotic, unbounded, arbitrary, or unstable spin/surface matter.
- **J1-D:** thin-shell distributional formalism fails; smooth transition promoted.
- **J1-E:** exterior timelike branch fails, but interior/spacelike branch remains open.
- **J1-F:** independent free functions leave the theory underdetermined.

## Required provenance

Verify primary sources including:

- Khakshournia and Mansouri, arXiv:2006.04044.
- Popławski, arXiv:2007.11556.
- A primary Einstein–Cartan–Sciama–Kibble action reference.
- A primary Weyssenhoff-fluid/spin-averaging reference.
- A primary distributional-geometry reference if discontinuous connection products occur.

Every load-bearing equation must be derived or primary-source verified under matched conventions.

## Action and fields

Start from a declared action such as

\[
S=
\frac{1}{2\kappa}\int eR(e,\omega)\,d^4x
+S_{\rm matter}[e,\omega,\Psi]
+S_\Sigma.
\]

Declare tetrad/metric variables, independent connection, torsion, contorsion, curvature conventions, matter fields, spin current, boundary terms, and surface action.

Do not begin from a phenomenologically selected modified-Israel equation.

## Bulk derivation

Derive:

1. metric/tetrad equation;
2. Cartan torsion–spin equation;
3. algebraic torsion solution where applicable;
4. effective metric equation after integrating out torsion;
5. spin-fluid effective stress;
6. energy–momentum and spin conservation;
7. torsion-free limit.

State whether torsion propagates or is algebraic and what may remain distributional at the surface.

## Spin-fluid averaging

Distinguish

\[
\langle s_{\mu\nu}\rangle
\quad\text{from}\quad
\langle s_{\mu\nu}s^{\mu\nu}\rangle.
\]

Derive consequences of vanishing mean spin, nonzero spin-squared stress, the selected spin supplementary condition, discontinuous density/EOS, and possible surface spin.

Vanishing mean spin must not be assumed to eliminate every boundary contribution.

## Boundary branches

### B0 — effective-fluid/no-surface-spin

Test whether ordinary Israel matching follows when mean surface spin, delta-function spin, and distributional contorsion vanish while spin-squared effects remain in \(T_{\mu\nu}^{\rm eff}\).

If valid, recover exterior J0-B explicitly.

### B1 — orthogonal torsion discontinuity

Implement the cited Einstein–Cartan junction branch with torsion discontinuity orthogonal to the hypersurface. Derive generalized surface stress, symmetric/antisymmetric parts, tangentiality, surface spin, conservation, and torsion-free limit.

### B2 — finite surface-spin layer

Permit surface spin only through a declared surface action or constitutive law. Derive rather than tune its contribution.

### BX — alternative

Allow only if derived from a stated action and compatible distributional prescription.

## Causal domains

Treat separately:

- **T0:** exterior timelike control;
- **T1:** horizon-crossing timelike branch in a regular chart;
- **S1:** interior spacelike branch with sign-adjusted junction equations;
- **L1:** smooth finite transition, reserved if thin-shell closure fails.

## Generalized junction

Derive the actual surface equation. The schematic form

\[
[K_{ab}]-h_{ab}[K]
+\mathcal J^{(\rm torsion)}_{ab}
=-\kappa S_{ab}
\]

is only a target. Derive \(\mathcal J^{(\rm torsion)}_{ab}\), including its symmetric and antisymmetric parts, torsion/contorsion jumps, surface-spin dependence, orientation behavior, units, and torsion-free limit.

## Quantitative angular target

Define

\[
\Delta_\theta
=[K^\theta{}_\theta]
+\mathcal J^\theta{}_\theta.
\]

For each exterior branch report:

- torsion-free \(\Delta_\theta\);
- correction required for \(\sigma=0\);
- correction required for \(\sigma>0\);
- action-derived torsion correction;
- surplus or deficit;
- any violation induced elsewhere.

This is the central discriminating calculation.

## Full surface system

Derive temporal, angular, antisymmetric, spin-current, and conservation equations. Count unknown surface functions and independent equations.

Arbitrary unconstrained functions imply J1-F, not closure.

## Distributional audit

Identify delta, delta-prime, undefined products, discontinuous induced geometry, and incompatible connection/contorsion jumps. Classify each as admissible, regularization-dependent, or fatal.

Do not cancel undefined distributions through informal symbolic simplification.

## Conservation ledger

Derive parent flux, child flux, surface stress, surface spin, torsion/contact terms, surface work, radiation, and nonlocalizable gravitational contributions.

Energy–momentum and spin-current residuals must be evaluated independently.

## Orientation and reflection diagnostics

For each branch report hypersurface causal character, normal and areal-radius orientation, local future direction, regular-chart time signs, and convention-invariant stress/spin.

Negative density, square-root signs, or coordinate divergences do not establish time reversal.

## Admissibility

Evaluate surface NEC/WEC/DEC/SEC, antisymmetric-stress invariants, spin-density finiteness, constitutive stability, torsion/curvature invariants, and sensitivity to smoothing.

## Gates

- **G0:** provenance and conventions.
- **G1:** well-posed action variation.
- **G2:** effective-fluid limit.
- **G3:** distributional consistency.
- **G4:** B0 recovers Israel and TEST 002 J0-B.
- **G5:** complete generalized surface equations.
- **G6:** energy–momentum and spin conservation.
- **G7:** angular-target test.
- **G8:** T0/T1/S1 causal-domain comparison.
- **G9:** J1-A through J1-F classification.

## Directory structure

    parent-child-j1/
    ├── README.md
    ├── CITATIONS.md
    ├── pyproject.toml
    ├── environment-lock.txt
    ├── bootstrap.sh
    ├── verify.sh
    ├── config/
    │   ├── conventions.yaml
    │   ├── branch_b0.yaml
    │   ├── branch_b1.yaml
    │   ├── branch_b2.yaml
    │   ├── domain_t0.yaml
    │   ├── domain_t1.yaml
    │   └── domain_s1.yaml
    ├── docs/
    │   ├── ACTION_AND_VARIATION.md
    │   ├── SPIN_FLUID_AVERAGING.md
    │   ├── BOUNDARY_BRANCHES.md
    │   ├── DISTRIBUTIONAL_AUDIT.md
    │   ├── CONSERVATION_LEDGER.md
    │   ├── ORIENTATION_AND_TIME.md
    │   └── LIMITS_AND_FAILURES.md
    ├── symbolic/
    │   ├── ec_action.py
    │   ├── cartan_equation.py
    │   ├── effective_fluid.py
    │   ├── hypersurfaces.py
    │   ├── generalized_junction.py
    │   ├── surface_spin.py
    │   ├── conservation.py
    │   ├── angular_target.py
    │   ├── torsion_free_limit.py
    │   └── generated/
    ├── src/parent_child_j1/
    │   ├── __init__.py
    │   ├── conventions.py
    │   ├── branches.py
    │   ├── diagnostics.py
    │   └── run_gates.py
    ├── tests/
    │   ├── test_dimensions.py
    │   ├── test_action_variation.py
    │   ├── test_cartan_equation.py
    │   ├── test_torsion_free_limit.py
    │   ├── test_j0_recovery.py
    │   ├── test_distributional_orders.py
    │   ├── test_surface_equations.py
    │   ├── test_spin_conservation.py
    │   ├── test_energy_conservation.py
    │   ├── test_orientation_transform.py
    │   ├── test_angular_target.py
    │   └── test_causal_domains.py
    ├── outputs/
    │   ├── gate_status.json
    │   ├── equation_manifest.json
    │   ├── branch_comparison.csv
    │   ├── angular_target.csv
    │   ├── symbolic/
    │   └── tables/
    ├── logs/
    │   ├── symbolic.log
    │   ├── tests.log
    │   └── gates.log
    └── results/
        ├── RESULTS.md
        ├── FAILURE_REGISTER.md
        └── ARBITER_PACKET.md

## Machine-readable outputs

The equation manifest must record every action term, equation, convention, field, unit, derivation, source, branch, causal domain, and status.

The branch table must report closure, stress, spin, distributional order, conservation, energy conditions, torsion-free recovery, and unresolved functions for every B0/B1/B2 and T0/T1/S1 combination.

The angular-target table must report torsion-free mismatch, required correction, derived correction, surplus/deficit, and associated violations.

## Arbiter packet

Lead with:

1. J1-A through J1-F classification;
2. action and boundary assumptions;
3. B0 recovery of J0-B;
4. B1/B2 angular correction;
5. distributional consistency;
6. stress/spin and energy conditions;
7. conservation;
8. causal-domain comparison;
9. thin-shell versus smooth-transition implication;
10. remaining dependencies.

## Stop conditions

Stop if the action lacks a well-posed boundary variation, free surface functions remain, undefined distributions appear, causal character is mishandled, the torsion-free limit fails, J0-B is not recovered in B0, surface spin is chosen after viewing the target, or an unconstrained constitutive law is tuned.

## Prohibited claims

TEST 003 cannot establish bounce existence, child-universe formation, ongoing transfer, time reversal/compression, halo projection, CMB generation, or observational validity of Einstein–Cartan gravity.

## Handoff

Perform the action and boundary derivation symbolically before numerical work. Do not run a bounce trajectory. Preserve every branch and negative result. Return the complete parent-child-j1 directory with results/ARBITER_PACKET.md as the entry point.

