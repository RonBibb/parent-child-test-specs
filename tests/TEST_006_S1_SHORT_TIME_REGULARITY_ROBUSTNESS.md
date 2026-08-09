# TEST 006 — S1 Short-Time Regularity and Robustness

## Purpose

Determine whether the TEST 005 local volume-turning region contains a controlled short-time
route toward arresting angular contraction while curvature, spin, constraints, and a finite
shear diagnostic remain regular.

## Required model

Use the TEST 004/005 S1 data and the declared unpolarized effective spin fluid. Work about the
maximal Schwarzschild-interior slice \(R=3M/2\), where \(\Theta_0=0\), and define

\[
x=\kappa(1-w)\mu M^2,
\qquad \mu=\rho=\alpha n^2>0.
\]

## Required calculations

1. Derive Taylor coefficients for \(A,B,V,\Theta,s\) through the highest reliable symbolic order.
2. Locate candidate roots of the truncated \(\dot B\) series and require \(B>0\).
3. Report coefficient-ratio and time-scale diagnostics; do not call them rigorous remainder bounds.
4. Compute Ricci scalar, Ricci-squared, and Kretschmann scalar at the S1 surface.
5. Use a finite shear normalization at \(\Theta=0\); do not use \(s^2/\Theta^2\) there.
6. Track \(\rho_{\rm eff},p_{\rm eff}\), and the algebraic spin-interaction scalar.
7. Verify Hamiltonian, matter, and number conservation order by order where available.
8. Apply \(\pm1\%\) and \(\pm10\%\) constraint-preserving perturbations to independent child data.
9. Separate exact analytic results, truncated-series predictions, and unresolved global behavior.

## Gates

- G0 inherited conventions and provenance.
- G1 Taylor coefficients.
- G2 finite surface invariants.
- G3 candidate areal-turning root and positivity.
- G4 series-control diagnostics.
- G5 finite shear diagnostic.
- G6 constraint/conservation propagation.
- G7 perturbative robustness.
- G8 numerical-authorization decision.

## Outcome ladder

- **R1:** controlled analytic areal-turning candidate with finite diagnostics and robust open region.
- **R2:** volume reversal only; no controlled areal turning.
- **R3:** curvature/shear pathology precedes the candidate event.
- **R4:** analytic series loses discrimination while local data remain regular; bounded numerics may be authorized.
- **R5:** branch is tuned or constraint-inconsistent.

No global nonsingular-bounce claim is permitted.
