# Week 14 2026 post-mortem and model review

## Scorecard

| Method | Winners | Log loss | Brier | Margin MAE |
|---|---|---|---|---|
| Model + market blend (published, Wednesday build) | 10 / 15 | 0.543 | 0.182 | 10.5 |
| Pure model | 11 / 15 | 0.537 | 0.179 | 10.8 |
| Market spread | 10 / 15 | 0.553 | 0.186 | 10.5 |
| Market moneyline | 10 / 15 | 0.526 | 0.175 | |
| Coin flip | 7.5 / 15 | 0.693 | 0.250 | |

A good week for every method. The pure model had the extra winner: it took Tampa Bay in
Baltimore (33-32) where the blend made the Ravens a 51 percent coin flip. All three High picks
won by 7 or more (Lions, Seahawks, Jaguars) and the Very High pick won (Bears, by 6 as a 16.5
point favorite). The misses:

- **Colts 27, Eagles 0 (55% PHI).** Anthony Richardson's second start; Joe Milton was shut out.
  The largest margin miss of the week (28 points).
- **Chargers 41, Raiders 18 (60% LV).** Justin Herbert's first full game back and the Chargers'
  second win.
- **Bengals 30, Chiefs 20 (60% KC).** Burrow on the sprained ankle beat a rested Kansas City.
- **Commanders 22, Texans 19 (64% HOU).** Jayden Daniels played on the ankle (priced at 70
  percent). The model's largest disagreement with the market (6.9 against 2.5) lost outright.
- **Buccaneers 33, Ravens 32 (51% BAL).** The coin flip the pure model had right.

Value bets at the Wednesday table: 3 of 9 (Broncos -152, Bills -143 and Buccaneers +113 won;
Texans -147, Rams, Dolphins, Saints, Patriots and Falcons lost), -3.5 flat units and -$47 on the
quarter-Kelly bankroll. Season to date: flat $10 is -$152.48 on $1,140 staked (40-73 with one
push); quarter-Kelly from $1,000 stands at $970.21, below the starting bankroll for the first
time.

| Price bucket (season) | Bets | Won | Modelled win rate | Flat $10 result |
|---|---|---|---|---|
| Favorites | 30 | 19 | 66% | +$9 |
| +100 to +149 | 18 | 5 | 49% | -$60 |
| +150 to +299 | 42 | 11 | 37% | -$94 |
| +300 and longer | 24 | 5 | 22% | -$7 |

Underdog value sides are 21 of 84 (25 percent) against a modelled 35 percent, about two standard
errors short. The gap is the same in both halves of the season (15 of 59 through Week 9, 6 of 25
since) and at every size of claimed edge, so no expected-value cut-off rescues it. Favorites
flagged as value are 19 of 30 against a modelled 66 percent, close to break-even.

## Fourteen weeks pooled (207 games)

| Method | Winners | Log loss |
|---|---|---|
| Blend | 138 / 207 | 0.611 |
| Pure model | 132 / 207 | 0.614 |
| Market spread | 139 / 207 | 0.613 |
| Market moneyline | 138 / 207 | 0.608 |

- **Market weight.** Best at 0.5 (0.6106), flat from 0.4 to 0.6. Stays at 0.50.
- **Variance.** The grid has leaned below 12.7 in every review since Week 9. Split by period, 12
  is at least as good as 12.7 in both: Weeks 1 to 9 (0.6248 against 0.6251) and Weeks 10 to 14,
  which are out of sample for the Week 9 decision (0.5769 against 0.5787; 11 scores 0.5748 there
  but is worse than 12 in the first half). Calibration agrees: Moderate picks have won 67 percent
  at a stated 64, Very High 93 at 85.
- **Home field.** Home teams have won 53 percent with a mean margin of +1.1 against a mean market
  spread of +1.5. The blend's margin bias is -0.35. Stays at 0.5.
- **Calibration.** Coin flip 16/29, Lean 21/37, Moderate 52/78 (67% at 64%), High 36/49 (73% at
  75%), Very High 13/14 (93% at 85%).

## Model changes for Week 15

- **Margin standard deviation 12.7 to 12.0.** Supported in both halves of the season rather than
  by one week, and it moves in the direction the value record points: a spread that is too wide
  pulls every probability toward 50 percent, which flatters underdogs. The step is small (a
  7-point favorite goes from 70.9 to 72.0 percent) and will not close the underdog gap by itself.
  It also applies to the spread-to-probability conversion used for the "market spread" comparison
  row from this week on.

No other changes. The value table keeps its 5 percent cut; the record by price bucket is the
guide to how much weight an underdog row deserves.

Frozen: Weeks 1 to 14 outputs are the record.
