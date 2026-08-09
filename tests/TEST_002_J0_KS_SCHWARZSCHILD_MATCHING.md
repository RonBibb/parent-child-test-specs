# TEST 002 — J0 Kantowski–Sachs/Schwarzschild Torsion-Free Matching

**Authorizing session:** Arbiter  
**Date authorized:** 2026-07-25  
**Priority:** 1 — next executable geometry control  
**Handoff target:** Claude Code  
**Implementation directory:** /Users/ronbibb/Library/CloudStorage/OneDrive-Personal(2)/Documents/Academic/parent-child-j0/

## V2 revision order — binding after first-return review

**Revision authorized:** 2026-07-25  
**First-return review:** /Users/ronbibb/Library/CloudStorage/OneDrive-Personal(2)/Documents/Academic/Arbiter/reviews/REVIEW_TEST_002_2026-07-25.md  
**First-return J0-C verdict:** rejected  
**Current status:** TEST 002 incomplete; exterior C0 angular mismatch provisional; C1 viability unresolved

Claude Code must revise the existing implementation in place while preserving the first return under:

    parent-child-j0/outputs/runs/run_v1_2026-07-25/

The rerun must return:

    parent-child-j0/results/ARBITER_PACKET_V2.md

The following corrections override any conflicting wording or implementation from the first return.

### V2-R1 — Correct the moving-child normal and angular curvature

For

\[
u^\mu=(\dot t_C,\dot\chi,0,0),
\qquad
N^2\dot t_C^2-a_\parallel^2\dot\chi^2=1,
\]

derive the normal without substituting a special branch prematurely. Up to orientation, verify

\[
n_\mu=(-Na_\parallel\dot\chi,\;Na_\parallel\dot t_C,\;0,\;0).
\]

Derive \(K^\theta{}_{\theta,C1}\) directly from the embedding. The expected structural form is

\[
K^\theta{}_{\theta,C1}
=\epsilon_C
\frac{a_\parallel\dot\chi}{N}
\frac{d a_\perp/dt_C}{a_\perp}
=\epsilon_C
\frac{a_\parallel\dot\chi\,\dot R}
{N\dot t_C\,a_\perp},
\]

where \(\epsilon_C\) is the declared orientation sign. Do not assume this expression until the direct tensor calculation confirms it.

The first-return expression omitted \(\dot t_C\) and is retracted.

### V2-R2 — Turning-point and bounce limit

Any solution containing \(1/\dot R\) must declare \(\dot R\ne0\). Evaluate:

\[
\lim_{\dot R\to0}K^a{}_b,
\qquad
\lim_{\dot R\to0}\sigma,
\qquad
\lim_{\dot R\to0}p_s,
\]

using the unsolved junction equations, not a divided expression.

Determine whether angular-jump cancellation is possible at a turning point. Do not call C1 finite or viable if its required boundary velocity diverges.

### V2-R3 — Complete temporal extrinsic curvature

Derive explicitly:

\[
K^\tau{}_{\tau,P},
\qquad
K^\tau{}_{\tau,C0},
\qquad
K^\tau{}_{\tau,C1}.
\]

Include all acceleration, lapse-derivative, scale-factor, and boundary-velocity terms. Verify each result independently through:

1. direct embedding differentiation; and
2. \(K_{ab}=e_a{}^\mu e_b{}^\nu\nabla_\mu n_\nu\).

### V2-R4 — Solve the complete Israel system

Construct the full residual:

\[
\mathcal I_{ab}
=[K_{ab}]-h_{ab}[K]
+\frac{8\pi G}{c^4}S_{ab}.
\]

Derive both

\[
\sigma=-\frac{c^4}{4\pi G}[K^\theta{}_\theta],
\]

and

\[
p_s=\frac{c^4}{8\pi G}
\left([K^\tau{}_\tau]+[K^\theta{}_\theta]\right)
\]

under the declared convention, verifying signs from the tensor equation.

A G5 pass requires every independent component of \(\mathcal I_{ab}\) to vanish after substituting the independently derived \(\sigma\) and \(p_s\).

Do not call a branch shell-free unless both \(\sigma=0\) and \(p_s=0\).

### V2-R5 — Enumerate orientation branches

Introduce explicit orientation variables:

\[
\epsilon_P,\epsilon_C\in\{-1,+1\}.
\]

Evaluate every geometrically admissible pair before applying energy conditions. Record:

- direction of each normal;
- sign of \(n^\mu\partial_\mu R\);
- areal-radius behavior;
- jump convention;
- future-directed tangent condition;
- whether the gluing is ordinary, back-to-back, throat-like, or otherwise.

The C0 normal has \(n^\mu\partial_\mu a_\perp=0\); do not describe it as pointing toward increasing areal radius.

Physical conclusions must be invariant under a simultaneous, consistent change of normal and jump conventions.

### V2-R6 — Correct energy-condition logic

For

\[
S^a{}_b=\operatorname{diag}(-\sigma,p_s,p_s),
\]

evaluate:

- NEC: \(\sigma+p_s\ge0\);
- WEC: \(\sigma\ge0\) and \(\sigma+p_s\ge0\);
- DEC: \(\sigma\ge0\) and \(\sigma\ge|p_s|\);
- SEC: \(\sigma+p_s\ge0\) and \(\sigma+2p_s\ge0\).

If \(\sigma=0\) and \(p_s\ne0\), DEC fails automatically. Do not label a pressure-only layer non-exotic without the complete condition table.

### V2-R7 — Derive surface conservation

Calculate

\[
\mathcal Q_b
=D_aS^a{}_b
+[T_{\mu\nu}n^\mu e^\nu{}_b]^P_C.
\]

For spherical symmetry, derive the temporal component explicitly as surface-energy change plus area work plus normal flux. State which bulk equations and junction equations are used.

G6 passes only if the independently constructed residual vanishes. A prose ledger is not a calculation.

### V2-R8 — Implement a real horizon-regular chart

Use ingoing Eddington–Finkelstein or Painlevé–Gullstrand coordinates to derive:

- parent embedding;
- induced metric;
- normalized normal;
- extrinsic curvature;
- time relation.

Verify agreement of invariant surface quantities with Schwarzschild coordinates where both charts are valid. An unconditional assertion is prohibited.

### V2-R9 — Separate causal domains

Report distinct branches for:

1. exterior timelike shell, \(R>2M\);
2. horizon crossing in a regular chart;
3. interior \(R<2M\), with causal roles re-evaluated;
4. turning point \(\dot R=0\).

Do not generalize an exterior result to the black-hole interior.

If a timelike thin shell cannot represent the desired interior transition, return a scoped limitation and identify whether a spacelike junction or smooth transition is the appropriate next class.

### V2-R10 — Required missing tests

Add and execute:

- test_normal_normalization.py;
- test_israel_residual.py;
- test_surface_conservation.py;
- test_orientation_transform.py;
- a genuine test_horizon_regular_chart.py;
- test_turning_point_limit.py;
- test_energy_conditions.py;
- test_c1_angular_curvature.py.

Repair test_dimensions.py so it verifies units rather than merely checking that an expression is finite.

### V2-R11 — Corrected gate discipline

The V2 runner must begin from these statuses:

| Gate | Starting status |
|---|---|
| G0 | prerequisite pass, subject to rerun |
| G1 | partial |
| G2 | pass for exterior C0; C1 provisional |
| G3 | partial |
| G4 | parent/C0 angular only |
| G5 | indeterminate |
| G6 | not performed |
| G7 | partial |
| G8 | unresolved |

No gate may inherit a V1 pass without rerunning the corrected calculation.

### V2-R12 — Reflection/time-orientation diagnostic

Because negative signs motivated a possible reflection interpretation, report separately:

- normal orientation;
- areal-radius orientation;
- local future direction;
- parent and child time-coordinate signs in regular charts;
- convention-invariant surface density and pressure;
- whether any viable branch has opposite areal-radius orientations;
- whether any derived cross-region ordering is reversed.

Do not interpret a square-root sign, negative surface density, or Schwarzschild coordinate divergence alone as reversed time.

### V2 acceptance rule

The V2 Arbiter packet must classify each embedding/orientation/domain combination separately. “Moving boundary viable” is permitted only if:

- the complete normal is valid;
- all \(K^a{}_b\) components are finite on the stated domain;
- the full Israel residual vanishes;
- conservation is verified;
- energy conditions are reported correctly;
- the time orientation is future-directed and chart-consistent;
- the turning-point limitation is explicit.

## Purpose

Determine whether a timelike hypersurface can consistently join a Schwarzschild parent region to a Kantowski–Sachs child/interior in ordinary torsion-free general relativity, and determine the surface matter, conservation ledger, and time relations required by that match.

This J0 control does not establish Einstein–Cartan gravity, a bounce, mass transfer, gravity projection, or a child-universe interpretation.

## Outcomes

- **J0-A:** acceptable closure.
- **J0-B:** mathematical closure requiring exotic surface matter.
- **J0-C:** comoving boundary fails, moving boundary remains viable.
- **J0-D:** scoped thin-shell control failure.
- **J0-E:** an additional physical choice is required.

## Prerequisites

1. Remove the retracted V1 shear ansatz and verdict from the active TEST 001 pipeline and logs.
2. Complete the Hamiltonian-residual propagation identity for \(\mathcal C=G^t{}_t+\kappa\epsilon_{\rm eff}\).
3. Preserve V1/V2 records.
4. Record completion in results/PREREQUISITE_AUDIT.md.

Stop if prerequisites fail.

## Spacetimes

Parent:

\[
ds_P^2=-F(R)c^2dT^2+\frac{dR^2}{F(R)}+R^2d\Omega^2,
\qquad
F(R)=1-\frac{2GM_P}{c^2R}.
\]

Repeat the parent relations in a horizon-regular chart.

Child:

\[
ds_C^2=-N^2(t)c^2dt^2+a_\parallel^2(t)d\chi^2+a_\perp^2(t)d\Omega^2.
\]

Keep the scale factors symbolic and impose no bounce.

## Embeddings

Use \(y^a=(\tau,\theta,\phi)\).

Parent:

\[
X_P^\mu=(T(\tau),R(\tau),\theta,\phi).
\]

Comoving child C0:

\[
X_{C0}^\mu=(t_C(\tau),\chi_0,\theta,\phi).
\]

Moving child C1:

\[
X_{C1}^\mu=(t_C(\tau),\chi(\tau),\theta,\phi),
\]

\[
-N^2c^2\dot t_C^{\,2}+a_\parallel^2\dot\chi^{\,2}=-c^2.
\]

For all branches derive proper-time conditions, tangents, normalized normals, orientation signs, and \(R=a_\perp(t_C)\). Determine rather than assume whether \(K^{C0}_{\theta\theta}=0\) and whether C1 changes the angular mismatch.

## Required derivation

1. Declare metric, curvature, extrinsic-curvature, jump, normal, pressure, and unit conventions.
2. Derive induced metrics on P, C0, and C1 and enforce their equality.
3. Construct normals and verify orthogonality and unit normalization.
4. Derive \(K^\tau{}_\tau\), \(K^\theta{}_\theta=K^\phi{}_\phi\), and \(K\) on both sides.
5. Apply
   \[
   [K_{ab}]-h_{ab}[K]=-\frac{8\pi G}{c^4}S_{ab},
   \]
   with \(S^a{}_b=\operatorname{diag}(-\sigma,p_s,p_s)\) only after verifying spherical consistency.
6. Derive \(\sigma\), \(p_s\), shell-free conditions, forced equations of state, divergences, and every admissible orientation.
7. Derive surface conservation:
   \[
   D_aS^a{}_b=-[T_{\mu\nu}n^\mu e^\nu{}_b]^P_C.
   \]
8. Separate parent flux, child flux, surface energy, pressure work, radiation, and nonlocalizable gravitational quantities.
9. Derive \(dT/d\tau\), \(dt_C/d\tau\), and \(dt_C/dT\), including coordinate domains and a horizon-regular parent chart.
10. Classify every energy as local, surface-local, quasilocal, asymptotic/global, coordinate-dependent, or undefined.
11. Evaluate null, weak, dominant, and strong surface energy conditions.

No standard spherical-shell formula may be imported to the child side without derivation because \(\chi\) is not an areal-radius coordinate. Never select orientation after viewing physical acceptability.

## Gates

- **G0:** prerequisite audit.
- **G1:** convention consistency.
- **G2:** induced-metric match.
- **G3:** normal orthogonality and normalization.
- **G4:** complete extrinsic-curvature derivation.
- **G5:** full Israel residual.
- **G6:** independently evaluated surface conservation.
- **G7:** time relations and coordinate domains.
- **G8:** J0-A through J0-E classification.

## Directory structure

    parent-child-j0/
    ├── README.md
    ├── CITATIONS.md
    ├── pyproject.toml
    ├── environment-lock.txt
    ├── bootstrap.sh
    ├── verify.sh
    ├── config/
    │   ├── conventions.yaml
    │   ├── embedding_c0.yaml
    │   └── embedding_c1.yaml
    ├── docs/
    │   ├── MODEL_DECLARATION.md
    │   ├── EMBEDDINGS.md
    │   ├── SIGN_CONVENTIONS.md
    │   ├── CONSERVATION_LEDGER.md
    │   ├── TIME_MAP.md
    │   ├── ENERGY_CLASSIFICATION.md
    │   └── LIMITS_AND_FAILURES.md
    ├── symbolic/
    │   ├── parent_geometry.py
    │   ├── child_geometry.py
    │   ├── induced_metrics.py
    │   ├── normals.py
    │   ├── extrinsic_curvature.py
    │   ├── israel_surface.py
    │   ├── conservation.py
    │   ├── time_relations.py
    │   └── generated/
    ├── src/parent_child_j0/
    │   ├── __init__.py
    │   ├── conventions.py
    │   ├── embeddings.py
    │   ├── diagnostics.py
    │   └── run_gates.py
    ├── tests/
    │   ├── test_dimensions.py
    │   ├── test_induced_metric_match.py
    │   ├── test_normal_orthogonality.py
    │   ├── test_normal_normalization.py
    │   ├── test_extrinsic_curvature.py
    │   ├── test_israel_residual.py
    │   ├── test_surface_conservation.py
    │   ├── test_orientation_transform.py
    │   ├── test_horizon_regular_chart.py
    │   └── test_known_shell_limit.py
    ├── outputs/
    │   ├── gate_status.json
    │   ├── equation_manifest.json
    │   ├── branch_comparison.csv
    │   ├── symbolic/
    │   ├── tables/
    │   └── figures/
    ├── logs/
    │   ├── symbolic.log
    │   ├── tests.log
    │   └── gates.log
    └── results/
        ├── PREREQUISITE_AUDIT.md
        ├── RESULTS.md
        ├── FAILURE_REGISTER.md
        └── ARBITER_PACKET.md

## Machine-readable outputs

The equation manifest must record every equation, side, embedding, convention, variable, unit, derivation, source, and status.

The gate ledger must record G0–G8 evidence, residuals, assumptions, and failure scope.

The branch comparison CSV must include embedding, chart, normal signs, timelike domain, surface density and pressure signs, energy-condition results, divergences, and closure class.

## Required Arbiter packet

Lead with classification, embeddings, orientation, \(\sigma\), \(p_s\), energy conditions, conservation residual, time domains, C0/C1 comparison, J1 implications, and unresolved choices.

## Prohibited claims

TEST 002 cannot establish an Einstein–Cartan bounce, child-universe existence, physical mass transfer, time compression, halo projection, CMB generation, bounce stability, or viability beyond the tested embeddings.

## Stop conditions

Stop if prerequisites fail, the shell changes causal character without declared handling, conventions cannot be reconciled, inadmissible distributions appear, a moving boundary needs an unfixed material law, or orientation is selected after seeing acceptability.

## Handoff

Build symbolically first. Do not run a bounce trajectory or broad parameter scan. Preserve every orientation and embedding branch. Return the complete parent-child-j0 directory with results/ARBITER_PACKET.md as the entry point.
