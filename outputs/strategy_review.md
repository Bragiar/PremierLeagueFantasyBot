**FPL audit — reassessment warranted. No current GW11 action is validated.**

**Review time:** 2026-11-10 08:00:09.762901 UTC.  
**Newest reviewed decision:** 2026-11-06 17:08:55.290995 UTC — dry run. Newest production-send record: 16:30:01.176593 UTC that day.  
**Evidence scope:** supplied code/configuration/tests, truncated decision log, squad reconciliation, eight settled forecasts through GW9, saved recommendations/plans, previous audit and opened web pages. **Tests were reviewed as text and have NOT been run.** No commands, application API calls, edits or messages were made.

New evidence includes GW10 delivery, subsequent squad reconciliation and dry run, GW9 settlement, and current price/injury reporting.

**Findings and proposed improvements**

- **High severity; High confidence — production advice used superseded ownership.** The GW10 send recommended `transfer:391:115` while retaining Calafiori. The 17:05 squad reconciliation instead records De Cuyper already owned, Calafiori absent and Gvardiol retained. It supports the documented GW9 purchase, but does not establish any later user action. Before the next recommendation, reconcile ownership, purchase prices, bank, remaining transfers and chip history. Carry stable `element_id` values through loading: `load_squad` currently discards them, along with `last_confirmed_at`, and resolves names instead.

- **High severity; High confidence — dry runs replace production forecast provenance.** The 17:08 dry run selected `transfer:175:112` and overwrote the saved route and GW10 forecast. It did **not** send Telegram or prove the user bought Van Hecke. Preserve immutable decision IDs, delivery type, input timestamps and forecast versions; distinguish delivered forecasts from experimental comparisons.

- **High severity; High confidence — earlier duplicate delivery remains unresolved.** The previous audit reported two successful `gw9:120m` records; this packet’s shortened log retains only one, so it cannot independently recheck both. The retained tail shows one GW10 send followed by a dry run, **not another delivery**. No Telegram delivery failure appears there; Codex failures are research failures. Investigate the earlier duplicate using full invocation/state logs and add same-key retry/crash-recovery coverage plus Telegram message receipts.

- **Medium severity; High confidence — research provenance is inadequate.** The GW10 send records `insufficient_evidence`, low research confidence and no verified sources. The standalone review contains older shortlist IDs, while the latest dry run records research failure. Inspect raw web-event parsing, bind reviews to decision/input fingerprints and clearly mark failed or stale research. `ai_used: true` alone does not establish successful verification.

Python remains the sole production runner. Effective offsets `[120]` and disabled API review match authorization. The scheduled **21 November 09:00 UTC** run agrees with the supplied 11:00 deadline and official 12:30 first kickoff. [Official fixtures](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27)

**Expired shortlist, finances and lineup**

Every supplied immediate option belongs to **expired GW10**. No supplied ID authorizes a current GW11 move; later route moves remain conditional.

Historical arithmetic against the reconciled £1.1m bank:

| Expired option ID | Sale → purchase | Bank after |
|---|---:|---:|
| `hold` | — | £1.1m |
| `transfer:279:504` | £4.2m → £5.2m | £0.1m |
| `transfer:175:112` — dry-run selection | £3.9m → £5.0m | £0.0m |
| `transfer:279:112` | £4.2m → £5.0m | £0.3m |
| `transfer:497:109` | £4.0m → £4.6m | £0.5m |
| `transfer:94:68` | £6.2m → £6.6m | £0.7m |

Each single move used one recorded free transfer and zero hit. Holding would carry two into the following week **if no intervening transfers occurred**. Selling-price code correctly applies half-profit rounding. Final validation should independently enforce transfer allowance and total hits instead of relying on candidate generation. [Official rules](https://www.premierleague.com/en/news/4661029)

Prices have moved: the official 9 November bulletin lists Van Hecke at £5.1m, Vuskovic £5.3m and Gvardiol £5.6m. With unchanged £1.1m bank and £3.9m van Ewijk sale, the former Van Hecke route would be **£0.1m short**. These are dated observations, not a complete current market snapshot. [Official price changes](https://www.premierleague.com/ar/news/2884829/fpl-player-price-changes-risers-fallers-and-top-transfers-for-gameweek-9)

The latest hypothetical XI is a legal **4-4-2**, with Haaland captain and Gabriel vice, both distinct starters. Ajayi, Kusi-Asare and Hughes form the outfield bench; Dubravka is reserve goalkeeper. Recorded checks cover 15 unique players, positional quotas, club limits and affordability. Complete resolved-player/club snapshots are absent, limiting independent verification.

**Forecasts and minutes**

Stored results concern **forecast XIs**, not confirmed user scores.

| GW | Forecast | Stored outcome |
|---:|---:|---:|
| 4 | 77.30 | 57 |
| 5 | 75.26 | 38 |
| 6 | 67.92 | 42 |
| 7 | 69.33 | 60 |
| 8 | 70.31 | 48 |
| 9 | 67.59 | 41 |

Latest-six averages reconcile to **2.62 player-points MAE, 13.1 minutes MAE and +23.62 forecast-XI bias**. GW9 added a +26.59 miss: Haaland scored 2 against 9.46 expected, while De Cuyper exceeded his forecast, 9 versus 4.76. GW10 has no supplied settlement; no outcome is invented here.

**Medium severity; High confidence:** six settled weeks justify a calibration investigation after verifying forecast provenance and model versions. They do not establish replacement coefficients. Separate starters, reserves and scouting candidates; the current “starter hit rate” also includes qualifying candidates. Settlement omits automatic substitutions and vice-captain fallback.

Challenge minutes explicitly:

- Gvardiol’s GW6/GW7 forecasts of 85.0/74.3 met 24/29 minutes. Fresh reporting attributes his GW10 halftime withdrawal to injury; recovery remains uncertain. [Reported manager comments](https://www.sportsmole.co.uk/football/man-city/injury-news/news/problems-maresca-delivers-double-man-city-injury-worry-after-forest-defeat_608691.html)
- Schade played 51/45/61/83 minutes in settled GW6–9: a variable role, not secure full-match minutes.
- De Cuyper’s attacking position and shared set pieces need dated evidence. Availability cannot establish his 82.7-minute estimate.
- Hughes, Kusi-Asare and Dubravka provide little projected cover.

Use recent starts, substitutions, role changes and recovery scenarios. Generic “stable expected minutes” wording overstates the evidence.

**Conditional rolling assessment**

The saved GW10–14 route is Van Hecke; Manzambi; Muharemović; Verbruggen; hold. Banks **£0.0/0.0/0.6/0.0/0.0m**, next-week transfers **1/1/1/1/2** and zero hits are internally consistent at frozen prices.

Its opening transfer is unconfirmed, and prices have changed. Rebuild a fresh five-to-six-week route from actual ownership. Existing confidence decays Medium/Medium/Medium/Low/Low, but should also inherit unresolved ownership and injury uncertainty. `_project_week` should reuse the immediate captain eligibility filters.

**Chip assessment — all windows conditional**

| First-half chip | Saved primary / backup | Assessment |
|---|---|---|
| Wildcard | Unassigned / none | Defective omission despite +39.24 immediate uplift and reported +19.9 route advantage; neither guarantees chip value. |
| Free Hit | GW18 / GW17 | +8.13; earlier opportunities are artificially excluded by the blank/double/expiry filter. |
| Bench Boost | GW13 / GW15 | +6.10; two outfield reserves still have minimal minutes. Revalue after any rebuild. |
| Triple Captain | GW16 / GW11 | Haaland +9.97; fitness/workload must be refreshed. GW11 backup lacks a current shortlist. |

**High severity; High confidence — repair the chip-calendar branch.** In `_build_chip_targets`, rejecting a Free Hit window executes `continue`, skipping Wildcard assessment for that week. Isolate the branches and add regression coverage. Include the detailed Wildcard comparison files in future audit packets.

Saved primary/backup slots do not collide, but Wildcard has no reservation. Alternative earlier Free Hit windows could conflict with a rebuild or Bench Boost and require joint reassessment. Scout opinion explicitly identifies **GW12/GW14 Free Hit alternatives**, **GW16 Haaland Triple Captain**, and Wildcard-to-Bench-Boost preparation; these are strategic opinions, not established superior choices. [Scout chip assessment](https://www.premierleague.com/en/news/4362085)

All four second-half chips are recorded available, with **no primary or backup windows supplied**. Keep those windows unassigned pending fixtures and confirmed usage; second-half opportunities cannot rescue unused first-half chips.

First-half chips expire at the **GW19 deadline**, with no carryover; second-half chips run through GW38. One chip per week is permitted. Wildcard/Free Hit retain banked transfers, are unavailable in a manager’s opening week and cannot be cancelled; Bench Boost/Triple Captain can be cancelled before deadline. Consecutive Free Hits are prohibited. Enforce these restrictions against confirmed manager history. [Chip guidance](https://www.premierleague.com/en/news/4679879/whats-happening-with-fpl-chips-in-202627), [official restrictions](https://www.premierleague.com/en/news/4661029)

The published GW19 calendar time remains inconsistent with revised fixtures: Leeds–Everton is scheduled for **1 January 20:00 GMT**, implying **18:30** under the deadline rule. This is an inference; Python should verify the live official deadline. [Revised festive schedule](https://www.premierleague.com/en/news/4713230/seven-boxing-day-matches-confirmed-as-festive-fixtures-are-released)

No configuration changes or current transfer/chip selections are made by this audit.
