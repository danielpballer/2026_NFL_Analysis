# Week 13 2026 post-mortem and model review

## Scorecard

| Method | Winners | Log loss | Brier | Margin MAE |
|---|---|---|---|---|
| Model + market blend (published, Wednesday build) | 9 / 14 | 0.655 | 0.232 | 9.6 |
| Pure model | 7 / 14 | 0.679 | 0.243 | 10.0 |
| Market spread | 9 / 14 | 0.640 | 0.226 | 9.4 |
| Market moneyline | 9 / 14 | 0.651 | 0.229 | |
| Coin flip | 7 / 14 | 0.693 | 0.250 | |

A below-average week for every method, and the pure model's worst relative to the market since
Week 6. Home teams went 10-4 and beat the projected margin by a touchdown. Both coin flips were
games where the model and the market disagreed, and the market side won both comfortably (Chiefs
17-10 at the Rams, Bears 27-9 over the Jaguars), which is why the blend out-picked the pure model
by two. The one Very High pick won by 31 (Broncos). The misses:

- **Browns 27, Bengals 10 (72% CIN).** Shedeur Sanders won his first start after Watson's injury;
  Burrow played on the sprained ankle. The largest margin miss of the week (24 points).
- **Patriots 26, Bills 24 (80% BUF).** Tommy DeVito beat the top-rated team; the second High
  pick to lose.
- **Titans 27, Commanders 20 (61% WAS).** The storm game in Nashville. Titans +182 was the
  week's only winning value side.
- **Cardinals 39, Eagles 38 (62% PHI).** Kedon Slovis won his first start by a point.
- **Steelers 13, Texans 10 (57% HOU).** A lean decided by a field goal in the rain.

The quarterback splits resolved toward the starters: Herbert and Purdy both played (priced at 55
and 60 percent). The Chargers still lost by eight; the 49ers won by ten.

Value bets at the Wednesday table: 1 of 4 (Titans +182 won; Jaguars, Panthers and Dolphins lost),
-1.2 flat units and -$34 on the quarter-Kelly bankroll. Season to date: flat $10 is -$117.35 on
$1,050 staked (37-67 with one push); quarter-Kelly from $1,000 stands at $1,017.59.

| Price bucket (season) | Bets | Won | Modelled win rate | Flat $10 result |
|---|---|---|---|---|
| Favorites | 27 | 17 | 66% | +$5 |
| +100 to +149 | 17 | 4 | 48% | -$71 |
| +150 to +299 | 38 | 11 | 37% | -$54 |
| +300 and longer | 23 | 5 | 23% | +$3 |

Underdog value sides are 20 of 78 (26 percent) against a modelled 35 percent.

## Thirteen weeks pooled (192 games)

| Method | Winners | Log loss |
|---|---|---|
| Blend | 128 / 192 | 0.616 |
| Pure model | 121 / 192 | 0.620 |
| Market spread | 129 / 192 | 0.617 |
| Market moneyline | 128 / 192 | 0.615 |

- **Market weight.** Best at 0.5 (0.6160), flat from 0.4 to 0.6. Stays at 0.50.
- **Variance.** Flat from 11 to 12.7 (0.6135 to 0.6140), worse above 13.5. Stays at 12.7.
- **Home field.** Home teams have won 53 percent with a mean margin of +0.9 against a mean market
  spread of +1.6. Two strong home weeks in three have moved the season number up, but the model's
  margin bias is still negative (-0.6), so the base stays at 0.5.
- **Calibration.** Coin flip 16/27, Lean 21/36, Moderate 46/70 (66% at 64%), High 33/46 (72% at
  75%), Very High 12/13 (92% at 85%).

## Model changes for Week 14

None. Every grid is flat at the current settings, and the pure model's poor week is one week.

Frozen: Weeks 1 to 13 outputs are the record.
