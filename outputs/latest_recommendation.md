# Gameweek 13 recommendation

- **Deadline:** 2026-12-01 18:30 UTC
- **Run window:** 3h
- **Transfers:** Roll / no transfer
- **Cost / points hit:** 0
- **Captain:** Wirtz
- **Vice-captain:** Haaland
- **Chip:** Free Hit
- **Confidence:** Medium
- **Analysis source:** deterministic

## Starting XI

Kinsky, Van Hecke, Virgil, Pedro Porro, Wirtz, Szoboszlai, Gibbs-White, Rogers, Haaland, McBurnie, Barry

## Bench

1. Diop, 2. O'Nien, 3. Ahoka

Reserve goalkeeper: Walton

## Explanation

Roll the transfer. No urgent availability problem clears the configured multi-fixture gain threshold, so a points-free hold is preferred. Transfers are assessed across the next 5 Gameweeks. The starting XI, bench order and captaincy are assessed separately for this Gameweek because those changes are free. Chip choice: Free Hit; estimated uplift 19.6. Risk mode: balanced.

### Confidence notes

- The hold policy conflicts with a shortlisted model gain of 20.7.

## Current-Gameweek projections

Expected points are model estimates; expected minutes express role uncertainty rather than guaranteed playing time.

| Player | Role | Expected minutes | Expected points |
|---|---|---:|---:|
| Wirtz | Captain | 82 | 9.33 |
| Haaland | Vice-Captain | 89 | 7.20 |
| Szoboszlai | Starter | 65 | 7.54 |
| Gibbs-White | Starter | 81 | 7.33 |
| Van Hecke | Starter | 87 | 6.98 |
| McBurnie | Starter | 85 | 6.81 |
| Virgil | Starter | 87 | 6.47 |
| Barry | Starter | 83 | 6.11 |
| Rogers | Starter | 87 | 6.10 |
| Kinsky | Starter | 86 | 5.81 |
| Pedro Porro | Starter | 65 | 5.63 |
| Diop | Bench | 86 | 3.34 |
| O'Nien | Bench | 65 | 2.97 |
| Ahoka | Bench | 50 | 2.01 |
| Walton | Reserve Goalkeeper | 59 | 3.74 |
| Tavernier | Transfer Candidate | 84 | 5.82 |
| Ajer | Transfer Candidate | 86 | 5.14 |
| Muharemović | Transfer Candidate | 86 | 4.22 |
| Mbeumo | Transfer Candidate | 79 | 3.92 |
| Gvardiol | Transfer Candidate | 66 | 3.58 |

## Engine shortlist

- **Roll the free transfer** (`hold`) — selected: projected gain +0.0. Preserves flexibility and avoids acting on a marginal projection.
- **Mbeumo → Wirtz** (`transfer:427:366`): projected gain +12.7. The move improves the projected best XI plus weighted bench by 12.7 over the configured horizon; incoming availability is 100%. Price timing: Mbeumo projects -99% toward a fall; that fall would cut the selling price by £0.1m. Wirtz projects 188% toward a rise, so waiting could add £0.1m to the buying price.
- **Gvardiol → Muharemović** (`transfer:391:334`): projected gain +8.0. The move improves the projected best XI plus weighted bench by 8.0 over the configured horizon; incoming availability is 100%.
- **Mbeumo → Tavernier** (`transfer:427:68`): projected gain +8.0. The move improves the projected best XI plus weighted bench by 8.0 over the configured horizon; incoming availability is 100%. Price timing: Mbeumo projects -99% toward a fall; that fall would cut the selling price by £0.1m.
- **Mbeumo → Wirtz, Gvardiol → Muharemović** (`transfers:427:366+391:334`): projected gain +20.7. Together these moves improve the projected best XI plus weighted bench by 20.7 over the configured horizon. Price timing: Mbeumo projects -99% toward a fall; that fall would cut the selling price by £0.1m. Wirtz projects 188% toward a rise, so waiting could add £0.1m to the buying price.
- **Mbeumo → Wirtz, Gvardiol → Ajer** (`transfers:427:366+391:87`): projected gain +19.0. Together these moves improve the projected best XI plus weighted bench by 19.0 over the configured horizon. Price timing: Mbeumo projects -99% toward a fall; that fall would cut the selling price by £0.1m. Wirtz projects 188% toward a rise, so waiting could add £0.1m to the buying price. Ajer projects 104% toward a rise, so waiting could add £0.1m to the buying price.

## Chip shortlist

- **None** (`chip:none`): projected uplift +0.0. Preserve the first-half chips for a stronger opportunity before GW19.
- **Triple Captain** (`chip:triple_captain`): projected uplift +7.2. Adds one extra copy of Haaland's projected 7.2 points.
- **Bench Boost** (`chip:bench_boost`): projected uplift +3.5. The four substitutes project for 3.5 points in total.
- **Free Hit** (`chip:free_hit`) — selected: projected uplift +19.6. Bounded one-Gameweek legal squad search compared with the current best XI.
  - Optimized squad: Walton, Kinsky, Diop, Van Hecke, O'Nien, Virgil, Pedro Porro, Szoboszlai, Ahoka, Gibbs-White, Rogers, Wirtz, Barry, Haaland, McBurnie
- **Wildcard** (`chip:wildcard`): projected uplift +41.0. Bounded permanent-squad search across the configured planning horizon.
  - Optimized squad: Trafford, Kinsky, Justin, Van Hecke, Hill, Muharemović, Ajer, Szoboszlai, Groß, Gibbs-White, Wirtz, Tavernier, Evanilson, Barry, Haaland

## Rolling short-term plan

Combined model score over the 5-Gameweek route: **373.4**. This is a comparative rating, not a literal points forecast.

| GW | Transfers | Captain | Chip | Hit | Free transfers after | Bank | Model score | Confidence |
|---:|---|---|---|---:|---:|---:|---:|---|
| 13 | Roll / no transfer | Wirtz | Free Hit | 0 | 3 | £0.0m | 84.7 | Medium |
| 14 | Gvardiol → Muharemović, Tzolakis → Verbruggen | B.Fernandes | None | 0 | 2 | £0.1m | 73.3 | Medium |
| 15 | Mbeumo → Wirtz | B.Fernandes | None | 0 | 2 | £0.1m | 68.8 | Medium |
| 16 | Roll / no transfer | Haaland | None | 0 | 3 | £0.1m | 74.0 | Low |
| 17 | Roll / no transfer | Haaland | None | 0 | 4 | £0.1m | 72.6 | Low |

### Gameweek 13 projected team

- **Starting XI:** Kinsky, Van Hecke, Virgil, Pedro Porro, Wirtz, Szoboszlai, Gibbs-White, Rogers, Haaland, McBurnie, Barry
- **Bench:** Diop, O'Nien, Ahoka; reserve goalkeeper Walton
- **Reasoning:** Current reviewed action; later weeks are optimized from this legal state.

### Gameweek 14 projected team

- **Starting XI:** Verbruggen, Gabriel, De Cuyper, Muharemović, Van Hecke, B.Fernandes, Groß, Mbeumo, Schade, Haaland, Evanilson
- **Bench:** Ajayi, Hughes, Kusi-Asare; reserve goalkeeper Dubravka
- **Reasoning:** Conditional route: the moves improve remaining-horizon player ratings by 10.6.

### Gameweek 15 projected team

- **Starting XI:** Verbruggen, Gabriel, Van Hecke, De Cuyper, Muharemović, Ajayi, B.Fernandes, Wirtz, Groß, Schade, Haaland
- **Bench:** Evanilson, Hughes, Kusi-Asare; reserve goalkeeper Dubravka
- **Reasoning:** Conditional route: the moves improve remaining-horizon player ratings by 4.9.

### Gameweek 16 projected team

- **Starting XI:** Verbruggen, Gabriel, De Cuyper, Muharemović, Van Hecke, Groß, Wirtz, B.Fernandes, Schade, Haaland, Evanilson
- **Bench:** Ajayi, Hughes, Kusi-Asare; reserve goalkeeper Dubravka
- **Reasoning:** Roll to preserve transfer flexibility.

### Gameweek 17 projected team

- **Starting XI:** Verbruggen, Gabriel, De Cuyper, Van Hecke, Muharemović, B.Fernandes, Wirtz, Schade, Groß, Haaland, Evanilson
- **Bench:** Ajayi, Hughes, Kusi-Asare; reserve goalkeeper Dubravka
- **Reasoning:** Roll to preserve transfer flexibility.

## Provisional long-term chip calendar

These are decision gates, not chips already applied to the short-term route. If one is activated, the route will be rebuilt from the resulting squad.

| Chip | Primary window | Backup | Target | Uplift | Confidence |
|---|---|---|---|---:|---|
| Wildcard | GW15 | GW14 | — | 9.5 | Low |
| Free Hit | GW13 | GW17 | — | 19.6 | High |
| Bench Boost | GW18 | GW14 | — | 3.9 | Low |
| Triple Captain | GW16 | GW14 | Haaland | 9.6 | Medium |

### Chip-window reasoning

- **Wildcard:** Permanent optimized squad across the next 5 Gameweeks.
- **Free Hit:** One-Gameweek optimized squad compared with the planned route squad.
- **Bench Boost:** Projected points from the four substitutes in the route squad.
- **Triple Captain:** One extra copy of Haaland's captain projection in a home fixture against a promoted club.

## Changes since the previous saved plan

- GW13 transfer plan changed: Mbeumo → Wirtz, Gvardiol → Muharemović → Roll / no transfer.
- GW14 transfer plan changed: Tzolakis → Verbruggen → Gvardiol → Muharemović, Tzolakis → Verbruggen.
- GW15 transfer plan changed: Roll / no transfer → Mbeumo → Wirtz.
- Wildcard target changed: GW17 → GW15.
- Free Hit target changed: GW18 → GW13.
- Bench Boost target changed: GW19 → GW18.
- Triple Captain target changed: GW14 → GW16.

> Bounded rolling-horizon search using current prices and projections; future actions are provisional and recalculated every run.

## Validation

- 15-player squad and position quotas valid
- Maximum three players per club valid
- Transfer budget valid; projected bank £3.2m
- Points hit 0
- Selected reviewed engine option hold
- Selected legal chip option chip:free_hit
- Projection sanity bounds passed
- Mini-league risk mode balanced
- Reachable 5-Gameweek rolling route validated
- Recent forecast calibration: 2.95 points MAE and 16.6 minutes MAE across 6 Gameweeks

> Recommendation only: confirm team news and make any changes yourself in FPL.
