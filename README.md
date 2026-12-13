# Hodge-Jacobi Topology Special Series Vol. IV - Lean 4.36.0 Formal Verification Archive

Mathlib-free Lean 4.36.0 / Lake 5.0 (`HodgeVol4` + `HodgeVol4Audit`) 100% standalone formal verification archive for *Hodge--Jacobi Topology Special Series --- Volume IV: Mirror Quintic and Bicubic Picard--Fuchs Periods in D106, Rational Instanton Expansions, Griffiths Transversality, Exact Sp(4,Z) Monodromy, and the 2026 Topological Grand Capstone* (`v1.6-Quad-Synced-Final`):

* **Preprint DOI (Live):** https://doi.org/10.5281/zenodo.25120328
* **Companion Software DOI (Live):** https://doi.org/10.5281/zenodo.25153342
* **Upstream Live Lean Anchors:** Hodge Vol. III https://doi.org/10.5281/zenodo.25123807 (157/157, Preprint `10.5281/zenodo.25086153`, SW `10.5281/zenodo.25120497`) | Hodge Vol. II https://doi.org/10.5281/zenodo.25094684 (84/84, Preprint `10.5281/zenodo.25043019`, SW `10.5281/zenodo.25085865`) | Hodge Vol. I https://doi.org/10.5281/zenodo.25046523 (50/50, Preprint `10.5281/zenodo.25005179`, SW `10.5281/zenodo.25042701`) | TriBody Vol. IV https://doi.org/10.5281/zenodo.25009624 (66/66; Vols. I--IV: 249/249) | Foundry Anchor (`QdVol7Core`) https://doi.org/10.5281/zenodo.24883898 (95/95; Core + QD Vols. I--VII: 562/562)
* **Archive Role:** 100% standalone single-file Lean 4.36.0 verification repository (zero Mathlib, zero cross-volume dependencies, and zero theorem overlap with `QdVol7Core`, `TriBodyVol1..4`, `HodgeVol1`, `HodgeVol2`, or `HodgeVol3`)
* **Kernel Audit:** Audited via `lake exe hodge_vol4_audit` (`74/74 KERNEL_ONLY` theorems in `generated/proof-manifest.json`, `0 sorry`, `0 Classical.choice`, `0 SAT_LRAT_CERT`, `0 native_decide`, verified via `lake env leanchecker -v HodgeVol4`)

## Core Paper Contracts (Appendix B Blueprint & Monograph Gates)

* `HodgeVol4.quintic_and_bicubic_frobenius_pos_steps` (`IVV-HODGE-V4-01`, Theorem 2.1 & Proposition 2.4)
* `HodgeVol4.general_prepotential_griffiths` (`IVV-HODGE-V4-03`, Theorem 4.1)
* `HodgeVol4.mirror_quintic_monodromy_exact` (`IVV-HODGE-V4-04`, Theorems 5.1 & 5.2)
* `HodgeVol4.bicubic_doran_morgan_monodromy_exact` (`IVV-HODGE-V4-04`, Theorem 5.2)
* `HodgeVol4.instanton_gw_and_flux_tadpole_exact` (`IVV-HODGE-V4-02` & `IVV-HODGE-V4-04`, Theorem 3.1, Corollary 3.2 & Proposition 6.2)
* `HodgeVol4.bds_v11_kyp_minors_from_matrices` (`IVV-HODGE-V4-05`, Proposition 7.2)
* `HodgeVol4.cross_series_2026_foundry_and_euler_audit` (`IVV-HODGE-V4-05`, Theorem 6.1 & Table 1.1)
* `HodgeVol4.ivv_hodge_v4_01_gate` .. `HodgeVol4.ivv_hodge_v4_05_gate` & `HodgeVol4.grand_capstone_v4_master_closure` (Table 8.1 Master Gates)

## Formalized Architecture (`HodgeVol4.lean` + `HodgeVol4Audit`)

* **Picard--Fuchs, D106 Knuth--Dekker & Stirling Conditioning (`IVV-HODGE-V4-01`, Sec. 2):** Universal quintic and Doran--Morgan bicubic Frobenius multiplier positivity, exact `c_0..c_6` (quintic) and `b_0..b_5` (bicubic) step recurrences with zero-remainder divisibility, universal fourth-order `theta`-polynomial and Stirling second-kind spatial equivalences (`theta^4 = D1 + 7 D2 + 6 D3 + D4` and bicubic `L_PF^[3,3]`), near-conifold IEEE `Float64` mantissa `< 2^53` and `3125^88 < 1.8e308 < 3125^89` overflow bounds, and universal Knuth `twoSum` + Dekker--Veltkamp `C = 2^27 + 1` error-free identities with `> 16`-decade precision separation (`2^53 < 10^16 < 2^54`, `10^34 < 2^116`).
* **Exact Rational `Q[[z]]` Mirror Maps & Genus-0 GW Cascades (`IVV-HODGE-V4-02`, Sec. 3):** Constructive axiom-clean rational arithmetic (`QPair`, `PS5`), exact harmonic logarithmic coefficients `d_1..d_4` (quintic) and `d_1..d_3` (bicubic), full series reversion `q(z)`, two-sided Lagrange inversion `q(z(q)) = q` and `z(q(z)) = z`, Yukawa couplings `K_ttt(q)`, Mobius multi-covering reconstruction, quintic `N_1..N_4 = (2875, 609250, 317206375, 242467530000)`, and bicubic `N_1..N_3 = (1053, 52812, 6424326)` matching `Gr(2,6)` Schubert calculus.
* **Griffiths Transversality, Special Kahler & `T_inf^50` Orbits (`IVV-HODGE-V4-03`, Sec. 4):** `Mat4` symplectic closure (`sp4_mul_closed`, `sp4_pow_closed`), general and `Sp(4,Z)`-transported Griffiths transversality, universal `Z[t]`-shift covariance and direct Griffiths flags for K-theory integral periods (`quinticIntPeriod12`, `bicubicIntPeriod4`), universal Special Kahler identity under arbitrary quadratic/linear shifts (`b t^2 + c t`), `T_inf` invariance, `y > 0` positivity, Ricci identity `R_ttbar = -(2/3) g_ttbar` (`y = 7/4, 2`), and exact `m = 50` MUM orbits `T_inf^50` (`max|M| = 103875`) and `(T_inf_int)^50`.
* **Exact `Sp(4,Z)` Monodromy, Thin Orbifold & Bicubic Group (`IVV-HODGE-V4-04`, Sec. 5):** Exact inverses, Picard--Lefschetz conifold transvection `(T_1 - I)^2 = 0`, explicit `N^2, N^3, (N^[3,3])^3 = -9 E_20`, Figure 5.1 `2^26` precision cliff (`max|W^10| < 2^26 < max|W^11|`, `max|W^12| = 1250780040`), quintic `Z/5Z` orbifold closure `(T_inf_int * T_1)^5 = I_4`, `W_int` Cayley--Hamilton quartic and trace-eigenvalue reduction, bicubic `Z/3Z` logarithmic Jordan block `((T33_inf * T_1)^3 - I_4)^2 = 0`, universal `2x2` lower-block symplectic criterion, and universal arbitrary-word D3-flux invariance.
* **2026 Cross-Series Triad & 2027 `BDS-V11` KYP Bridge (`IVV-HODGE-V4-05`, Secs. 1, 6, 7):** Unified 1,102/1,102 live Foundry balance (`562 + 249 + 50 + 84 + 157 = 1102`) + Euler characteristic audit, frozen IAU 2024 `L_TCL = 64839/10^14` (`+1750653/31250 us/day`) and Sagnac (`-132023521/1000 ps`), TriBody Vol. IV doubled symplectic Tao map `T_C(c,s)` (universal `c^2+s^2=r^2` and `(3/5, 4/5)` witness with `det(5 T_C) = 625`), universal Hopf bundle `S^3 -> S^2 -> RP^3` (`J_B = 0`, `S^1`-invariance, `||pi_Hopf(u)||^2 = ||u||^4`) + Cayley `SO(3)` Rodrigues norm preservation, QD Vol. VII 4D `SU(2)` `*_4` self-dual/anti-self-dual orthogonality + `Sr-87` margin (`1091 < 352100`) + K3 signature `-16`, and 2027 `BDS-V11` KYP principal minors `(-5, 34, -360, 2304 = 48^2)` with explicit sum-of-squares strict negative definiteness (`forall v != 0, v^T M4 v < 0`).
* **`HodgeVol4Audit` (`hodge_vol4_audit`):** Lake executable auditing all 74 `HodgeVol4.*` theorems via `Lean.collectAxioms` into `generated/proof-manifest.json`.

## Formal Scope (Strict Scope Boundary & Governance)

* **Governance (`ZERO_PRIZE_OR_CLAY_INSTITUTE_AFFILIATION`):** Strictly finite-truncation Picard--Fuchs recurrences, exact rational `Q[[z]]` series reversions, algebraic period flags, and arbitrary-precision integer/rational `Sp(4,Z)` / `Sp(4,Q)` matrix groups; zero Millennium Problem or Clay Mathematics Institute claims.
* **Proven in Mathlib-Free Lean 4.36.0 (`KERNEL_ONLY`):** All 74 audited algebraic, Frobenius, mirror-map, Griffiths, Special Kahler, `Sp(4,Z)`, cross-series triad, and 2027 KYP theorems recorded in `generated/proof-manifest.json`.
* **Outside Lean Scope (Verified Classically & Numerically):** Floating-point Knuth--Dekker `D106` vs `Float64` residual evaluations (`w_0(10^-5)`, Stirling `z = 2e-4`, near-conifold `z = 2.5e-4`, bicubic `z = 1e-4`, and `m = 50` orbit evaluations in `verify_hodge_vol4.py`, Preprint DOI `10.5281/zenodo.25120328`, Live Software DOI `10.5281/zenodo.25153342`).
* **Post-Capstone Programs:** Applied Hodge Vols. I--IV (`AppliedHodgeVol1..4.*`) and 2027 staged pillar federation (`BDS-V11`; `ZERO_2027_DOIS`).

## Build & Verify

```bash
lake build && lake exe hodge_vol4_audit && lake env leanchecker -v HodgeVol4
sha256sum -c SHA256SUMS
```
# HODGE-SPECIAL-VOL-IV-PICARD-FUCHS-MONODROMY-Lean_Formalization
