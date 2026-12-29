# Week 16 2026 post-mortem and model review

## Scorecard

| Method | Winners | Log loss | Brier | Margin MAE |
|---|---|---|---|---|
| Model + market blend (published, Wednesday build) | 13 / 16 | 0.547 | 0.179 | 8.2 |
| Pure model | 12 / 16 | 0.555 | 0.184 | 8.5 |
| Market spread | 14 / 16 | 0.541 | 0.176 | 8.1 |
| Market moneyline | 14 / 16 | 0.546 | 0.178 | |
| Coin flip | 8 / 16 | 0.693 | 0.250 | |

The best week since Week 9. All seven Moderate picks won, and the market had one more winner
only because the blend sided with New England as a coin flip against the market favorite. The
misses:

- **Jets 34, Patriots 0 (52% NE).** The week's one pick against the market, and the worst miss
  of the season by margin (35 points). Geno Smith left late in the first quarter with a knee
  sprain and rookie Cade Klubnik played the rest; Tommy DeVito was benched in the fourth quarter
  at 31-0. It was also the only meaningful value side (Patriots +107).
- **Commanders 17, Vikings 10 (71% MIN).** A High pick lost at home.
- **Chiefs 20, 49ers 9 (59% SF).** Kansas City on a short week beat a rested 13-1 team.

The quarterback changes went as priced: Tanner McKee (PHI), Will Howard (PIT), Daniel Jones (ATL)
and Carson Beck (ARI) all lost, by 4, 10, 17 and 25 points. Trevor Lawrence played and won in
Dallas (priced at 70 percent); Malik Willis started for Miami (priced at 55 percent).

Value bets at the Wednesday table: 0 of 2 (Patriots +107 and Eagles +291 lost), -2.0 flat units
and -$25 on the quarter-Kelly bankroll. Season to date: flat $10 is -$93.48 on $1,230 staked
(44-77 with two pushes); quarter-Kelly from $1,000 stands at $1,017.57.

| Price bucket (season) | Bets | Won | Modelled win rate | Flat $10 result |
|---|---|---|---|---|
| Favorites | 31 | 19 | 66% | +$9 |
| +100 to +149 | 21 | 6 | 49% | -$65 |
| +150 to +299 | 46 | 13 | 37% | -$76 |
| +300 and longer | 25 | 6 | 22% | +$39 |

Underdog value sides are 25 of 92 (27 percent) against a modelled 36 percent.

## Sixteen weeks pooled (238 games)

| Method | Winners | Log loss |
|---|---|---|
| Blend | 160 / 238 | 0.611 |
| Pure model | 152 / 238 | 0.613 |
| Market spread | 162 / 238 | 0.612 |
| Market moneyline | 161 / 238 | 0.611 |

- **Market weight.** Flat from 0.3 to 0.6 (0.6102 to 0.6106). Stays at 0.50.
- **Variance.** On the full sample 11 now edges 12 (0.6076 against 0.6082, with 12.7 at 0.6091).
  The same two-halves test used for the step to 12.0 does not support another step: 11 is
  better over Weeks 10 to 16 (0.5847 against 0.5864) but worse over Weeks 1 to 9 (0.6252 against
  0.6248). Stays at 12.0.
- **Home field.** Home teams have won 52 percent with a mean margin of +1.1 against a mean market
  spread of +1.4; the blend's margin bias is -0.14. Stays at 0.5.
- **Calibration.** Coin flip 19/34, Lean 24/41, Moderate 62/91 (68% at 64%), High 39/54 (72% at
  75%), Very High 16/18 (89% at 85%).

## Model changes for Week 17

No parameter changes: every grid is flat at the current settings.

One fix: the base overrides file still carried injury statuses from Week 1 for 18 players, and a
status there overrode the current week's research whenever one of them appeared (in Week 17 it
turned Vita Vea's season-ending IR into "expected to play"). `build_manual` now ignores base
statuses once a weekly overrides file exists. The effect on Week 17 lines is under 0.2 points;
earlier weeks were affected only when one of those players was listed.

Frozen: Weeks 1 to 16 outputs are the record.
