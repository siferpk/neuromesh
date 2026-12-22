# Changelog

## 2.0.0-falconhub.1 — 2026-12-21 (v1 → v2, FalconHub)

'Coherence' renamed/defined as a heuristic spike-rate score (banner + label), seed control (seeded RNG + reset), JSON/CSV export (params, step, spikes, potential history), fixed-step tick option.

Deferred (with reasons):
- True phase-synchrony (Kuramoto) metric deferred: heuristic renamed honestly instead of adding an unvalidated synchrony claim.
- Full wall-clock independence deferred: spike-rate window still uses Date.now timestamps; fixed-step tick reduces, not eliminates, wall-clock dependence.

## v1

Original uploaded version, as catalogued in the FalconHub analysis.
