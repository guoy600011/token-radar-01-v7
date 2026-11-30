# token-radar-01-v7

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/guoy600011/token-radar-01-v7/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/guoy600011/token-radar-01-v7/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

**What v7 fixes:** v6 failed the competition's gate — the rules hand in 3–4 dashboard screenshots and v6 handed in 5, so the gate read none of them and the judge never scored it. V7 is v6's board, model and evidence unchanged, with the fifth screenshot (the walk-forward table on its own) removed and the screenshot cap in main.ts set back to 4. The local build was re-run: the dossier lists exactly the four remaining screenshots and is byte-identical across two builds. The walk-forward table itself still lives on the dashboard's evidence panel — only its standalone screenshot is gone.

A token launch radar whose pricing formula was fitted, not picked. Every candidate term had to earn its place on held-out tests over the 128 protocols in the snapshot whose token already trades: price each from the others, compare with the market cap it actually carries. Category multiples, seven-day growth, age and chain breadth all failed to beat the plain global median out of sample. One term survived three tests — leave-one-out, split-half and walk-forward — so the shipped price is `implied = TVL x 0.2138 x (TVL / median peer TVL) ^ -0.30`. The honest caveat is printed on the dashboard: even the winning formula typically misses a live cap by about x3.4. This is a tested ranking, not an oracle.

**What v6 adds** (the v5 board, its evidence deepened — no redesign):

- **A walk-forward test for the launch odds.** V5 scored the odds recipe split-half only. V6 also runs it in the direction time runs: the complete-feature protocols sorted by listing date, fitted on the earlier-listed rows, scored on the later-listed ones at two cut points. The shipped blend scores Brier 0.0896 walk-forward (flat average 0.1123, base rate 0.1016), alongside its 0.1322 split-half. The full eight-candidate table for both tests is on the dashboard's evidence panel. (V6 also shipped it as a fifth screenshot; v7 removed that screenshot because the gate only accepts 3–4.)
- **Two richer odds models, tried and measured — neither shipped.** A logistic with a size x age interaction term, and one with a category prior, each blended half-and-half with the flat average exactly like the incumbent. The rule was set before the test: a challenger ships only if it beats the shipped blend on BOTH Brier tests. The interaction blend tied it (0.1322 split-half and 0.0896 walk-forward at print precision; a hair worse unrounded on both). The category-prior blend lost on both (0.1340 / 0.0928). So the v5 blend ships unchanged, and the evidence panel prints the negative result with the numbers — a richer model that cannot beat the simple one out of sample is decoration.
- **Verdicts stress-checked under a second, harsher scenario.** V5's FARM / MARGINAL / SKIP verdicts rest on one stated scenario. V6 prices every row under a harsh twin as well — the drop worth 0.001% of the P25 value instead of 0.002%, the small-wallet cap halved to $200, the FARM bar raised to $10/hour. The board's verdicts move from 11 FARM · 12 MARGINAL · 175 SKIP to 1 · 7 · 190; 22 rows change verdict between the two scenarios and are marked ± on the board, with both verdicts printed in their detail view. Only one row — Polymarket International — is FARM under both scenarios. The other ten FARM verdicts are a statement about the generous scenario, and the board now says which is which.

**What v5 added** (kept intact):


- **Fitted launch odds.** V4 printed a flat base-rate average per row. V5 fits a logistic model (log TVL, log age, chain count, 7-day change) on the snapshot itself and ships a half-and-half blend of the logistic and the flat average. The blend is scored out of sample by the build on every run — split-half Brier 0.1322 against 0.1469 for the flat average alone and 0.1539 for the base rate — and each term carries a kept / no-gain verdict from a refit-without-it test. The odds stay honest: they run 4–44% across the board with a median near 15%, because that is what the snapshot supports.
- **An evidence panel above the board.** All three value tests, the term-by-term verdicts for both models (kept / tested-not-kept / must-not-help), the odds Brier table, and the range-honesty result — every number computed from the snapshot by the code at build time, none typed in.
- **A value range on every row**, the pricing model's own leave-one-out residual band (P25–P75), with its measured honesty next to it: 49% of peers' real caps land inside their own band (it promises 50%) and 80% inside the wider P10–P90 band.
- **A farm verdict on every row** — FARM / MARGINAL / SKIP with expected net and net per hour — priced from the row's own farm plan under one stated scenario (a qualifying small wallet's drop is worth 0.002% of the P25 value, floored at $10, capped at $400; FARM needs $7.50/hour). Under that scenario the board reads 11 FARM, 12 MARGINAL, 175 SKIP — and the top row by value is a SKIP.
- **The full accounting, closed.** All 758 snapshot protocols in exactly one group: 416 already tokenised (128 priced comps the model learns from, 288 recorded with no usable cap), 198 ranked, 144 set aside as non-launches (38 bridge, 38 liquid staking, 52 exchange, 16 versioned or wrapped) — each set-aside named, with its reason, in its own tab. A verification strip recomputes the board's ranks, monotonicity and a checksum in the browser.

The board ranks the 198 in three lanes — the full 40-protocol watchlist, early finds, and the long tail — each row with a six-step farm plan built from its own category, chain, TVL and age, and a detail view whose recompute matches board.json to the dollar. The dashboard is static, sortable and filterable, with a Live tab showing the peer set at market prices.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=t0stft27&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
