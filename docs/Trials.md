# Rehearsal guide · can we trust the match?

No runs completed. Ten consenting volunteers can expose failures, not prove fleet-wide accuracy.

## Set up

Mark a mock door, scanner, aisle and seats with tape. Use stops A, B and C. One teammate plays conductor, another operates the phone, a third observes. Give volunteers random trip codes unrelated to tracking IDs. The observer privately notes the true recipient, destination and exit before checking the app. Use dummy tickets, never real fares.

Run a manual baseline first, then repeat the same sequence with assistance. Rotate positions and use new arrangements for the final test. Compare eye-level and elevated cameras. Keep the same lighting and script when comparing two models. Use one row per scenario per run in [Trials.csv](../Trials.csv); blank means unmeasured, zero means observed none.

## Two experiments before the full demo

**Identity:** start with two riders, then ten. Block the view, swap seats and reappear. Count wrong transfers separately from cases where the system waits. Stop automatic reassignment on any wrong transfer; review the case before continuing.

**Ticket association:** compare manual selection with time-and-position suggestions. Include an issue with nobody visible and a handover with no issue. Count wrong assignments, missed matches and extra taps. Keep confirmation by default until evidence supports automation.

| ID | Challenge | Expected behaviour |
|---|---|---|
| 01 | Ten board individually | One ID per crossing |
| 02 | Several board and scan together | Ambiguous scans wait; time the queue |
| 03 | Matching shirts | No guessed transfer |
| 04 | Seat swap | Ticket follows rider, not seat |
| 05 | Full obstruction | Preserve record and request review if unsure |
| 06 | Consecutive sales | Distinct tickets; ignore duplicate event |
| 07 | Cash returned without issue | No new verification |
| 08 | One ticket for three | Confirm group and limit coverage to three |
| 09 | One exits at C, one stays | Only the remaining rider gets a check |
| 10 | Simultaneous entry and exit | Count each direction independently |
| 11 | Vibration, low light, GPS drift or no network | Defer uncertain alerts; allow cash |
| 12 | Remove jacket or backpack | No silent ticket transfer |

## Scorecard · aspirational, not measured

| Measure | Calculation | Target |
|---|---|---|
| Boarding / exit recall | Correct crossings divided by actual crossings, separately | ≥98% each |
| Recovery | Correct IDs after obstruction / all reappearances, including deferred cases | ≥95% |
| Automatic precision | Correct automatic passenger links / all automatic links | ≥99% |
| Manual intervention | Transactions needing help / all transactions | <10% |
| False alerts | Valid rider trips wrongly flagged / valid rider trips | <1% |
| Speed | Frames processed / elapsed seconds over a sustained run | ≥15 FPS |

Report raw counts alongside rates. Zero denominator means N/A, never 100%. Show automatic coverage (automatic links / expected passenger links) so deferring every case cannot look like success. Record phone, model, heat, battery change and run duration. Compare boarding time, repeat checks and staff taps to baseline. A small clean run is not proof of a 1% error rate.
