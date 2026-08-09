# TEST 004 — S1 Initial-Data Compatibility

## Purpose

Determine analytically whether a constant-proper-time spacelike hypersurface can join an
interior Schwarzschild Kantowski–Sachs vacuum region to the declared unpolarized
Einstein–Cartan effective spin fluid without an impulsive layer.

This test evaluates local initial-data compatibility only. It cannot establish a bounce,
child-universe formation, global extension, time reversal, mass transfer, or stability.

## Governing data

Use

\[
ds^2=-dt^2+A(t)^2d\chi^2+B(t)^2d\Omega^2,
\]

with

\[
\rho_{\rm eff}=\rho-\alpha n^2,\qquad
p_{\rm eff}=w\rho-\alpha n^2,
\]

number conservation \(\dot n+\Theta n=0\), and barotropic matter conservation
\(\dot\rho+(1+w)\Theta\rho=0\).

The Schwarzschild-interior control trajectory is

\[
B=R,\quad A=\sqrt{2M/R-1},\quad \dot R=-A,
\quad 0<R<2M.
\]

## Required calculations

1. Derive \(A,B,H_A,H_B,\Theta,s\) on the vacuum trajectory.
2. State and verify all four S1 Darmois data.
3. Evaluate the Hamiltonian and momentum junction constraints.
4. Prove whether \(\rho_{\rm eff}=0\) is necessary and whether it is sufficient together
   with the remaining Darmois data.
5. Evaluate the distributional conservation condition
   \(n_\mu[T^{\mu\nu}]=0\).
6. Derive \(\dot\rho_{\rm eff}\) on the critical surface.
7. Determine reachability using
   \(\rho/(\alpha n^2)\propto V^{1-w}\), including \(w<1,w=1,w>1\).
8. Identify contracting domains and the \(\Theta=0\) slice.
9. Count free initial data and constraints; reject compatibility based only on equation count
   if hidden tunable functions are needed.

## Gates

- **G0:** conventions and inherited equation provenance.
- **G1:** Schwarzschild-interior KS trajectory verified.
- **G2:** four Darmois data explicit.
- **G3:** normal Hamiltonian and momentum constraints satisfied.
- **G4:** distributional energy–momentum conservation satisfied.
- **G5:** critical-surface reachability classified by equation of state.
- **G6:** shear/expansion data and causal domain classified.
- **G7:** initial-data degree-of-freedom balance.
- **G8:** final classification.

## Outcomes

- **S1-A:** compatible local initial data exist for a nonzero parameter region.
- **S1-B:** compatible data exist only on a tuned measure-zero set.
- **S1-C:** constraints conflict; declared S1 subcase fails.
- **S1-D:** equation closure remains incomplete.

## Stop conditions

Stop before numerical evolution if the four Darmois conditions, normal stress/flux
conditions, conservation law, or initial-data balance do not close. Do not tune a surface
function after seeing the result.

## Required package

Create `parent-child-s1/` with symbolic derivations, machine-readable gate output, tests,
logs, a failure register, and `results/ARBITER_PACKET.md`.
