# Week 15 2026 post-mortem and model review

## Scorecard

Ravens 13, Steelers 13 was a tie and is excluded, leaving 15 scored games.

| Method | Winners | Log loss | Brier | Margin MAE |
|---|---|---|---|---|
| Model + market blend (published, Wednesday build) | 9 / 15 | 0.676 | 0.244 | 9.2 |
| Pure model | 8 / 15 | 0.664 | 0.240 | 9.5 |
| Market spread | 9 / 15 | 0.695 | 0.251 | 8.9 |
| Market moneyline | 9 / 15 | 0.714 | 0.259 | |
| Coin flip | 7.5 / 15 | 0.693 | 0.250 | |

An upset week: road teams went 9-6 and the market moneyline scored worse than a coin flip. The
blend and the pure model both beat the market by a clear margin because they were less confident
in several losing favorites. The misses:

- **Patriots 23, Chiefs 20 (80% KC).** Tommy DeVito won at Arrowhead with Mahomes on a strained
  hamstring. The second Very High miss of the season.
- **Saints 32, Buccaneers 20 (73% TB).** Spencer Rattler won on the road.
- **Panthers 45, Bengals 20 (64% CIN).** The largest margin miss of the week (29 points).
- **Falcons 22, Commanders 21 (65% WAS)** and **Lions 27, Vikings 24 (61% MIN).** Detroit won
  with practice-squad tackles.
- **Jaguars 16, Texans 10 (53% HOU).** Trevor Lawrence did not clear the concussion protocol;
  rookie Quinn Ewers started and won (priced at 60 percent to start). The pure model had
  Jacksonville. Miami also started Malik Willis, not Kyle McCord, in its loss in Green Bay.

The three Very High winners (49ers, Seahawks, Packers) and both winning coin flips (Giants,
Titans) went the blend's way; the Broncos survived 31-30 in Las Vegas.

Value bets at the Wednesday table: 4 of 7 with one push (Jaguars +147, Lions +179, Patriots +460
and Falcons +204 won; Cardinals and Browns lost; Steelers -137 pushed on the tie), +7.9 flat
units and +$72 on the quarter-Kelly bankroll. Season to date: flat $10 is -$73.48 on $1,210
staked (44-75 with two pushes); quarter-Kelly from $1,000 stands at $1,042.27.

| Price bucket (season) | Bets | Won | Modelled win rate | Flat $10 result |
|---|---|---|---|---|
| Favorites | 31 | 19 | 66% | +$9 |
| +100 to +149 | 20 | 6 | 48% | -$55 |
| +150 to +299 | 45 | 13 | 37% | -$66 |
| +300 and longer | 25 | 6 | 22% | +$39 |

Underdog value sides are 25 of 90 (28 percent) against a modelled 35 percent. One good week
narrows the gap; it does not remove it.

## Fifteen weeks pooled (222 games)

| Method | Winners | Log loss |
|---|---|---|
| Blend | 147 / 222 | 0.615 |
| Pure model | 140 / 222 | 0.617 |
| Market spread | 148 / 222 | 0.618 |
| Market moneyline | 147 / 222 | 0.616 |

- **Market weight.** Flat from 0.3 to 0.5 (0.6147 to 0.6148). Stays at 0.50.
- **Variance.** 12 is the best setting on the full sample (0.6124, against 0.6125 at 11 and 0.6129
  at 12.7). Last week's step to 12.0 stands; an upset week is the kind that costs a narrower
  spread, and it stayed best.
- **Home field.** Home teams have won 52 percent with a mean margin of +1.0 against a mean market
  spread of +1.5. Stays at 0.5.
- **Calibration.** Coin flip 18/32, Lean 21/37, Moderate 55/84 (65% at 64%), High 37/51 (73% at
  75%), Very High 16/18 (89% at 85%).

## Model changes for Week 16

None. Every grid is flat at the current settings.

Two fixes that are not parameter changes:

- The quarterback baseline now reads who actually played each completed game from the
  play-by-play. It had used the schedule file's quarterback columns, which are projections and
  were stale for Week 15 (they listed Lawrence and McCord for games Ewers and Willis played) and
  for some earlier weeks. Seven team baselines move, by 0.5 points at most (New England -0.5,
  Seattle +0.3, Baltimore -0.3, Atlanta -0.3, Washington -0.2).
- The published page is now built as a complete HTML document with a search description, which
  the artifact service requires; the content is unchanged.

Frozen: Weeks 1 to 15 outputs are the record.
