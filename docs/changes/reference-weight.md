# Recalibration bundle: trust the reference book and the anchor more, soften challenger penalties

A coordinated recalibration of existing constants only — no new logic. The theme:
the reference/anchor sleeves carry more weight in the final book, the challenger
QP's risk penalties are softened, depth is priced more strongly in the risk
model, and the drift estimator is made less jump-sensitive.

## Changes

- `strategy/joint-book.js`: `REFERENCE` 55 → 85 (keeps the joint book closer
  to the reference book).
- `strategy/index.js`: `ANCHOR_W` 0.35 → 0.62, `QP_CAP` 1.0 → 1.33,
  `COST_MULT` 0.11 → 0.146.
- `strategy/challenger.js`: `CHAL_GAMMA` 3.5 → 1.97, `DIAG_BETA` 2.3 → 1.29,
  `CORR240_W` 0.8 → 0.6, `B_RES_W` 0.85 → 0.64, `INIT_CM` 0.018 → 0.024.
- `strategy/risk.js`: `SYM_DEPTH_BETA` 2.5 → 4.42, `COV_SHRINK` 0.25 → 0.33.
- `strategy/drift.js`: `ROBUST_NU` 1.35 → 1.8, `NU_COEF` 0.04 → 0.0225.
- `strategy/volatility.js`: `RANGE_MEAN` 0.5566 → 0.313.
- `strategy/drift-phases.js`: `FADING` 0.0005 → 0.00067.

## In-sample check (32 public samples, `tools/backtest.mjs`)

- Head Sharpe 6.70 → candidate 7.16, Δ̂ +0.464 (SE 0.154, path clusters),
  ρ 0.981, mean gross 0.547 (floor 0.5), turnover 0.94× head.
- Δ̂ at double costs +0.509; peek ic_hour 0.006.
- Split halves of the samples both stay positive (first 16: +0.37,
  last 16: +0.58).

These numbers are in-sample and were used to select the constants, so they
overstate the expected gain on fresh paths.
