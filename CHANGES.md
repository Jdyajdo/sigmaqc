# SigmaQC — Validation Fixes (Engine v2.1)

## v2.1.1 — local persistence

- All session state (selected analyte, CV%, Bias%, active tab, chart type,
  database department filter) is now saved to `localStorage` and restored on
  app start, so settings survive app/browser restarts and PWA relaunches.
- Writes are debounced (120 ms) and flushed on `pagehide`/`visibilitychange`
  so backgrounded Android/iOS PWAs never lose the last change.
- A reset button (circular-arrow icon, top-right of the analyte selector
  card) clears saved state and returns the app to defaults without a reload.
- Storage failures (private browsing, quota) are silently ignored — the app
  keeps working in-memory exactly as before.
- Deselecting the analyte now correctly clears the selection state (the
  saved session no longer resurrects a cleared analyte).
- Service-worker cache bumped to `sigmaqc-v2.1.1`.

This release corrects all defects identified in the independent statistical
validation. Every displayed value is now computed by a documented,
reproducible engine — nothing statistical is hardcoded.

## Finding-by-finding resolution

| # | Validation finding | Resolution |
|---|---|---|
| 1 | Sigma calculation passes | Unchanged: σ = (TEa − \|Bias\|) / CV |
| 2 | Empirical CV recovery passes | Unchanged |
| 3 | Empirical bias recovery passes | Unchanged |
| 4 | QC recommendations need refinement | **Fixed** — remapped to the standard Westgard Sigma Rules (see below); recommendation now also displays its computed Pfr and P(ed) at ΔSEcrit |
| 5 | Multirule P(ed) discrepancies | **Fixed** — old engine multiplied rule non-rejections as if independent (`1−Π(1−pᵢ)`) and used an invalid R-4s power function that grew with systematic shift. Replaced with a seeded Monte-Carlo simulation of the actual rule logic |
| 6 | P(fr) values do not reproduce | **Fixed** — all Pfr values were hardcoded and 7 of 9 were wrong (e.g. 1-3s/N=2 shown as 0.9% vs true 0.54%; multirule N=2 shown 2.0% vs true 1.1%). All Pfr now computed (single rules exactly; multirule by simulation) |
| 7 | 206/408 run sizes exceed risk bound | **Fixed** — old solver used `n = (AR/ER)/(1−Ped)`, which violates the stated risk model whenever Ped < ~0.75. New solver enforces the bound by construction (see model below); **0 of 408** outputs violate, 13 are honestly flagged "not achievable" |
| 8 | Monthly stability passes | No change (synthetic-data test; app is deterministic) |
| 9 | Dashboard integration / source-count issues | **Fixed** — header badge hardcoded "120 analytes" while the database contains 136 (now dynamic); Sigma Verification Matrix was a static table despite claiming live mapping (now maps all 136 analytes live from current CV/Bias, counts reconcile exactly) |

## The engine (fully documented for re-validation)

### Single 1-kσ rules — exact, closed form
P(reject) = 1 − (1 − (Φ(δ−k) + Φ(−δ−k)))^N, where δ = systematic shift in SD
units, k ∈ {2, 2.5, 3}, N controls per QC event, Φ = standard normal CDF.
Reference values: 1-2s/N=2 → 8.9%, 1-2.5s/N=2 → 2.5%, 1-3s/N=2 → 0.54%,
1-3s/N=4 → 1.08%, 1-3s/N=6 → 1.61% — all reproduce analytically.

### Multirule procedures — seeded Monte-Carlo (Westgard rule definitions)
- **1-3s**: any control in the event outside ±3σ (within event)
- **R-4s**: within-event range (max−min) > 4σ (within event; shift-invariant — it
  detects random error, and the old engine wrongly gave it up to 19% power
  against systematic shift)
- **2-2s**: two consecutive controls both > +2σ or both < −2σ (may span QC events)
- **4-1s**: four consecutive controls all > +1σ or all < −1σ (may span events)
- **8x / 12x**: 8 / 12 consecutive controls all on the same side of the mean
  (may span events; the old engine silently evaluated these to zero)

Simulation: control z-values iid N(δ,1); 150,000 events for Pfr, 50,000 for
Ped, 3 warm-up events; mulberry32 PRNG (deterministic seed derived from
procedure + shift) with Box-Muller normals; results cached. Reproduces
published power-function values: multirule/N=2 Pfr ≈ 1.1% (published ~1%),
P(ed) at 2σ shift ≈ 49% (published graph ≈ 50%); multirule/N=4 P(ed) at 2σ ≈ 89%
(published ≈ 90%).

The old multirule error: rules are strongly correlated (e.g. a 1-3s violation
is almost always accompanied by 2-2s at large shifts), so
`1−Π(1−pᵢ)` substantially overestimates power. The simulation evaluates the
actual joint rule logic, so correlations are handled exactly.

### Run size — patient-risk model, bound enforced by construction
An error condition starts at a random point within a run of n patient samples
(expected n/2 affected in the first run); patient results are held until the
QC event accepts; an undetected error persists across runs until a rejecting
QC event. Then:

  **E(Nuf) = n · [ (1−Ped)/2 + (1−Ped)²/Ped ] ≤ AR / ER**

where AR = acceptable risk of an unreliable final patient result and
ER = rate of significant errors per patient sample. The solver returns
n = ⌊(AR/ER) / denom⌋, capped at 1000, and flags "not achievable" when no
positive run size meets the bound (including ΔSEcrit ≤ 0). Every feasible
output satisfies the stated bound with n·denom displayed as E(Nuf) so the
check is trivial to re-run. Verified over the full grid: 136 analytes ×
recommended procedure × 3 risk levels (408 outputs — the validation grid)
plus 136 × 9 procedures × 3 risks (3,672 outputs): zero violations.

### Westgard Sigma Rules mapping (recommendations)
| Sigma | Procedure | N |
|---|---|---|
| ≥ 6 | 1-3s single rule | 2 |
| 5 – 6 | 1-3s / 2-2s / R-4s | 2 |
| 4 – 5 | + 4-1s | 4 |
| 3 – 4 | + 8-x, shortened runs + method improvement | 4 |
| < 3 | maximum QC as safeguard only; method correction/replacement mandatory | 6 |

### Dashboard / counts
- Header badge and all counts derive from `DB.length` (136 analytes across
  12 departments: 30+13+7+19+10+12+7+15+5+4+5+9 = 136).
- Sigma Verification Matrix live-maps every analyte with the current CV/Bias
  (or database defaults); band counts sum to 136 by construction.
- OPSpecs chart lines now use k = 1.65 + δ₉₀ (the systematic shift at which the
  procedure reaches 90% detection), computed per procedure, instead of
  arbitrary hardcoded slopes.

## Re-validation pointers
- All formulas are stated on-screen (methods notes under the power table and
  run-size card).
- The MC is deterministic: identical inputs give identical outputs across
  sessions (fixed seeds).
- Reference anchors to check: Pfr table values above; mr-2 Ped(δ=2)≈49%,
  mr-4 Ped(δ=2)≈89%; run-size outputs each display their E(Nuf) and bound.
