# TEST 008 — S1 Physical Calibration and Validity Audit

## Purpose

Determine whether the TEST 007 S1/Weyssenhoff control and its proposed areal-rescue domain
overlap a physically controlled Einstein–Cartan effective regime.

This test is an analytic provenance audit. Its numerical parameter scan must stop unless a
controlled overlap is demonstrated.

## Required relations

Restore constants or use a reversible natural-unit map preserving

\[
\kappa=8\pi G,
\qquad
\alpha=\frac{\kappa\hbar^2}{32}
\]

in \(c=1\) units. For a zero-chemical-potential ultrarelativistic thermal reference,

\[
\rho=\frac{\pi^2}{30}g_*T^4,
\qquad
n_f=\frac{3\zeta(3)}{4\pi^2}g_fT^3.
\]

At the S1 critical surface,

\[
\rho=\alpha n_f^2.
\]

## Required calculations

1. Derive \(T_c/T_{\rm Pl}\) and \(\rho_c/\rho_{\rm Pl}\) as functions of \(g_*,g_f\).
2. Evaluate a Standard Model high-temperature reference \(g_*=106.75,g_f=90\).
3. Derive the reversible map
   \[
   x=\kappa(1-w)\rho_cM^2
   \]
   to \(M/\ell_{\rm Pl}\).
4. Evaluate the TEST 007 control \(w=1/3,x=2\).
5. State conservative validity criteria separately from identities.
6. Determine whether the control lies inside a sub-Planckian temperature/density/curvature
   regime.
7. Audit whether increasing species count can create a controlled overlap.
8. Formulate the linear inhomogeneous perturbation problem.
9. Compare the sharp A_B boundary with a naive finite-thickness interpolation at the level of
   conservation.
10. Stop before a numerical \((w,x)\) scan if physical control is not established.

## Gates

- G0 constants and nondimensionalization.
- G1 thermal matter closure.
- G2 critical scale.
- G3 TEST 007 control calibration.
- G4 effective-regime overlap.
- G5 finite-thickness conservation audit.
- G6 perturbation-problem declaration.
- G7 scan authorization.

## Outcomes

- **P1:** controlled physical overlap exists; calibrated numerical map authorized.
- **P2:** overlap depends on a declared nonstandard microphysical regime; scan withheld pending
  its action/closure.
- **P3:** no controlled overlap for the declared standard thermal Weyssenhoff realization;
  that realization is disproven under those assumptions.
- **P4:** provenance remains insufficient to decide.

No conclusion may be generalized to all Einstein–Cartan, nonthermal, finite-thickness, or
quantum-gravity transition models.
