**FPL strategy audit — reassessment required; no current GW15 action is validated.**

**Review time:** 2026-12-08 08:00:29.862912 UTC.  
**Newest reviewed decision:** 2026-12-05 09:33:24.062339 UTC, recorded as sent.  
**Evidence scope:** supplied source, tests, configuration, reconciled squad, three complete retained GW14 decision records, forecasts, nine settlements through GW10, saved plans and previous report; opened official web pages. **Tests were reviewed as text and have NOT been run.** No commands, application APIs, edits, configuration changes or messages were executed.

New evidence improves the previous assessment: the scheduler refreshed on 8 December, GW14 delivery recovered after failure, and the squad records GW13 Free Hit reversion. Ownership after GW14 and several serious code issues remain unresolved.

**Findings and proposed improvements**

- **High severity · High confidence — refresh ownership and the current shortlist before advice.** All supplied immediate options expired on 5 December. The squad confirmation predates any evidenced execution of the recommended GW14 moves; no actual-transfer history is supplied. Reconcile permanent player IDs, purchase/selling prices, bank, remaining transfers and chips before generating GW15 advice. Preserve `element_id` and `last_confirmed_at` when loading: both currently disappear, and resolution uses names instead.

- **High severity · High confidence — protect forecast provenance.** `record_forecast` overwrites each Gameweek’s forecast, including after dry runs or test deliveries; settlement is stored separately and never refreshed once present. The previously documented GW10 delivered-advice/dry-run mismatch remains unresolved. Store immutable decision versions and link settlements to the exact forecast, delivery status, input snapshot and model/code version.

- **High severity · High confidence — repair research binding and failure visibility.** All three retained GW14 records report Codex failure. The standalone review concerns an older shortlist, has no verified sources and cannot support GW14/GW15 choices. Bind reviews to packet identifiers and retain safe diagnostic details. Two URLs alone do not establish two independent, recent sources.

- **Medium severity · High confidence — strengthen final validation.** Budget and squad checks exist, but final validation should independently enforce aggregate transfer count, calculated hits, captain/vice eligibility and confirmed chip history. Transfer objects currently carry zero hits; future `_project_week` captain selection bypasses `_captains` eligibility filters. Add targeted regression coverage.

- **Medium severity · High confidence — retain the latent Wildcard-calendar finding.** `_build_chip_targets` still uses a Free Hit rejection `continue` that skips Wildcard assessment for that week. It is inactive for this packet because first-half Free Hit is marked used. Separate the branches and include the omitted Wildcard comparison artifacts in audit packets.

**Expired shortlist, finances and lineup**

Historical arithmetic uses the supplied **£0.0m bank and three free transfers**:

| Expired GW14 option ID | Sale → purchase | Bank after |
|---|---:|---:|
| `hold` | — | £0.0m |
| `transfer:427:453` | £7.7m → £6.3m | £1.4m |
| `transfer:391:504` | £5.5m → £5.4m | £0.1m |
| `transfer:391:334` | £5.5m → £5.3m | £0.2m |
| `transfers:391:334+427:366` — selected | £13.2m → £13.2m | £0.0m |
| `transfers:391:566+427:366` | £13.2m → £13.1m | £0.1m |

These options require no hit under the recorded allowance. Following-week transfers would be four after holding, three after one move or two after two moves. Selling-price code correctly retains rounded-down half appreciation. Official rules permit five stored transfers and charge four points for each transfer beyond the allowance. [Official rules](https://www.premierleague.com/en/news/4661029)

The selected historical XI forms a legal **5-3-2**, with distinct starting captain Wirtz and vice-captain Evanilson. Bench: Schade, Kusi-Asare, Hughes; reserve goalkeeper Dubravka. Recorded validation covers quotas and three-per-club limits; the complete resolved club/price snapshot is absent.

Prices have since changed: official reporting lists Wirtz at **£8.0m** and Haaland at **£15.8m** on 7 December. The old zero-bank route therefore requires fresh affordability checks. [Official price changes](https://www.premierleague.com/en/news/2884829/fpl-player-price-changes-risers-fallers-and-top-transfers-for-gameweek-14)

**No immediate transfer or chip ID is selected:** no current shortlist is supplied.

**Forecasts, minutes and conditional continuity**

| Settled GW | Forecast XI | Stored outcome |
|---:|---:|---:|
| 5 | 75.26 | 38 |
| 6 | 67.92 | 42 |
| 7 | 69.33 | 60 |
| 8 | 70.31 | 48 |
| 9 | 67.59 | 41 |
| 10 | 75.15 | 60 |

The latest six settlements average **2.70 player-points MAE, 12.04 minutes MAE and +22.76 forecast-XI bias**. These are stored outcomes for forecast lineups, not confirmed user scores. GW11–13 forecasts/settlements and GW14 settlement are absent; no outcomes are inferred.

**Medium severity · High confidence:** six settled weeks justify a calibration investigation after provenance and model-version checks. Separate starters, candidates and reserves; the “starter hit rate” currently includes qualifying candidates. Settlement omits automatic substitutions and captain fallback. Investigate bias before proposing coefficient changes.

Minutes remain doubtful: Gvardiol’s GW6/GW7 projections of **85.0/74.3** met **24/29** minutes; Schade played **51/45/61/83** across GW6–9. Season averages and projection-based minutes floors do not establish current starts. Barnes’ 86-minute estimate, De Cuyper’s attacking/set-piece role and Wirtz’s 83-minute estimate need dated evidence. Hughes, Kusi-Asare and Dubravka provide very little projected cover.

The saved five-week route conditionally carries next-week transfers **2/3/2/3/4**, zero hits and zero bank throughout. It assumes the GW14 purchases occurred, then proposes a GW16 goalkeeper/defender pair. Future confidence declines to Low in GW17–18, but must also inherit present ownership, minutes and research uncertainty. Rebuild through GW19 after reconciliation; any Wildcard invalidates the existing continuation. No later move is confirmed.

**Chip assessment — conditional windows**

| Chip/set | Saved primary / backup | Assessment |
|---|---|---|
| First-half Wildcard | GW15 / GW17 | Low confidence; +20.7 model uplift. Recompare complete routes and subsequent bench preparation. |
| First-half Free Hit | Used GW13 / none | Recorded used; no remaining first-half window. |
| First-half Bench Boost | GW18 / GW19 | Low confidence; only +4.0 projected from weak reserves. Requires credible bench improvement. |
| First-half Triple Captain | GW16 / GW19 | Haaland +9.6; fixture opportunity credible, minutes and value remain conditional. |
| Second-half Wildcard | Unassigned / none | Recorded available for second half; expiry GW38. |
| Second-half Free Hit | Unassigned / none | Same; assess confirmed blanks/doubles and adjacent Free Hit restriction. |
| Second-half Bench Boost | Unassigned / none | Same; requires a viable 15-player squad. |
| Second-half Triple Captain | Unassigned / none | Same; assess captain fixtures and minutes. |

First-half primaries do not collide, but **Bench Boost and Triple Captain share GW19 as backup**. Jointly reassign contingencies. Wildcard uplift spans multiple weeks and cannot be ranked directly against single-week chip gains. The detailed comparison supporting the reported +9.8 immediate Wildcard route advantage is missing.

Official fixtures confirm **Man City–Hull in GW16**; this supports investigating the Haaland window. It does not confirm his minutes or establish chip superiority. [Official fixtures](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-202627-premier-league-season)

First-half chips expire at **GW19** without carryover. Official guidance still prints 2 January 13:30, whereas revised fixtures begin 1 January at 20:00; applying the 90-minute rule implies **1 January 18:30 UTC**, matching the packet. Python must verify the live deadline. [Chip guidance](https://www.premierleague.com/en/news/4679879/whats-happening-with-fpl-chips-in-202627), [official fixtures](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-202627-premier-league-season)

Enforce one chip per week, no consecutive Free Hits, opening-week restrictions and retained saved transfers through Wildcard/Free Hit. Bench Boost/Triple Captain are cancellable before deadline. Official FAQ wording distinguishes pending versus active Wildcards and conflicts with blanket cancellation wording; verify live status before treating confirmation as irreversible. [Official rules](https://www.premierleague.com/en/news/4661029), [official FAQ](https://www.premierleague.com/en/news/4661030)

**Delivery and scheduler assessment**

The retained tail contains a **09:28 dry run, 09:31 failed delivery and 09:33 recorded send** for `gw14:120m`. State agrees with the successful retry; one successful send is visible. Truncation prevents a complete duplicate audit, and Telegram message receipts are not retained.

The scheduler’s **8 December 06:00 UTC** refresh schedules **12 December 11:30 UTC**, consistent with the packet’s GW15 13:30 deadline. Official first kickoff is 15:00; the 90-minute rule independently supports that deadline. [Official kickoff](https://www.premierleague.com/en/games/coke-top-three/2026-27/matchweek-15), [deadline rule](https://www.premierleague.com/en/news/4661029)

**Medium severity · High confidence:** retain delivery message IDs and distinguish rejected requests from ambiguous timeouts; review crash-after-send recovery because delivery precedes durable notification-state saving. Keep the existing Python scheduler as the sole production runner.
