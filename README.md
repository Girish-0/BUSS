# BusPass · A conductor’s second pair of eyes

**A ticket assistant for crowded Bengaluru buses.** A rider buys a paper ticket, disappears behind a crowd and changes seats. Can we avoid asking them to pay again? That is our first test.

**Status: concept and experiment design.** No Android build, measured accuracy, BMTC partnership or live ticket feed yet. The illustrations are mockups. This is the December Builders Cup project, separate from August’s FishLot Ledger.

## Start here

1. **Understand the ride:** [four illustrated scenes](Visuals/BusPass.pdf) or [short text version](Idea.txt).
2. **Review the entry:** [submission draft and deadlines](docs/Entry.md). Agree on the promise before submitting.
3. **Build together:** [technical decisions and research](docs/Design.md).
4. **Test the risky parts:** [ten-person rehearsal](docs/Trials.md) and [blank observation sheet](Trials.csv).

## What the conductor sees

| Label | Meaning | What to do |
|---|---|---|
| Red · Pending | A person boarded; no ticket linked yet | Allow time to scan or offer help |
| Green · Matched | A valid ticket is linked to this trip | No repeat check |
| Yellow · Unsure | The camera lost sight of someone or two matches are plausible | Preserve the ticket; confirm or correct the suggestion |
| Red · Check stop | Bus left the destination and the rider still appears aboard | Ask privately; a missed exit is possible |

Yellow is a refinement to the original storyboard. Show words as well as colours. No status proves fare evasion. Only the conductor sees the list, never the driver or other riders.

## First work session · proposed split

| Owner | First deliverable | Ready when |
|---|---|---|
| Vision | Fixed Android camera, doorway line and temporary IDs | Two people cross paths; log any ID swap or loss |
| Tickets | Mock QR and paper events, confirm/change controls | One ticket cannot accidentally verify two unrelated riders |
| Field test & UI | Private review list, stop controls, independent observations | Reproduce a missed exit and correct it without losing the ticket |

**First integration:** run A → B → C with two volunteers. One scans for C, the other pays cash for B. Block the camera, swap seats, then leave at B. Compare the app’s decision with the observer’s notes. Fix incorrect matches before adding more passengers.

If tracking is unreliable, narrow the demo to matching riders at the door and asking for confirmation. Do not claim continuous tracking.
