# TEST 007 — Bounded S1 Event-Driven Numerical Continuation

## Purpose

Resolve whether the exact homogeneous S1 child equations reach a positive-radius angular
turning event after the TEST 006 maximal-slice data.

## Authorized scope

- Baseline: \(M=\kappa=\alpha=1\), \(w=1/3\), \(x=2\), hence \(\mu=3\).
- Proper-time interval: \(0\le t\le M\).
- Constraint-preserving \(\pm1\%\) and \(\pm10\%\) deterministic grids in \(B,H_B,\mu\).
- Solve the Hamiltonian constraint for \(H_A\) at every initial point.
- No source, particle production, damping, or fitted correction may be added.

## Exact ODE system

\[
\dot A=H_AA,\qquad \dot B=H_BB,
\]

\[
\dot\rho=-(1+w)\Theta\rho,qquad
\dot n=-\Theta n,
\]

\[
\rho_{\rm eff}=\rho-\alpha n^2,qquad
p_{\rm eff}=w\rho-\alpha n^2,
\]

with both independent Kantowski–Sachs spatial equations solved for \(\dot H_A,\dot H_B\).

## Events and monitors

Stop at the first of:

1. \(H_B=0\) with positive crossing and \(B>0\) — candidate areal minimum;
2. \(B\le10^{-6}M\);
3. Kretschmann scalar exceeding 100 times its initial value;
4. normalized Hamiltonian residual exceeding \(10^{-8}\);
5. \(t=M\).

Monitor \(A,B,H_A,H_B,\Theta,s,\rho_{\rm eff},p_{\rm eff}\), finite normalized shear,
Ricci scalar, Ricci-squared, Kretschmann, number conservation, and effective conservation.

## Gates

- G0 exact equation and unit declaration.
- G1 initial Hamiltonian closure.
- G2 baseline event classification.
- G3 invariant and residual control through the event.
- G4 \(\pm1\%\) grid.
- G5 \(\pm10\%\) grid.
- G6 solver convergence under tighter tolerances and smaller maximum step.
- G7 scoped scientific classification.

## Outcomes

- **N1:** positive-radius angular turning occurs robustly before another stop event.
- **N2:** volume expansion occurs but no angular turning within the authorized interval.
- **N3:** curvature, shear, angular collapse, or constraint failure occurs first.
- **N4:** bounded interval is inconclusive.

Even N1 is only a local homogeneous areal bounce, not a global nonsingular cosmology.
