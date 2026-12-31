# Simulation methodology and results

Companion to **Three-Point Clash | Seasonal Secondary Mode Design**, Chunxin Zhang, 24 December 2026. All reported experiment results below are transcribed from the design document, pages 8–9. They are not new test results from the English localization.

## 1. Paired team-cap experiment

50 paired matches for each of 5v5 and 6v6, 200 simulated matches in total. Within each pair, the movement, engagement and objective-control processes are identical. Only the per-team, per-round hotspot scoring cap changes from 45 to 60 points. The per-hotspot cap remains 30 in the initial configuration.

A **third-point contest** is recorded when a team holds two hotspots and the remaining enemy-owned hotspot becomes ordinarily contested with both sides present. A continuous qualifying state is counted once. A contest is **eligible** when both the attacking team's individual hotspot balance and its team balance remain positive at that instant. Eligibility is not a successful capture, actual capture score, or a measure of how frequently human players would choose to contest.

| Roster | Team cap | Eligible third-point contests | All third-point contests | Eligibility |
|---|---:|---:|---:|---:|
| 5v5 | 45 | 349 | 610 | 57.2% |
| 5v5 | 60 | 483 | 610 | 79.2% |
| 6v6 | 45 | 336 | 555 | 60.5% |
| 6v6 | 60 | 435 | 555 | 78.4% |

| Roster | Team cap | Mean hotspot points / team / match | Mean kill points / team / match | Team cap attainment | Direct transfers / match |
|---|---:|---:|---:|---:|---:|
| 5v5 | 45 | 89.57 | 47.89 | 96% | 12.38 |
| 5v5 | 60 | 114.92 | 47.89 | 68% | 12.38 |
| 6v6 | 45 | 88.03 | 59.28 | 88% | 10.06 |
| 6v6 | 60 | 109.89 | 59.28 | 59.5% | 10.06 |

Cap attainment uses 200 team-rounds per configuration. Matched actions leave kill points and direct ownership transfers unchanged; they do not establish that people will contest more frequently.

| Roster | Original leader gains more | Original trailer gains more | Other | Match result changes |
|---|---:|---:|---:|---:|
| 5v5 | 25 | 16 | 9 | 9 |
| 6v6 | 32 | 11 | 7 | 6 |

Leader/trailer refer to the final result under the 45-point cap. Other means equal gains or a draw in the original match. Result changes are tracked independently. The recommended initial 5v5 cap is 60, retaining 45 as a comparison. The 6v6 result requires separate evaluation of comeback opportunities.

## 2. First-wave route allocation comparison

Gain difference = Blue's mean per-match gain in hotspot points after increasing the cap minus Orange's corresponding gain. Positive values mean Blue gains more; negative values mean Orange gains more.

| Roster | Routes follow team color | Routes follow spawn side |
|---|---:|---:|
| 5v5 | +8.250 | +2.170 |
| 6v6 | +6.940 | −3.315 |

The simulation does not model actual cover or lines of fire. It cannot establish map fairness. Real-map testing should cross-order starting side and test sequence.

## 3. Strategy comparison

Three scripted behaviours: control-first (spread out and hold), kill-first (track enemy groups), and balanced (allocate by ownership and remaining balances). Each matchup at each cap uses 40 simulated matches with team colors alternated, 240 matches in total. The first strategy's win rate is reported; the remaining fraction includes losses and draws.

| First strategy vs. second | 45-point cap | 60-point cap |
|---|---:|---:|
| Control-first vs. kill-first | 37.5% | 52.5% |
| Control-first vs. balanced | 45% | 52.5% |
| Kill-first vs. balanced | 42.5% | 40% |

At the fixed C hotspot, the mean number of contests per match changes from 13.875 to 14.200 for control-first vs. balanced, and from 11.550 to 11.325 for control-first vs. kill-first. Fixed C is not the situational third point. Control-first wins just 21/40 against each opponent at 60, and neither matchup exceeds half at 45. No stable winning strategy across both caps is demonstrated.

## 4. Prototype scope and validation boundary

The HTML model advances in whole seconds, settles valid control for the preceding second and then processes current-second actions. Manual commands supply movement and kill events directly. Automated scenarios use seeded scripted routes and engagements. Points are stored in units of 0.0001; simultaneous credits are assigned in A/B/C order for the ledger without changing the team cap. The interface exposes playback, configurable inputs, paired comparisons, stress tests, scoring details and JSON ledger export. Individual contribution shows kill points only; objective points are team scores.

The published GDD describes simulations, not real participant research. No aim, line-of-fire, real travel distance, real cover, network latency or commercial implementation is modeled. The proposed human-match tests and seasonal analytics in the GDD are plans, not completed tests. Original experiment outputs are reported as historical GDD evidence; the interactive single-run lab is not claimed to independently reproduce all historical aggregate tables or supply the original raw dataset.
