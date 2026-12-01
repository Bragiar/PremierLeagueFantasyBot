**FPL audit — serious issues remain unresolved; no current GW13 action is validated.**

**Review time:** 2026-12-01 16:13:34.867243 UTC.  
**Newest reviewed decision:** 2026-11-06 17:08:55.290995 UTC, dry run. Latest supplied production send: 16:30:01.176593 UTC that day.  
**Scope:** supplied code/tests/configuration, truncated decision log, squad file, saved plans, eight settlements through GW9, previous audit, and opened official web pages. **Tests were reviewed as text and have NOT been run.** No commands, application APIs, edits or messages were used.

Reassessment is warranted: today’s deadline is approaching, evidence remains stale, and serious findings from the previous report remain unresolved.

**Findings and proposed improvements**

- **High severity · High confidence — production status needs verification.** The scheduler’s last supplied check is 19 November, pointing to 21 November. No GW11–13 decisions or deliveries are supplied. Official guidance confirms **GW13 closes today at 18:30 UTC**, implying the configured Python review time is **16:30 UTC**. The operator should inspect the existing runner’s timer/status/logs and refresh the evidence packet. Missing records establish an evidence gap, not confirmed missed delivery. Python remains the sole production runner. [Official deadlines](https://www.premierleague.com/en/news/4770845/three-gameweeks-in-10-days-six-tips-for-navigating-busy-spell-in-fpl)

- **High severity · High confidence — ownership and finances are stale.** The GW10 production recommendation bought De Cuyper while retaining Calafiori; the subsequent squad reconciliation already owned De Cuyper, omitted Calafiori and retained Gvardiol. Neither recommendation proves user execution. Before fresh advice, reconcile player IDs, purchase/selling prices, bank, remaining free transfers and chip history. Preserve `element_id` and `last_confirmed_at` through loading; both currently disappear.

- **High severity · High confidence — experimental runs overwrite forecast provenance.** The later GW10 dry run replaced the forecast and saved route with `transfer:175:112`, although Telegram carried `transfer:391:115`. Store immutable versions linked to input snapshots, model/code version and delivery status; distinguish delivered advice from experiments.

- **High severity · High confidence — Wildcard calendar omission persists.** In `_build_chip_targets`, a rejected Free Hit opportunity executes `continue`, skipping the same week’s Wildcard assessment. Separate those branches and add regression coverage. Include the detailed Wildcard comparison artifacts in future audit packets.

- **Medium severity · High confidence — strengthen final validation and research binding.** Independently enforce aggregate transfer count/hits, captain eligibility and confirmed chip restrictions. Immediate transfer objects currently carry zero hits; future captain selection bypasses `_captains` eligibility filters. Bind research to its exact packet: the standalone review references the earlier shortlist, has no verified sources, and the latest dry run reports research failure.

**Immediate shortlist, budget and lineup**

Every supplied immediate ID belongs to **expired GW10**. No current transfer or chip selection is proposed.

Historical arithmetic using the recorded £1.1m bank and one free transfer:

| Expired option ID | Sale → purchase | Bank after |
|---|---:|---:|
| `hold` | — | £1.1m |
| `transfer:279:504` | £4.2m → £5.2m | £0.1m |
| `transfer:175:112` | £3.9m → £5.0m | £0.0m |
| `transfer:279:112` | £4.2m → £5.0m | £0.3m |
| `transfer:497:109` | £4.0m → £4.6m | £0.5m |
| `transfer:94:68` | £6.2m → £6.6m | £0.7m |

Each single move used one recorded free transfer with zero hit. Selling-price code correctly applies rounded-down half appreciation. Official rules permit five saved transfers and charge four points per additional transfer. Current allowances and prices remain unknown. [Official rules](https://www.premierleague.com/en/news/4661029)

The historical XI forms a legal **4-4-2**, with distinct starting captain Haaland and vice-captain Gabriel. Bench: Ajayi, Kusi-Asare, Hughes; reserve goalkeeper Dubravka. Recorded validation covers quotas, uniqueness and three-per-club limits, but the complete resolved club/price snapshot is absent.

**Forecasts, minutes and rolling continuity**

| Settled GW | Forecast XI | Stored outcome |
|---:|---:|---:|
| 4 | 77.30 | 57 |
| 5 | 75.26 | 38 |
| 6 | 67.92 | 42 |
| 7 | 69.33 | 60 |
| 8 | 70.31 | 48 |
| 9 | 67.59 | 41 |

The latest six settlements average **2.62 player-points MAE, 13.1 minutes MAE and +23.62 forecast-XI bias**. These are stored forecast-lineup outcomes, not confirmed user scores. GW10–12 settlements are missing.

**Medium severity · High confidence:** six weeks justify calibration investigation after provenance/model-version checks, not automatic coefficient changes. Separate starters, reserves and candidates; the current “starter hit rate” includes qualifying candidates. Settlement also omits automatic substitutions and captain fallback.

Gvardiol’s GW6/GW7 minute estimates of 85.0/74.3 met 24/29; Schade played 51/45/61/83 across GW6–9. Challenge season-average minutes and projection-based minimum-minute floors against recent starts, workload and dated role evidence. De Cuyper’s attacking position/set pieces remain unverified. Hughes, Kusi-Asare and Dubravka provide little projected cover.

The saved GW10–14 route is internally reachable at frozen prices, with banks **£0.0/0.0/0.6/0.0/0.0m**, no hits and next-week transfers **1/1/1/1/2**. Its opening purchase is unconfirmed. Rebuild a fresh five-to-six-week route; confidence must inherit current uncertainty as well as decay with distance.

The Scout currently narrowly prefers Isak over Haaland for captaincy. That is **editorial opinion**, not a selection for this unknown current squad. [Current captain assessment](https://www.premierleague.com/en/news/4777856)

**Chip assessment — all windows conditional**

| First-half chip | Saved primary / backup | Assessment |
|---|---|---|
| Wildcard | Unassigned / none | Repair omission; historical +39.24 uplift and reported +19.9 route advantage warrant renewed comparison. |
| Free Hit | GW18 / GW17 | Stale +8.13 estimate; compare earlier single-week opportunities too. |
| Bench Boost | GW13 / GW15 | Primary is today; stale +6.10 relies on an unconfirmed route and weak reserves. |
| Triple Captain | GW16 / GW11 | Haaland +9.97 is stale; backup has passed and needs replacement. |

Assigned slots do not overlap, but introducing a Wildcard requires joint reassignment. Backups are alternatives. Compare chip routes on common horizons; multiweek Wildcard uplift is not directly comparable with single-week chip gains.

Recent Scout guidance discusses earlier Free Hit opportunities and a GW16 Wildcard fixture swing; these are strategic opinions supporting reassessment, not chip activation. [Current chip analysis](https://www.premierleague.com/en/news/4362085/how-and-when-to-use-your-fpl-chips)

All four second-half chips are recorded available but have **no primary or backup windows**. Availability needs confirmation. First-half chips expire at the **GW19 deadline** and cannot carry over. [Official chip guidance](https://www.premierleague.com/en/news/4679879/whats-happening-with-fpl-chips-in-202627)

Enforce one chip per week; no consecutive Free Hits; Wildcard/Free Hit unavailable in the manager’s opening week and irreversible after confirmation; Bench Boost/Triple Captain cancellable before deadline; saved transfers retained through Wildcard/Free Hit. The code does not retain sufficient confirmed history to enforce every restriction. [Official restrictions](https://www.premierleague.com/en/news/4661029)

Official rules still print 2 January 13:30 expiry, while revised fixtures start on 1 January at 20:00 GMT. Applying the 90-minute rule implies **1 January 18:30 UTC**, an inference requiring Python’s live deadline verification. [Revised fixtures](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-202627-premier-league-season)

**Delivery assessment**

The retained tail contains one GW9 send, one GW10 send and a subsequent GW10 dry run; no Telegram failure appears. Codex errors are research failures. The previous report’s duplicate-GW9 concern remains unverified because the log is truncated. Obtain complete invocation/state records and delivery receipts; review crash-after-send recovery. The supplied evidence cannot establish delivery success or failure after GW10.
