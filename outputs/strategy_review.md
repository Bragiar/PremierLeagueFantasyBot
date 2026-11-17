**FPL audit — serious findings remain unresolved; no current GW11 action is validated.**

**Review time:** 2026-11-17 08:00:09.837295 UTC.  
**Newest reviewed decision:** 2026-11-06 17:08:55.290995 UTC, dry run. Latest production-send record: 16:30:01.176593 UTC that day.  
**Evidence scope:** supplied source/configuration/tests, truncated decision log, squad reconciliation, eight settled forecasts through GW9, saved outputs and previous audit; live searches and opened supporting pages. **Tests were reviewed as text and have NOT been run.** No commands, application API calls, edits or messages were made.

There is no newer decision or settlement than the previous report. Reassessment remains warranted because ownership, forecast provenance, delivery and chip-calendar issues are unresolved.

**Findings and proposed improvements**

- **High severity · High confidence — ownership must be reconciled before advice.** The GW10 production recommendation selected `transfer:391:115` while retaining Calafiori. The subsequent 17:05 reconciliation records De Cuyper already owned, Calafiori absent and Gvardiol retained. This establishes a material input mismatch, not that the user followed either recommendation. Before the next production decision, verify ownership, purchase/selling prices, bank, remaining transfers and chip usage. Preserve `element_id` and confirmation time through `load_squad`; both currently disappear during loading.

- **High severity · High confidence — dry runs overwrite delivered forecast provenance.** The 17:08 dry run replaced the GW10 forecast and saved route with `transfer:175:112`. It neither sent Telegram nor proves Van Hecke was bought. Store immutable decision/forecast versions with delivery type, input fingerprint and model version; retain separate delivered and experimental records.

- **High severity · High confidence — Wildcard calendar defect persists.** In `_build_chip_targets`, rejecting a Free Hit opportunity executes `continue`, also skipping that week’s Wildcard assessment. This explains an unassigned Wildcard despite substantial calculated uplift. Separate the branches and add regression coverage. Include the detailed Wildcard comparison artifacts in audit packets.

- **High severity · Medium confidence — previously reported duplicate remains unresolved.** The previous report describes two successful `gw9:120m` records; this truncated tail contains only one, preventing independent confirmation. It contains one GW10 send followed by a dry run, not duplicate delivery. Obtain complete invocation/state records and delivery receipts; review crash-after-send recovery. No Telegram failure appears in the retained tail. Codex errors are research failures.

- **Medium severity · High confidence — research verification remains inadequate.** The delivered review has no verified sources and `insufficient_evidence`; the latest dry run reports research failure. The standalone review references a different shortlist. Bind reviews to their exact packet and inspect web-event parsing. `ai_used: true` does not establish successful evidence verification.

**Immediate shortlist, finances and lineup**

All supplied immediate options belong to **expired GW10**. No current GW11 shortlist exists, so no immediate transfer or chip selection is proposed.

Historical arithmetic using the reconciled £1.1m bank:

| Expired option ID | Sale → purchase | Bank after |
|---|---:|---:|
| `hold` | — | £1.1m |
| `transfer:279:504` | £4.2m → £5.2m | £0.1m |
| `transfer:175:112` | £3.9m → £5.0m | £0.0m |
| `transfer:279:112` | £4.2m → £5.0m | £0.3m |
| `transfer:497:109` | £4.0m → £4.6m | £0.5m |
| `transfer:94:68` | £6.2m → £6.6m | £0.7m |

Each single move consumed the recorded one free transfer with zero hit. These are historical prices and allowances. Current values and intervening user actions are unknown.

Selling-price code correctly rounds down half of appreciation. Final validation should independently enforce remaining transfers and aggregate hits: immediate transfer objects currently carry zero hits, while the planner calculates excess-transfer costs separately. Official rules allow five banked transfers and charge four points per additional transfer. [Official rules](https://www.premierleague.com/en/news/4661029)

The hypothetical XI is a legal 4-4-2, with distinct starting captain Haaland and vice-captain Gabriel. Bench: Ajayi, Kusi-Asare, Hughes; reserve goalkeeper Dubravka. Recorded validation covers squad quotas, uniqueness, affordability and three-per-club limits; complete resolved club/price snapshots are absent, limiting independent verification.

**Forecasts, minutes and rolling continuity**

The latest six settled forecast XIs reconcile as follows:

| GW | Forecast | Stored outcome |
|---:|---:|---:|
| 4 | 77.30 | 57 |
| 5 | 75.26 | 38 |
| 6 | 67.92 | 42 |
| 7 | 69.33 | 60 |
| 8 | 70.31 | 48 |
| 9 | 67.59 | 41 |

Averages: **2.62 player-points MAE, 13.1 minutes MAE and +23.62 forecast-XI bias**. These are stored outcomes for forecast lineups, not confirmed user scores. GW10 remains unsettled in the packet.

**Medium severity · High confidence:** six settled weeks justify calibration investigation after provenance/model-version checks; they do not establish replacement coefficients. Report starters, reserves and candidates separately. The current “starter hit rate” includes qualifying candidates; settlement omits automatic substitutions and captain fallback.

Challenge the role estimates:

- Gvardiol’s GW6/GW7 forecasts of 85.0/74.3 minutes met 24/29. Maresca attributed his GW10 withdrawal to injury; current recovery remains unverified. [Reported manager comments](https://www.nbcsports.com/soccer/news/whats-wrong-man-citys-defense-enzo-maresca-reaction-after-loss-at-forest)
- Schade’s settled GW6–9 minutes were 51/45/61/83, supporting variable playing time.
- De Cuyper’s attacking position and set-piece share need dated evidence.
- Hughes, Kusi-Asare and Dubravka offer little projected cover.

The saved five-week route assumes Van Hecke → Manzambi → Muharemović → Verbruggen → hold. Banks £0.0/0.0/0.6/0.0/0.0m and next-week transfers 1/1/1/1/2 are internally consistent at frozen prices. Its opening purchase is unconfirmed. Rebuild a fresh five-to-six-week route; confidence should inherit ownership/injury uncertainty as well as decay with distance. Reuse immediate captain eligibility filters in `_project_week`.

**Chip assessment — every window remains conditional**

| First-half chip | Saved primary / backup | Audit assessment |
|---|---|---|
| Wildcard | Unassigned / none | Repair omission; historical +39.24 uplift and reported +19.9 route advantage warrant comparison, not automatic activation. |
| Free Hit | GW18 / GW17 | +8.13; assess earlier opportunities without automatically excluding ordinary single weeks. |
| Bench Boost | GW13 / GW15 | +6.10; weak reserves undermine value. Reprice after any rebuild. |
| Triple Captain | GW16 / GW11 | Haaland +9.97; refresh fitness/workload. GW11 backup has no current shortlist. |

Assigned primary/backup slots do not collide, but adding a Wildcard requires joint reassessment. Backups are alternatives, not additional reservations. Avoid comparing Wildcard’s multiweek uplift directly with single-week chip gains.

All four second-half chips are recorded available, with no primary or backup windows supplied. Leave them unassigned pending confirmed usage and fixtures. First-half chips expire at GW19 and cannot carry over. Haaland’s GW16 home fixture against Hull supports considering that window; superiority remains a strategic judgment. [Official chip guidance](https://www.premierleague.com/en/news/4679879/whats-happening-with-fpl-chips-in-202627)

Official restrictions include one chip per week; no consecutive Free Hits; Wildcard/Free Hit unavailable in the manager’s opening week and irreversible once confirmed; Bench Boost/Triple Captain cancellable before deadline; saved transfers retained through Wildcard/Free Hit. Enforce these against confirmed manager history. [Official restrictions](https://www.premierleague.com/en/news/4661029)

The official chip article still lists 2 January 13:30 for expiry, while revised fixtures begin GW19 on 1 January at 20:00 GMT. Applying the 90-minute rule implies **1 January 18:30**, an inference requiring Python’s live deadline verification. [Revised fixtures](https://www.premierleague.com/en/news/4713230/seven-boxing-day-matches-confirmed-as-festive-fixtures-are-released)

The scheduler’s 17 November refresh schedules **21 November 09:00 UTC**, consistent with the supplied 11:00 deadline and official 12:30 kickoff. Effective `[120]` offsets and disabled API review match deployment authorization. Python remains the sole production runner. [Official November schedule](https://www.premierleague.com/en/news/4725574/fixture-amendments-for-premier-league-matches-in-november)
