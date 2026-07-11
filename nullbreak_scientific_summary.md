# NULLBREAK — Results Summary for Expert Review

**Date:** 2026-07-11 · **Status:** internal summary of all verified results to date
**Scope:** numerical GR (Warp Factory / Octave), Casimir BEM (SCUFF-EM), QFT sanity gates (QuTiP), surrogate ML (JAX)

---

## Contents

1. Mission context and ground rules
2. Sprint 0 — reproductions as unit tests (R1, R2, R3)
3. Track decision (ADR-001)
4. T2 metric search: harness, families, objectives
5. The S3 comparison chain: gates, falsifier, final verdict
6. Mechanism decomposition of the Bobrick–Martire proposal
7. TOV shell physics: compactness bound, EOS floor mobility, anisotropy
8. Quantum inequality analysis (Ford–Roman)
9. T1 background track: Casimir sweeps and surrogate
10. Novelty assessment: what is reproduction, what is new
11. Current status, queue, and known limitations
12. References

---

## 1. Mission context and ground rules

NULLBREAK is a solo-funded computational R&D project on spacetime transport. The working goal is deliberately conservative: **find, or bound, configurations that maximize negative energy density — or metrics that avoid needing it.** Two tracks:

- **T1 (foundry):** Casimir inverse design — negative-energy engineering at the nanoscale. Solver: SCUFF-EM (BEM). Constraints: minimum feature ≥ 5 nm; materials {Au, Si, SiO₂}.
- **T2 (ignition):** metric search — energy-condition analysis of warp-class spacetimes. Solver: Warp Factory (Helmerich et al. 2024), run under GNU Octave in a container.

**Accepted ground truth, not re-litigated:** negative energy densities exist (Casimir, squeezed vacuum, dynamical Casimir) and are capped by Ford–Roman quantum inequalities (QIs). The scale gap is stated up front: parallel-plate Casimir at a 10 nm gap gives u ≈ −4.3×10⁴ J/m³ ≈ −5×10⁻¹³ kg/m³ mass-equivalent, versus the ~10²–10³ kg/m³ scale a metre-class warp wall requires — a gap of roughly 30 orders of magnitude. **That gap is the project**; nothing below claims to have closed it.

**Firewall (hardcoded project rules):** F1 — vacuum energy extraction is rejected. F2 — reactionless thrust is rejected. F3 — any QI-violating "result" is treated as a bug, never a discovery. F4 — any "portal by year X" framing is marketing, not physics. F3 is enforced as CI: every energy-condition run asserts violations are *present* where theory expects them, and any suspiciously clean result triggers an investigation rather than a claim. **As of this document, no QI-violating configuration has been claimed or observed; every T2 configuration evaluated violates NEC/WEC, as expected.**

Compute context matters for interpreting scope: everything below was produced on a 2-core, 3.7 GB RAM server. All solves are containerized and deterministic; every headline number has a diary entry, a data artifact, and (where applicable) a regression test.

## 2. Sprint 0 — reproductions as unit tests

Before any search, the three toolchains were validated against known physics. Each reproduction is a permanent CI test, not a one-off notebook.

### 2.1 R1 — SCUFF-EM vs analytic Casimir (T1 solver validation)

PEC parallel plates (2D-periodic unit cell) computed with `scuff-cas3D`, compared to the exact result u = −π²ħc/720d⁴.

- **Result: 2.7% agreement** (tolerance 5%), convergence-studied in Brillouin-zone quadrature order, mesh density, and imaginary-frequency quadrature (fixed 10-node Gauss–Legendre over ξ, replacing SCUFF's slow adaptive integrator).
- Cost: ~6.5 min (386 s) per evaluation for the *cheapest possible* geometry — this number drives ADR-001 (§3).
- Non-obvious calibrations pinned empirically and recorded: scuff-cas3D reports energy **per unit cell**, not per area (contra its docs); PEC scale invariance (u·d⁴ = const) is exploited to run at a meshable d = 1 µm and rescale to 10 nm by 1/d⁴; material dispersion functions take ω in rad/s while CLI frequency options take SCUFF units (3×10¹⁴ rad/s) — a trap that silently makes metals transparent and cost one 10-run batch before an in-flight sanity gate caught it.

### 2.2 R2 — QuTiP squeezed vacuum (QI ground truth; both tracks' CI gate)

Squeezed vacuum S(r)|0⟩ in QuTiP 5.3.0; 11 tests, all passing (5.3 s).

- Instantaneous energy density ε(t) = (cosh 2r − 1) − sinh 2r · cos(2ωt − θ) (units ω/2V) exhibits **negative-energy windows** for all tested r ∈ {0.1 … 2.0}.
- Minimum matches the textbook ε_min = e^(−2r) − 1 within 2% for r ≤ 1.0 (5% at r = 1.5); ε_min → −1 monotonically but never reaches it — the QI bound in its simplest single-mode form.
- Cycle-averaged energy is strictly positive at every r: negative energy is borrowed, and repaid with interest. This test is the permanent operational statement of F3.

### 2.3 R3 — Warp Factory (T2 solver validation)

Two metrics solved through the full Warp Factory pipeline (metric → Einstein tensor → SI stress-energy → pointwise energy conditions) under Octave 8.4 in a pinned container (WarpFactory commit 03b10cb, Octave shim layer).

**Alcubierre (1994) — quantitative anchor.** With lapse α = 1, the Eulerian energy density has the closed form ρ = −(c⁴/8πG)·(v²(y²+z²)/4r²)·(f′(r))². Warp Factory's T⁰⁰ matches this analytic map to **1.35% (L2, Ns=45, box 20 m)**, converging from 9.2% at Ns=25; the peak value agrees to 2.5% (−1.174×10⁴² vs −1.204×10⁴² J/m³ at v = 2); the most-negative cell sits at r = 4.92 for R = 5 — negative energy localized in the bubble wall as required.[^slice]

**Lentz (2021) — contested positive-energy claim.** Lentz's soliton, solved through the same pipeline, **violates NEC and WEC** (NEC min −1.6×10⁴⁴ at Ns=25 → −2.6×10⁴⁴ at Ns=41), with T⁰⁰ of both signs and net negative integrated energy. This reproduces Helmerich et al. 2024 (arXiv:2404.03095), contra Lentz's positive-energy claim. Critically for everything downstream: the Lentz shift template is **piecewise-constant**, so its finite-difference derivatives spike at region boundaries — the violation *magnitude does not converge* under refinement (it grows); only the presence and sign of the violation are robust. Tests assert persistence, not magnitude.

[^slice]: All static solves use a single time slice (gridSize(1)=1): Warp Factory's finite-difference stencil returns zero derivatives on axes with <5 samples, so time derivatives vanish and the solver returns exactly the static Hamiltonian-constraint energy density — the quantity Alcubierre wrote in closed form. This also sidesteps a genuine metres-vs-seconds unit trap in the time coordinate. Time-dependent solves (§5) pin that convention explicitly.

## 3. Track decision (ADR-001)

With both solvers validated, measured evaluation cost decided the emphasis:

| | T1 (SCUFF-EM) | T2 (Warp Factory) |
|---|---|---|
| Solver validated | 2.7% vs analytic | 1.35% L2 vs analytic |
| Measured cost/eval | 386 s (floor; realistic geometries ≫, RAM-blocked) | ~6–15 s at search grids |
| 10³-eval CMA-ES search | weeks–months, infeasible on 2 cores/3.7 GB | hours–days, feasible |
| Near-term deliverable | frontier **bound** + surrogate seed data | metric **search** |

**Decision (Filip, 2026-07-10): T2 primary (~80%), T1 background (~20%).** T1's honest near-term ceiling is also physics: even the best static Casimir at the 5 nm feature floor (u ≈ −6.9×10⁵ J/m³ ≈ −7.7×10⁻¹² kg/m³) leaves ~29–30 orders of magnitude; geometry optimization buys factors, not orders. T1 background work therefore targets a surrogate + frontier-bounding note, squarely inside the "or bound" clause.

## 4. T2 metric search: harness, families, objectives

### 4.1 Harness

`ignition/search.py`: seeded CMA-ES over metric-family parameters at a **fixed transport specification** (v = 0.1c, Ns = 25, box 30 m) so the optimizer must trade wall shape rather than turn the warp off. Cached stock-Lentz baseline; JSONL logging; ~6 s/eval. All family templates carry **anchor tests** (a parameter setting that reproduces a stock metric bit-identically or to <1%), so template bugs cannot masquerade as physics.

### 4.2 Families implemented

- `gen_alcubierre` — Alcubierre with flat-top/asymmetric wall (4 params; 0.5% anchor to stock).
- `warp_shell` — Bobrick–Martire-class shell geometry **without** TOV structure (deliberately: isolates geometry from hydrostatics).
- `lentz_smoothed` — stock Lentz + Gaussian smoothing + stretch (s=0 bit-identical to stock). Smoothing alone cuts the discretized NEC violation >13× — direct confirmation that stock Lentz's violation magnitude is dominated by finite-difference spikes at template edges (§2.3).
- `warp_shell_tov` — Warp Factory's native TOV constant-density shell (unlocked under Octave via a `smooth.m` shim).
- `modified_time` — Alcubierre + free interior lapse (isolates the Bobrick–Martire "interior time dilation" knob; A=1 anchor bit-identical).
- `natario` — zero-expansion drive (Natário 2002), zero-expansion anchor as permanent CI.
- `warp_shell_poly` — TOV shell with causal polytropic EOS P = Kρ^Γ (§7.2).
- `warp_shell_aniso` — anisotropic-pressure TOV shell, Bowers–Liang-type P_t = P_r(1+λ) (§7.4).

### 4.3 Three objectives, and why that matters

1. **Raw violation:** log10(1+|NEC_min|) + log10(1+|WEC_min|) + log10(1+|∫negE|). Size-neutral — a bubble carrying nothing can win.
2. **Utility:** violation / transported volume, where transported volume counts **signed** co-moving cells (g₀₁ ≤ −0.95v; the unsigned version overcounted Lentz's counter-moving rear lobe by 44%). Zero transport → penalty.
3. **Intensity:** log-violation − 2·log-volume — rebalances so violation-*magnitude* mechanisms (TOV mass, EOS) are visible to the optimizer (under utility the −47% TOV mass effect was ~0.28 log units inside a ~125-point score: invisible).

**Headline finding of the search program: the ranking of metric families is objective-dependent, and verdicts cross in 4 of 5 family-vs-baseline pairs.** Per m³ of payload, stock Lentz beats every Alcubierre variant (0/3 seeds, confirmed on common grids at two resolutions); only a stretched, lightly-smoothed Lentz variant beats stock on utility — while *losing* to it on raw violation at Ns=33. The one non-crossing family is Natário: it loses on both measures (eliminating expansion relocates the violation into shear and a compact core; it does not reduce it). "Which warp metric is best" is therefore not a well-posed question without an operational objective — treated as a primary, citable result.

### 4.4 Search results (leaderboard, seed-aggregated)

Raw-violation objective (common grid, box 30, Ns=25; S3 column = strictly below stock Lentz at both Ns=25 and 33 on one shared grid):

| Family | Best score | NEC min (J/m³) | Below Lentz (both Ns)? | Margin (log10) |
|---|---|---|---|---|
| lentz_smoothed | 121.42 | −7.43×10³⁹ | yes | +4.91 |
| gen_alcubierre | 121.60 | −6.80×10³⁹ | yes | +4.81 |
| warp_shell (no TOV) | 123.48 | −4.52×10⁴⁰ | yes | +2.40 |
| **lentz (stock, baseline)** | 126.69 | −6.35×10⁴¹ | — | — |

Utility objective (lower = better; multi-seed):

| Family | Evals×seeds | Best | CV across seeds |
|---|---|---|---|
| lentz_smoothed | 150×5 | 0.02607 | 0.0% (5/5 seeds → one optimum) |
| **lentz (stock)** | — | 0.04118 | — |
| warp_shell_tov | 30×5 | 0.04730 | 4.0% |
| modified_time | 40×1 | 0.05141 | — |
| gen_alcubierre | 40×3 | 0.05338 | 2.9% |
| natario | 40×1 | 0.07265 | — |

Intensity objective:

| Family | Best | NEC min (J/m³) |
|---|---|---|
| warp_shell_poly (Γ=1.84) | 73.72 | −2.96×10⁴⁰ |
| warp_shell_tov | 74.73 | −6.11×10⁴⁰ |
| **lentz (stock)** | 76.63 | −6.35×10⁴¹ |

An early 40-eval lentz_smoothed CV of 37% was diagnosed as a budget artifact: at 150 evals all 5 seeds converge to the same optimum (CV 0.02%). **Every entry in every table violates NEC/WEC (all minima strictly negative); these are grid-level statements at v = 0.1, not continuum claims.**

## 5. The S3 comparison chain: gates, falsifier, final verdict

Project success criterion S3 ("a family strictly below the Lentz baseline") was subjected to an escalating verification chain. This section is the project's most instructive result and is reported in full, including the failure.

**Ruling on the measure (Filip, 2026-07-10):** utility (violation per m³ of payload) is the accepted S3 measure — raw-violation S3 explicitly does *not* hold robustly (fails at Ns=33), and the documents say so.

**Candidate:** the lentz_smoothed utility optimum (scale 5, smooth ≈ 0.42, aspect 1.8) vs stock Lentz. Gates passed, in order:

1. **Seed convergence:** 5/5 independent CMA-ES seeds (150 evals) → same optimum, CV 0.02%.
2. **Two-resolution common-grid S3:** margin positive at Ns=25 and 33.
3. **Time-dependent solve:** with the time-step convention pinned from WF source, T⁰⁰ is bit-identical static↔live (the constraint equation — now a free CI correctness check, agreement to 8.75×10⁻¹⁶); the utility margin is unchanged (+0.01499 static = +0.01499 live).
4. **Velocity scan:** margin +0.01486/+0.01499/+0.01511 at v = 0.05/0.1/0.2 (±0.8%); payload volumes exactly v-invariant; a from-scratch re-optimization at v=0.2 recovers the v=0.1 optimum — the result is v-universal over a 4× subluminal range.
5. **Continuum extrapolation (box 30):** margin positive at all 8 resolutions Ns ∈ {25…81}; best-model (a/Ns²+c, AICc) extrapolation m(∞) = +0.0068, 95% CI [+0.0024, +0.0112]. Then, rigorously: **offset-averaged continuum** (4 sub-cell grid offsets × 6 resolutions, 64 paired solves, 32/32 margins positive): c = +0.0077, residual-scaled 95% CI [+0.0048, +0.0106] (a χ²/dof = 28 validity check caught the naive weighted CI as overconfident).

**Then the domain-clipping falsifier fired.** A boundary audit found every Lentz-family configuration at scale 5 clipped on the 30 m box (|g₀₁| ~ 2v at the domain faces; the champion more clipped than stock). On an unclipped 45 m box the verdict *direction* survived at matched dx (+0.0101/+0.0030) but the magnitude shrank up to 4.5× — part of the box-30 margin was boundary artifact. The full rigorous chain was therefore re-run on box 45:

- Phase A — re-search on box 45 (3 seeds × 150 evals): winner utility 0.02157 at scale 5.0, smooth 0.421, aspect capped 1.50.
- Phase B — boundary audit: |g₀₁|/v = 1.98 at the faces. **Still not clean** — the template extent exactly fills the half-width; the family is not boundary-clean at scale 5 on any affordable domain.
- Phase C — offset-averaged continuum on box 45: Ns=37: +0.00798±0.00122; Ns=49: −0.00017±0.00150; Ns=61: +0.00083±0.00048; Ns=73: +0.00198±0.00031. Extrapolation: **c = +0.00038, 95% CI [−0.00758, +0.00834] — the verdict does not survive the unclipped continuum limit.**

**Final S3 status, stated precisely:** "optimized-smoothed-Lentz beats stock Lentz per m³ of payload" is a **domain-qualified protocol result** (box-30 protocol, all five gates green) that **failed its pre-registered continuum test on the unclipped domain**. There is a small consistent trend at the finest unclipped resolution (Ns=73: +0.0019±0.0003, ~10× below the box-30 certification), which is reported as an unestablished trend, not a claim. The paper (complete, staged for release) frames this as a **cautionary case study**: five verification gates passed and the magnitude was still wrong; only the domain falsifier caught it. For an expert reader, this is the project demonstrating that its verification methodology has teeth.

## 6. Mechanism decomposition of the Bobrick–Martire proposal

Bobrick & Martire 2021 (CQG **38** 105009) argue warp-shell energy requirements can be reduced by shell mass/pressure structure and interior time dilation. The family set above lets these knobs be isolated numerically — to our knowledge the first explicit decomposition:

- **Interior lapse (time dilation) alone: strictly worsens NEC.** The `modified_time` family (free interior lapse, bit-identical stock anchor at A=1) is convex in A with the minimum exactly at A=1; a 40-eval search collapsed to A=1.02 as predicted.
- **Shell mass without TOV structure: worsens NEC** (the no-TOV `warp_shell` family shows mass monotonically increasing violation).
- **Shell mass with self-consistent TOV pressure: helps.** Warp Factory's native TOV constant-density shell shows shell mass **monotonically reducing peak NEC violation, −47% over M = 10²⁵→2×10²⁷ kg** — the Bobrick–Martire mechanism, with the sign flipped relative to the pressureless approximation.

**Conclusion: the BM benefit lives in TOV mass/pressure structure, not in interior time dilation.** Corollary found along the way: Warp Factory's own `metricGet_ModifiedTime` contains three bugs (container-verified repros, minimal per-bug diffs and a combined patch prepared for upstream; the fatal one masks the two silent ones, and all are invisible on cubic demo grids).

## 7. TOV shell physics: compactness bound, EOS floor mobility, anisotropy

With the TOV mass mechanism identified, ADR-003 asked the quantitative question: *how far can positive-mass shell structure push the exotic requirement down?*

### 7.1 The constant-density route is bounded (D3)

TOV shell at fixed geometry (R1 = 6 m, thickness 5 m), mass swept so inner compactness rsf = 2GM/R1c² runs 0.10 → 0.88 (≈ Buchdahl 8/9):

| rsf | M (kg) | NEC peak (J/m³) | ∫negE (J) |
|---|---|---|---|
| 0.10 | 4.0×10²⁶ | −9.99×10⁴⁰ | −0.98×10⁴³ |
| 0.35 | 1.4×10²⁷ | −8.25×10⁴⁰ | −4.50×10⁴³ |
| 0.65 | 2.6×10²⁷ | −6.87×10⁴⁰ | −12.5×10⁴³ |
| 0.88 | 3.6×10²⁷ | −6.32×10⁴⁰ | −26.2×10⁴³ |

The peak violation **saturates** (37% total reduction; the last compactness step buys 2.5–3.3%; extrapolated floor ≈ −6.2×10⁴⁰ at this geometry) — it does not approach zero at the Buchdahl limit. Meanwhile integrated negative energy **grows 27×**: compactness is a peak-vs-total trade. Robustness: Ns 21→25 shifts both curve ends uniformly (+6.5%/+5.7%, shape intact); a different geometry (R1=4.5) moves the floor's value but not its existence.[^d3scope]

[^d3scope]: Spot-check robustness only; the full curve has not had the offset/continuum treatment of §5. All D3-and-later TOV results are grid-level statements at Ns=21–41, v=0.1.

### 7.2 The floor moves under EOS freedom: −38–42% at Γ ≈ 1.7

Replacing constant density with a causal polytrope P = Kρ^Γ at the rsf = 0.8 point (fixed M, R1, R2; only the EOS varies):

| Γ | ∞ (const) | 5 | 3 | 2 | **1.7** | 1.333 |
|---|---|---|---|---|---|---|
| NEC peak (×10⁴⁰ J/m³) | −6.49 | −6.06 | −5.66 | −4.76 | **−4.01** | −7.94 |
| vs constant density | — | −7% | −13% | −27% | **−38%** | +22% (cliff) |

- **Both metrics improve together** — peak −38%, integrated negative energy −43% — the first knob found with no peak-vs-total trade.
- Anchored (Γ=8, stiffest causal, reproduces the native constant-density point to 4.1%), causality-capped, boundary-clean by construction (shift ≡ 0 at the faces — the §5 falsifier cannot fire on this family). Γ < 1.5 at high compactness is finite-difference-limited and excluded from claims.
- **Third-resolution insurance:** exact paired re-evaluation at Ns = 21/25/41 gives peak-NEC reduction **38.2% / 42.0% / 38.3%**; the ∫negE co-improvement tightens 43% → 58% → 65%. Caveat carried explicitly: absolute magnitudes drift at Ns=41 (poly +18%, const +11% from Ns=25) — **the robust claim is the paired ratio, not the absolute floor value.**

Reframing of §7.1: the constant-density "saturation" was a property of the acausal Γ→∞ idealization. Constant density is the *worst* causal polytrope in this range; softening to Γ ≈ 1.7 buys 38–42%.

### 7.3 The Γ–compactness ridge

25-point grid (Γ ∈ 1.6–3.0 × rsf ∈ 0.35–0.88, masses bit-paired to the §7.1 rows; 37/37 evaluations clean, anchor exact):

- **Optimal Γ rises with compactness:** ≲1.6 (edge-pinned, resolution-stable) at rsf ≤ 0.65 → ≈1.7 at rsf 0.8–0.88. Apparent Γ=1.6 wins at high rsf are finite-difference drift (+14–34% Ns 21→25); the ordering flips at Ns=25 and an Ns=33 tiebreak confirms Γ=1.7 by ~13% at both high-compactness points, where Γ=1.7 is resolution-flat (+0.1%).
- **The EOS gain grows with compactness:** peak-NEC reduction −22.5% → −42% and ∫negE −37% → −45% (paired ratios, same grid) from low to high rsf. Best floor on the map: −3.67×10⁴⁰ J/m³ at (Γ=1.7, rsf=0.88) vs the constant-density −6.32×10⁴⁰.
- A CMA-ES intensity search over the 4-parameter polytrope family found best score 73.72 at M=3.52×10²⁷ kg, R1 = 8 m (bound), Rthick = 6.57 m, **Γ = 1.84 interior optimum** — NEC peak −2.96×10⁴⁰ J/m³, the lowest TOV-shell peak of any run. The R1-at-bound geometry was explicitly checked against the §5 failure mode: a box-45 matched-dx re-evaluation moves the peak NEC by −0.26% (not boundary-inflated). The *integrated* negative energy **is** domain-flavored (−6.0×10⁴³ on box-45 vs −1.14×10⁴⁴ on box-30) — peaks are quoted, integrals are not.

### 7.4 Pressure anisotropy: the first EOS lever with a trade

Bowers–Liang-type anisotropic TOV shell, P_t = P_r(1+λ), with the radial TOV equation gaining the +2λP_r/r term (exactly zero at λ=0; λ=0 reproduces the polytrope family **bit-identically** — max tensor deviation 0.0, a CI test). λ swept over {0, 0.5, 1, 2, 5} at fixed (M, R1, R2, Γ=1.7), Ns=17:

- The mechanism works as designed: peak radial pressure falls 5.7×.
- **Peak T⁰⁰ improves −40% up to λ=2, then reverses at λ=5.** SEC/DEC improve ~5%. NEC/WEC minima slightly **worsen** (+5.4% at λ=5; the null contraction is momentum-dominated). Integrated negative energy grows monotonically (+28%).
- The source fluid itself stays physical at every point (this was a design requirement — otherwise anisotropy just smuggles exotic matter into the shell): P_t/ρc² ≤ 0.059, causal sound speed, no 2m crossing (max 2GM/rc² = 0.287, *decreasing* in λ).

Unlike Γ-softening (which improved peak and total together), anisotropy is a **peak-vs-total trade**. The joint (Γ, λ) intensity search is dispatched (§11).

**F3 statement for this entire section: every configuration evaluated violates NEC/WEC. The results move a violation floor between ~−10⁴¹ and ~−3×10⁴⁰ J/m³; they do not approach zero.**

## 8. Quantum inequality analysis (Ford–Roman)

### 8.1 The optima are QI-forbidden by 70+ orders (expected; quantified)

Both leading T2 optima were tested against the Ford–Roman bound ρ_QI(τ) = −3ħ/(32π²c³τ⁴) = −3.718×10⁻⁶² τ⁻⁴ J/m³, with sampling time τ₀ = Δ/(vc) set by the wall thickness Δ crossed at v = 0.1c (γ = 1.005, relativistic corrections negligible — the contrast with Pfenning–Ford's v ~ 1 analysis):

- lentz_smoothed champion (Δ = 0.424 m, T⁰⁰_min from a dedicated static solve): violation factor ~10⁷⁰·⁴ (robust 10⁶⁸·⁵–10⁷²·³ over τ₀/3…3τ₀). The QI-compliant wall at this density would be 1.08×10⁻¹⁸ m — the actual wall is 3.9×10¹⁷× too thick.
- gen_alcubierre optimum (Δ = 4.2 m): ~10⁷³·⁴ — *worse* despite 10× smaller peak T⁰⁰, because QI punishes crossing **duration** as τ⁴.
- Self-consistency check: any v=0.1 Alcubierre-class wall must be ≤ 0.098 Planck lengths (scaling v·√(3/π)·L_P; reproduces the Pfenning–Ford Planck-thin result at v→1).

This is Pfenning–Ford 1997 quantified on *optimized* configurations, not a discovery. Two design insights are new and load-bearing: (i) the τ⁴ duration channel runs **counter** to the violation-score gradient — thick gentle walls score better on grid violation while being more QI-forbidden; (ii) none of the search objectives price QI, so a QI-pricing objective was built (D1).

### 8.2 A withdrawn result, reported as such

QI-weighted searches (D2) initially appeared to buy ~4 orders of magnitude of QI factor via wall sharpening. **This result was withdrawn after re-derivation:** the wall-thickness proxy (FWHM of the T⁰⁰ trough) was at the grid floor — 4 of 5 configurations had measured Δ below one grid spacing, and the single resolvable comparison showed ≈ no improvement. The pre-registered kill trigger tripped; the qi search line is closed on this hardware (it needs finer grids than a 2-core box affords). The τ⁴ *analysis* of §8.1 stands. This is recorded as objective-exploit #4 in the project's exploit ledger.

## 9. T1 background track: Casimir sweeps and surrogate

### 9.1 sweep-001 (flat geometries): 20 validated rows

18 dielectric/metal rows + 2 PEC controls, **every row validated against an independent exact reference** (analytic PEC / zero-temperature Lifshitz): median deviation 2.7%, max 7.8%. Si nearly exact (0.0–0.4%); Au systematically 4–8% high (conductor-BEM bias, same direction as the PEC controls). Two incidents honestly ledgered: the material-units trap (§2.1; 10 rows purged, physics-gated relaunch) and one false-alarm theory refuted by the Lifshitz check — which then became the dataset's permanent anchor.

### 9.2 sweep-002 (corrugated): a solver limitation found, then routed around

Design work surfaced a nontrivial SCUFF-EM limitation: **its periodic Green's function returns exactly 0.0 Casimir energy for any surface non-planar along a lattice axis** — at any amplitude, mesh, lattice dimension, or material (validated six independent ways). The naive corrugated-plate sweep would have logged ~12 hours of physically meaningless zeros as data. The validated substitute: finite corrugated **ribbons** (corrugation transverse to the single periodic axis), measured as differential enhancement η = E(h)/E(0) against a same-mesh flat ribbon so edge and discretization bias cancel. Anchor: η = 1.120 at (λ/d=4, h/d=0.5), correctly between 1 and the exact proximity-force-approximation limit η_PFA = 1.212 — the beyond-PFA diffraction reduction with the right sign in the right regime (cf. Emig et al.; Rodrigues et al. 2006; Chiu et al. 2010).

Production: 35/35 runs complete, all 7 QC gates pass (gate G1 logs any exact-zero as BUG, never data). 25 corrugated + 10 flat baselines across Au/Si/SiO₂ at 50/100 nm gaps, λ/d ∈ {0.5,1,2,4}, h/d ∈ {0…1}; η ∈ [1.020, 2.480], mean 1.477; width-convergence probe 0.04%. Corrugation makes E more negative — this is the T1 enhancement lever.

### 9.3 Surrogate: interpolates, does not yet transfer

JAX MLP (32,32; 8 features; target log₁₀|E/A|) retrained on all 45 rows with a **material-transfer holdout** (train: flat + Au corrugated, n=37; holdout: Si+SiO₂ corrugated, n=8):

- **Train (interpolation): 0.89% median relative error.**
- **Holdout (material transfer): 42.79% median relative error.**

The holdout number is the headline and it is bad, deliberately reported as such: with only Au corrugated rows in training, the model has no evidence that the corrugation response η(h/d, λ/d) is material-coupled. The surrogate is not optimization-grade for material transfer. (The earlier "1.8% across 6 decades" figure from sweep-001 was interpolation and was labeled as such.) Identified levers: predict η directly against the exact Lifshitz flat reference; material-coupled corrugation features; more non-Au corrugated rows.

## 10. Novelty assessment: what is reproduction, what is new

**Reproductions (validation, no novelty claimed):** R1 Casimir vs analytic; R2 squeezed-vacuum QI phenomenology; R3 Alcubierre closed-form match; R3 Lentz NEC/WEC violation (independent confirmation of Helmerich et al. 2024); §8.1 as Pfenning–Ford 1997 applied at v = 0.1.

**New, to the best of our knowledge (grid-level numerical GR unless noted):**

1. **Objective-dependence of warp-metric rankings, quantified** — 4/5 family-vs-baseline verdict crossings across raw-violation vs per-payload measures; "best metric" is ill-posed without an operational objective.
2. **Bobrick–Martire mechanism decomposition** — interior time dilation alone strictly worsens NEC (convex, minimum at stock); the benefit is isolated to self-consistent TOV mass/pressure (−47% peak-NEC over the mass range).
3. **Constant-density TOV shells are bounded** — peak violation saturates ≈ −6.2×10⁴⁰ J/m³ approaching Buchdahl compactness (37% total reduction) while ∫negE grows 27×.
4. **The floor is EOS-mobile** — causal polytrope Γ ≈ 1.7 lowers the peak-NEC floor 38–42% below constant density *and* reduces integrated negative energy 43–65% simultaneously; three-resolution paired-ratio stability; optimal Γ rises with compactness; the EOS gain grows with compactness.
5. **Anisotropic pressure is a peak-vs-total trade** — first EOS-class lever found with opposite signs on peak T⁰⁰ (−40% at λ=2) and ∫negE (+28%), with the source fluid kept physical throughout.
6. **A verification methodology result** — five independent gates (multi-seed, two-resolution, time-dependent, velocity-scan, offset-averaged continuum) can all pass while a domain-boundary artifact inflates the margin; the domain-clipping falsifier is the gate that caught it. Likely useful to anyone doing comparative numerical-GR claims on finite boxes.
7. **Tooling/infrastructure findings:** SCUFF-EM periodic-GF exact-zero limitation for axis-aligned non-planarity (upstream note drafted); three container-verified bugs in Warp Factory's ModifiedTime builder with patches (upstream report staged); Warp Factory Octave compatibility layer.

**Explicit negative results, kept on the record:** the S3 utility claim failed its unclipped continuum test (§5); the "~4 orders from QI-aware search" claim was withdrawn as a grid-floor artifact (§8.2); the surrogate does not transfer across materials (§9.3); Natário relocates rather than reduces violation; raw-violation S3 is not robust.

**What has *not* been done:** no NEC/WEC-satisfying warp configuration has been found (none was expected); no QI-compliant macroscopic configuration exists anywhere in the search space (forbidden by ~70 orders); nothing here bears on FTL, horizons, or wormholes; the ~30-order Casimir scale gap is untouched.

## 11. Current status, queue, and known limitations

**Dispatched / queued:** joint (Γ, λ) 6-parameter intensity search on the anisotropic shell (the pre-registered question: does anisotropy move the floor below the polytrope-only bound by >10%?); QI-winner proxy re-derivation for the paper addendum. **Staged on the project lead:** Warp Factory upstream bug reports + compat-layer PRs; co-author outreach (drafted, unsent); arXiv submission of the completed methods paper (~6,400 words, 5 reproducible figures, framed per §5/§10 — no S3 headline).

**Standing limitations an expert should hold against every number above:**

- All T2 results are **finite-difference, finite-box, single-metric-theory (GR) statements** at v = 0.1c, mostly Ns = 17–41 on 30–45 m boxes; only the §5 chain received full offset-averaged continuum treatment, and it is the chain that failed. Paired *ratios* at matched grids are the robust currency; absolute violation magnitudes drift 5–20% across resolutions and are domain-flavored where noted.
- Stock-Lentz baselines are **template-edge-dominated** (non-convergent magnitude); comparisons against Lentz inherit that caveat by construction.
- QI statements are semiclassical (free scalar, flat-space sampling-function bounds applied at metre scale); they quantify infeasibility, and are not sharpened beyond Pfenning–Ford's framework.
- TOV shells are source-only generalizations at fixed shift; they are not global equilibria (inner-face imbalance inherited from Warp Factory's own construction).
- Several searches are single-seed, 40-eval sightings (marked in §4.4); multi-seed confirmation exists only where CV is quoted.
- Hardware: 2 cores / 3.7 GB RAM bounds every grid and budget choice; several open questions (qi-objective searches, full certified compactness curves) are explicitly compute-blocked, not physics-blocked.

## 12. References

- M. Alcubierre, *The warp drive: hyper-fast travel within general relativity*, Class. Quantum Grav. 11 (1994) L73.
- L. H. Ford & T. A. Roman, *Averaged energy conditions and quantum inequalities*, Phys. Rev. D 51 (1995) 4277; M. J. Pfenning & L. H. Ford, *The unphysical nature of "warp drive"*, Class. Quantum Grav. 14 (1997) 1743.
- C. Van Den Broeck, *A 'warp drive' with more reasonable total energy requirements*, Class. Quantum Grav. 16 (1999) 3973.
- J. Natário, *Warp drive with zero expansion*, Class. Quantum Grav. 19 (2002) 1157.
- E. W. Lentz, *Breaking the warp barrier: hyper-fast solitons in Einstein–Maxwell-plasma theory*, Class. Quantum Grav. 38 (2021) 075015.
- A. Bobrick & G. Martire, *Introducing physical warp drives*, Class. Quantum Grav. 38 (2021) 105009.
- C. Helmerich, J. Fuchs et al., *Analyzing warp drive spacetimes with Warp Factory*, Class. Quantum Grav. (2024); arXiv:2404.03095.
- R. L. Bowers & E. P. T. Liang, *Anisotropic spheres in general relativity*, Astrophys. J. 188 (1974) 657.
- H. A. Buchdahl, *General relativistic fluid spheres*, Phys. Rev. 116 (1959) 1027.
- J. L. Friedman, K. Schleich & D. M. Witt, *Topological censorship*, Phys. Rev. Lett. 71 (1993) 1486. K. D. Olum, *Superluminal travel requires negative energies*, Phys. Rev. Lett. 81 (1998) 3567.
- M. T. H. Reid & S. G. Johnson, *SCUFF-EM* (BEM Casimir suite); T. Emig, R. Golestanian, M. Kardar (lateral/corrugated Casimir); R. B. Rodrigues et al., Phys. Rev. Lett. 96 (2006); H.-C. Chiu et al., Phys. Rev. B 81 (2010).

---

*Prepared by the NULLBREAK working agent, 2026-07-11. All numbers trace to committed artifacts (`data/`, `diary/`, `decisions/`, `ignition/LEADERBOARD.md`) in the project repository. Configurations discussed are theoretical stress-energy requirements of prescribed metrics; no claim of buildability, FTL capability, or QI evasion is made anywhere in this document.*
