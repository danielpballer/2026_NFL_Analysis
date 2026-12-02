# Week 12 2026 post-mortem and model review

## Scorecard

| Method | Winners | Log loss | Brier | Margin MAE |
|---|---|---|---|---|
| Model + market blend (published, Wednesday build) | 12 / 16 | 0.580 | 0.198 | 7.9 |
| Pure model | 11 / 16 | 0.582 | 0.200 | 7.9 |
| Market spread | 11 / 16 | 0.585 | 0.200 | 8.0 |
| Market moneyline | 11 / 16 | 0.583 | 0.199 | |
| Coin flip | 8 / 16 | 0.693 | 0.250 | |

The three methods were level on log loss and the blend had one more winner: it took New England
as a coin flip against the market favorite and the Patriots won 35-10 in Los Angeles. Both coin
flips won (Bears 39-35 in Detroit, Patriots). The one Very High pick won by 17 (Jaguars). The
misses:

- **Eagles 39, Cowboys 38 (72% DAL).** Joe Milton won his third straight start. Eagles +364
  was the week's biggest value win.
- **Steelers 27, Broncos 5 (58% DEN).** Mason Rudolph started for Pittsburgh and Denver, without
  Dobbins and Harvey, scored five points. The largest margin miss of the week (25 points).
- **Panthers 38, Buccaneers 20 (62% TB).** Carolina won by 18 on the road on Monday night.
- **Raiders 16, Browns 13 (61% CLE).** Raiders +181 was a winning value side.

Quarterback surprises the Wednesday build did not have: Rudolph for Rodgers (Pittsburgh), Mac
Jones for Purdy (San Francisco, which still won), and DJ Uiagalelei for Herbert, which was priced
as a 45 percent chance.

Value bets at the Wednesday table: 3 of 8 (Eagles +364, Rams -133 and Raiders +181 won), +1.2
flat units and +$41 on the quarter-Kelly bankroll. Season to date: flat $10 is -$105.55 on
$1,010 staked (36-64 with one push); quarter-Kelly from $1,000 stands at $1,051.80.

| Price bucket (season) | Bets | Won | Modelled win rate | Flat $10 result |
|---|---|---|---|---|
| Favorites | 27 | 17 | 66% | +$5 |
| +100 to +149 | 16 | 4 | 48% | -$61 |
| +150 to +299 | 36 | 10 | 37% | -$62 |
| +300 and longer | 22 | 5 | 23% | +$13 |

Underdog value sides are 19 of 74 (26 percent) against a modelled 36 percent.

## Twelve weeks pooled (178 games)

| Method | Winners | Log loss |
|---|---|---|
| Blend | 119 / 178 | 0.613 |
| Pure model | 114 / 178 | 0.615 |
| Market spread | 120 / 178 | 0.616 |
| Market moneyline | 119 / 178 | 0.612 |

- **Market weight.** Flat from 0.3 to 0.6 (0.6124 to 0.6128), best at 0.4 to 0.5. Stays at 0.50.
- **Variance.** 11 to 12.7 spans 0.6097 to 0.6109; a third of a point of sd is not worth a
  change on 178 games. Stays at 12.7.
- **Home field.** Home teams have won 51 percent with a mean margin of +0.5. Stays at 0.5.
- **Calibration.** Coin flip 14/25, Lean 21/35, Moderate 44/66 (67% at 64%), High 29/40 (73% at
  75%), Very High 11/12 (92% at 85%).

## Model changes for Week 13

None. Every grid is flat at the current settings.

Frozen: Weeks 1 to 12 outputs are the record.
